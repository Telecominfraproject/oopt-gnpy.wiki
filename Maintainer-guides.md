# Information for GNPy maintainers

When @jktjkt gets run over by a bus, the show should go on.

## CI

We're using Zuul managed by and hosted at Vexxhost.
Support is done via tickets, currently only @jktjkt has access.
This is our main target platform for development because it's working well with Gerrit.
That way, we get per-patch review, and it's much less painful than dealing with GitHub PRs.

### GitHub checks

In order to show a shiny green check mark on commits, and to support the related fanciness, we're also using GitHub Actions for running some checks on each push and on each PR (for those cases when someone sends a PR).

## PyPI

Access: Jan's private account, Esther, and a [Jan's dedicated account](https://pypi.org/user/jkt-TIP/) managed by @jktjkt and tied to his `@telecominfraproject.com` e-mail. That one has issued service tokens which can upload releases automatically.