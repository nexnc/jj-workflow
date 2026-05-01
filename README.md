# jj workflow — git to jujutsu

---

## 1. Create a new repo

```bash
mkdir myproject && cd myproject
jj git init .
git remote add origin git@github.com:nexnc/myproject.git
git remote set-url --add --push origin git@github.com:nexnc/myproject.git
git remote set-url --add --push origin git@gitlab.com:nexnc/myproject.git
git remote set-url --add --push origin git@codeberg.org:nexnc/myproject.git
git remote -v                          # verify: 1 fetch (GitHub), 3 push targets
```

---

## 2. First commit & push

```bash
nvim README.md
jj status
jj describe -m "init: add README and MIT license"
jj bookmark create main
jj git push --allow-new --remote origin
```

---

## 3. Daily workflow

```bash
nvim lib/generators.nix        # make your changes freely — jj auto-snapshots
jjs                            # check status
jjdf                           # review diff
jj split -i                    # interactively pick which hunks form a clean commit
jjd "feat: add serializeValue" # describe the split-off commit
                               # repeat split → describe for each logical unit
jjp                            # push everything once you're satisfied
```

**Push is not required after every commit.** Describe each logical change,
keep working, and push at the end of a session or when you want a remote backup.

---

## 4. After jj split — safe push

`jj split -i` leaves an empty `@` above your real commits. Pushing from `@`
will be rejected. Always clean up first:

```bash
jj abandon @                         # drop the empty working copy
jj bookmark set main -r @-           # point main to the real last commit
jj git push --remote origin -b main
```

`jjp` handles this for you automatically (see abbreviations below).

---

## 5. Undo anything

```bash
jju                       # undo last operation
jj op log                 # see full history of all operations
jj undo <op-id>           # undo a specific operation by ID
```

---

## 6. Fetch updates

```bash
jjf                       # fetch from GitHub
jjl                       # check the log after fetching
```

---

## Fish abbreviations

```nix
abbrs = {
  jjs  = "jj status";
  jjsi = "jj split -i";
  jjl  = "jj log";
  jjdf = "jj diff";
  jjd  = "jj describe -m";
  jjn  = "jj new";
  jjf  = "jj git fetch --remote origin";
  jju  = "jj undo";
  # primary: use after jj split -i (@ is empty, safe to abandon)
  jjp  = "jj abandon @ && jj bookmark set main -r @- && jj git push --remote origin -b main";
  # reference only: use when @ has real described changes and no split was done
  jjpp = "jj bookmark set main -r @ && jj git push --remote origin -b main";
};
```

| Abbr            | Expands to                                        |
| --------------- | ------------------------------------------------- |
| `jjs`           | `jj status`                                       |
| `jjsi`          | `jj split -i`                                     |
| `jjl`           | `jj log`                                          |
| `jjdf`          | `jj diff`                                         |
| `jjd "message"` | `jj describe -m "message"`                        |
| `jjn`           | `jj new`                                          |
| `jjf`           | `jj git fetch --remote origin`                    |
| `jju`           | `jj undo`                                         |
| `jjp`           | abandon empty @ → set bookmark → push             |
| `jjpp`          | _(reference)_ set bookmark on @ → push (no split) |

> **One rule:** never use `git push` directly — always go through jj. Direct git pushes desync jj's remote tracking and cause HEAD confusion.

---

## Commit message conventions

Every commit message follows this format:

```
<prefix>: <short description in lowercase>
```

There are 7 prefixes. Each one tells anyone reading the git log exactly what kind of change was made — without having to open the diff.

---

### `feat` — a new capability

Use when you add something that didn't exist before. A new function, a new module, a new option, a new CLI flag. If the user of your library or tool can now do something they couldn't do before, it's a `feat`.

```bash
jjd "feat: add serializeValue for atomic KDL types"
jjd "feat: add serializeNode with recursive children support"
jjd "feat: add toKDL entrypoint function"
jjd "feat: support null values in KDL output"
```

---

### `fix` — correcting broken behaviour

Use when something was wrong and you made it right. A wrong output, a crash, an edge case that wasn't handled. The key distinction from `feat`: the behaviour was _supposed_ to work, it just didn't.

```bash
jjd "fix: escape backslashes in string serialization"
jjd "fix: handle empty attribute sets without crashing"
jjd "fix: float serialization dropping trailing zero"
jjd "fix: toKDL fails on nested children with no arguments"
```

---

### `refactor` — same behaviour, better code

Use when you change how the code is written without changing what it does. Renaming a function for clarity, splitting a large function into smaller ones, reorganizing files. If a user of your library runs their code before and after your change and gets identical results, it's a `refactor`.

```bash
jjd "refactor: split generators.nix into serialize and node modules"
jjd "refactor: rename serializeValue to serializeAtom for clarity"
jjd "refactor: extract indentation logic into helper function"
jjd "refactor: replace if-else chain with builtins.typeOf dispatch"
```

---

### `test` — adding or fixing tests

Use when your change is purely about the test suite. New test cases, fixing a broken test, improving test coverage. No production code changes. In Home Manager and nixpkgs, every module contribution is expected to include tests — this prefix signals you've done that work.

```bash
jjd "test: add test cases for serializeValue bool and null"
jjd "test: cover string escaping edge cases"
jjd "test: add integration test for nested KDL output"
jjd "test: fix broken float serialization test"
```

---

### `docs` — documentation only

Use when you only touch documentation: README, inline comments, option descriptions in a Nix module, examples. No code changes. In nixpkgs and Home Manager, good `description` fields on `mkOption` are considered documentation — updating them is a `docs` commit.

```bash
jjd "docs: add usage examples to README"
jjd "docs: document serializeValue type constraints"
jjd "docs: add disaster recovery note to README"
jjd "docs: fix typo in flake.nix comment"
```

---

### `chore` — maintenance with no user impact

Use for housekeeping that isn't a feature, fix, or refactor. Updating dependencies, changing CI config, adding a `.gitignore`, updating the flake lock file. Nothing the user of your library sees or cares about, but necessary to keep the project healthy.

```bash
jjd "chore: update flake.lock"
jjd "chore: add .gitignore for editor swap files"
jjd "chore: bump nixpkgs input to nixos-unstable"
jjd "chore: add GitHub Actions workflow for flake check"
```

---

### `init` — first commit only

Use exactly once: the very first commit in a new repository. It's not in the official conventional commits spec but is widely accepted in the Nix community. After the first commit, use the appropriate prefix above.

```bash
jjd "init: bootstrap nix-kdl with README and MIT license"
```

---

## Quick decision guide

| What did you do?                        | Prefix     |
| --------------------------------------- | ---------- |
| Added a new function or option          | `feat`     |
| Fixed something that was broken         | `fix`      |
| Rewrote code without changing behaviour | `refactor` |
| Added or fixed tests                    | `test`     |
| Updated README, comments, descriptions  | `docs`     |
| Updated deps, CI, lock files, tooling   | `chore`    |
| Very first commit in a new repo         | `init`     |

---

## Rules for the description part

After the prefix and colon, the short description should:

- be lowercase
- not end with a period
- be under 72 characters
- describe _what_ changed, not _how_ or _why_ (that goes in the body if needed)

```bash
# good
jjd "feat: add serializeValue for atomic KDL types"

# bad — starts uppercase
jjd "feat: Add serializeValue"

# bad — ends with period
jjd "feat: add serializeValue."

# bad — describes how, not what
jjd "feat: use builtins.typeOf to dispatch serialization"

# bad — too vague
jjd "fix: fix bug"
```
