# Releasing a contract version

How to tag a new version of the contract from the CLI. Run everything from the repo root.

See **Versioning and tagging** in `CLAUDE.md` for the rules this guide follows.

## 1. Start from a merged `main`

Tags go on the merge commit on `main`, never on an unmerged branch.

```bash
git checkout main
git pull --ff-only
git status --short          # should be clean
git log --oneline -3        # HEAD should be the "Merge pull request #N" commit
```

## 2. Check the CHANGELOG

The newest entry in `CHANGELOG.md` must have the new tag as its heading, for example `## v0.10.0`.

Choose the version:

| Bump | When |
|---|---|
| MAJOR | Breaking: removed/renamed fields, endpoints or `operationId`s; tighter validation |
| MINOR | Backward-compatible additions: new endpoints, optional fields, new responses |
| PATCH | No behavior change: descriptions, examples, documentation fixes |

```bash
git tag --sort=-v:refname | head -3    # latest existing tag
head -15 CHANGELOG.md                  # confirm the heading matches
```

## 3. Lint

```bash
npx @stoplight/spectral-cli lint openapi.json
```

Must finish with 0 errors. Warnings are allowed.

## 4. Check for breaking changes

> The `oasdiff` package on npm is a security placeholder, so `npx oasdiff` does not work.
> Install the real tool with Go.

```bash
# One-time install (goes to ~/go/bin)
go install github.com/oasdiff/oasdiff@latest

# Compare the previous tag with the current spec
PREV=v0.9.0
git show $PREV:openapi.json > /tmp/prev.json
oasdiff breaking /tmp/prev.json openapi.json --fail-on ERR
echo $?                                # 0 = no breaking changes

# Optional: list every change
oasdiff changelog /tmp/prev.json openapi.json
```

- A MINOR or PATCH release must report no breaking changes.
- If it does report breaking changes, make it a MAJOR release. The PR description must mention both `vibra-backend` and `vibra-ios`.

## 5. Create the tag

Use annotated tags, like the previous releases.

```bash
git tag -a v0.10.0 -m "v0.10.0"              # tags HEAD
git tag -a v0.10.0 2362b8a -m "v0.10.0"      # or a specific commit
```

Verify:

```bash
git tag -l v0.10.0 -n1
git show --no-patch v0.10.0
```

## 6. Push the tag

This is the outward-facing step. Check step 5 first.

```bash
git push origin v0.10.0
```

## 7. Sync the iOS client

In `vibra-ios`:

```bash
./scripts/sync-contract.sh
# then rebuild to regenerate the Swift client
```

## Fixing a mistake

Do this before anyone else pulls the tag.

```bash
git tag -d v0.10.0                     # delete locally
git push origin --delete v0.10.0       # only if already pushed
```
