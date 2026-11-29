# ahu.ignore

`.gitignore` and `.ignore` semantics, and a directory walk that applies
them, following Rust's `ignore` crate.

```kai
import ahu.ignore

fn main() : Int / Stdout + File + Env {
  let found = ignore.walk(".")
  list.each(found.files, f => Stdout.print(f))
  list.each(found.errors, e => Stdout.print("#{e.dir}: #{e.reason}"))
  0
}
```

## The walk

`walk(root)` returns the files under `root` that no ignore file hides:

- depth first, each directory's entries sorted by name;
- hidden files included, `.git` left out;
- an ignored directory is never read, so a rule cannot re-include a file
  inside it;
- symbolic links and special files are not followed or listed;
- a directory that cannot be read is reported in `errors`;
- `root` itself is never filtered, and a `root` that is a file is the one
  file found.

`walk_skipping(root, skip)` also leaves out what `skip(path, is_dir)`
accepts. A skipped directory is never read.

## Walking yourself

A tool with a walk of its own applies the same ignore files through a
`Stack`:

| Function | Result |
|---|---|
| `at_root(root)` | the stack for a walk that starts at the directory `root` |
| `enter(stack, dir)` | the stack for `dir`, a child of the stack's directory |
| `ignored(stack, path, is_dir)` | whether the ignore files hide a path in that directory |

Write `dir` and `path` as the root given to `at_root`, then `/` and each
name below it; under the root `.` the leading `./` is optional.
`ignored` does not ask about the directories above a path, so do not
enter a hidden one. It leaves `.git` to the walk.

```kai
import ahu.ignore
import fs.dir
import fs.dir.{DirEntry, EntryDir, EntryFile}
import fs.file

# Prints the files under `d`, naming the repositories nested in it
# instead of reading them.
fn visit(d: String, stack: ignore.Stack) : Unit / Stdout + File =
  match dir.list_entries(d) {
    Err(e) -> Stdout.print(e)
    Ok(entries) -> list.each(entries, e => step(d ++ "/" ++ e.name, e, stack))
  }

fn step(p: String, e: DirEntry, stack: ignore.Stack) : Unit / Stdout + File = match e.kind {
  EntryDir ->
    if e.name == ".git" or ignore.ignored(stack, p, true) {
      ()
    } else if file.exists(p ++ "/.git") {
      Stdout.print("nested repository: " ++ p)
    } else {
      visit(p, ignore.enter(stack, p))
    }
  EntryFile -> if not ignore.ignored(stack, p, false) { Stdout.print(p) } else { () }
  _ -> ()
}

fn main() : Int / Stdout + File + Env {
  visit(".", ignore.at_root("."))
  0
}
```

`list_entries` gives no order; sort the entries if the walk needs one.

## Precedence

From highest to lowest, the first source with a matching rule decides:

1. `.ignore`
2. `.gitignore`
3. the repository's `.git/info/exclude`
4. the global excludes file: `core.excludesFile` from the user's git
   configuration, else `git/ignore` under `$XDG_CONFIG_HOME` (or
   `~/.config`)

Within one source, the file in the deepest directory wins. The three git
sources apply only inside a git or jj repository. Ignore files in the
directories above `root` apply too, looked up from its canonical path.

## Rules

- Blank lines and lines that start with `#` are skipped; `\#` and `\!`
  are the characters themselves.
- Trailing spaces are dropped unless escaped.
- `!` re-includes. The last matching line of a file decides.
- A leading or inner `/` anchors the pattern to the file's directory; a
  pattern without one matches at any depth.
- A trailing `/` matches directories only.
- A trailing `/**` matches what is inside the directory.
- Globs are [`ahu.glob`](glob.md) with a literal separator. An unclosed
  `[` is the character itself; a line that still does not compile is
  skipped.

## Matching one file's rules

`parse(root, text)` reads the text of an ignore file that sits in `root`.
`matched(m, path, is_dir)` answers `Ignored`, `Whitelisted` or
`Unmatched`, and `is_empty(m)` says whether the file holds no rules.
