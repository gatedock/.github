# Contributing to GateDock

These guidelines apply to every GateDock repository. The main project is [gatedock/gatedock](https://github.com/gatedock/gatedock). Project site: [gatedock.org](https://gatedock.org).

By participating, you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Development setup

For the main repository, follow the setup in the [gatedock README](https://github.com/gatedock/gatedock/blob/main/README.md) and [docs/dev-mode.md](https://github.com/gatedock/gatedock/blob/main/docs/dev-mode.md).

```bash
./scripts/dev.sh
./scripts/dev.sh --app id=url
```

`--app` is repeatable. Use `id=url` for a Docked App you want to attach at startup.

## Tests

In [gatedock/gatedock](https://github.com/gatedock/gatedock):

```bash
go test ./...
make e2e
```

See [docs/e2e.md](https://github.com/gatedock/gatedock/blob/main/docs/e2e.md) for the browser suite.

## Pull requests

1. Open an issue, or reference an existing one.
2. Keep each pull request to one focused change.
3. Make sure CI passes.
4. Maintainers squash-merge accepted pull requests.

Use the pull request template: summary, linked issue (`Closes #`), testing done, and the checklist.

## Commit messages

Write conventional, readable commit messages. Use a short subject in the imperative mood, and add a body when the reason for the change is not obvious.

## Developer Certificate of Origin

GateDock requires the [Developer Certificate of Origin 1.1](https://developercertificate.org). There is no CLA.

Sign off every commit:

```bash
git commit -s
```

That adds a trailer:

```
Signed-off-by: Your Name <your.email@example.com>
```

Use a name and email you are willing to associate with the contribution.

If a commit is missing a sign-off:

```bash
# most recent commit
git commit --amend -s --no-edit

# earlier commits on your branch
git rebase --signoff HEAD~N
```

Then force-push the branch if it is already on GitHub.

### DCO 1.1

```
Developer Certificate of Origin
Version 1.1

Copyright (C) 2004, 2006 The Linux Foundation and its contributors.

Everyone is permitted to copy and distribute verbatim copies of this
license document, but changing it is not allowed.

Developer's Certificate of Origin 1.1

By making a contribution to this project, I certify that:

(a) The contribution was created in whole or in part by me and I
    have the right to submit it under the open source license
    indicated in the file; or

(b) The contribution is based upon previous work that, to the best
    of my knowledge, is covered under an appropriate open source
    license and I have the right under that license to submit that
    work with modifications, whether created in whole or in part
    by me, under the same open source license (unless I am
    permitted to submit under a different license), as indicated
    in the file; or

(c) The contribution was provided directly to me by some other
    person who certified (a), (b) or (c) and I have not modified
    it.

(d) I understand and agree that this project and the contribution
    are public and that a record of the contribution (including all
    personal information I submit with it, including my sign-off) is
    maintained indefinitely and may be redistributed consistent with
    this project or the open source license(s) involved.
```

## Security

Do not report security vulnerabilities in public issues or pull requests. Follow [SECURITY.md](SECURITY.md).
