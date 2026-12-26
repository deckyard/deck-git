# @deckyard/git

Git™ repositories through the `git` command line. The deck builds a checked
argument list, runs git, and parses its machine-readable output (`-z`,
porcelain formats) into structs, so file names with spaces or line breaks
come through intact.

It is not a reimplementation of git: it needs git installed, and it gets
everything git has, including credential helpers, the ssh agent and the
user's configuration.

## Conventions

Snippets assume this import:

```jennifer
import "@deckyard/git/" as git;

def c as git.Config init git.config();
def repo as git.Repo init git.open($c, "/srv/site");
```

A `Config` says which program to run and how; `config()` gives safe
defaults (see [Security](security.md)). A `Repo` is a directory plus the
configuration its commands run with; `open`, `create` and `clone` return one.

Revisions are anything git accepts: `HEAD`, `main`, `v1.0`, `HEAD~2`, an
abbreviated id, a range `v1.0..main`. Paths are relative to the top level
and literal: `*.txt` names a file called `*.txt`, it is not a pattern.

## Errors

Every failure is an `Error` whose message names the operation. Its kind is
`"git"`, except for the two generic cases marked below:

- a refused name, revision, path or URL, before anything runs:
  `git: not a valid branch name: "a..b"`;
- git's own explanation, its `fatal:` or `error:` line:
  `git: switch nope: fatal: invalid reference: nope`;
- a timeout, kind `"timeout"`: `git: fetch: killed after 120000 ms`;
- output past 16 MiB, kind `"limit"`: `git: log: the output passed 16 MiB; narrow the query`;
- output that is not UTF-8 text, e.g. a Latin-1 file in `diff` or `readFile`:
  `git: diff: the output is not UTF-8 text`;
- a missing program: `git: version: cannot run git (is git installed?): ...`.

`merge` reports conflicts in its result instead of throwing.

## Requirements

Jennifer 0.31.0 or newer, default `jennifer` binary: the deck needs the
`exec` capability, which `jennifer-tiny` lacks. git 2.25 or newer
(`switch`, `restore`, `--end-of-options`) and `env` on the `PATH`.

## Trademarks

Git™ is a trademark of Software Freedom Conservancy, Inc. Other product and
company names may be trademarks of their respective owners. They are used
only to identify the products this deck works with. This deck is an
independent project, not affiliated with, sponsored or endorsed by Software
Freedom Conservancy, Inc.
