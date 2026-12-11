# mailcellar

**Your own checked copy of your email, and room in your mailbox.**

mailcellar is a command-line tool for people who want their mail on their
own disk as well as on a server they don't control. It keeps an
incremental, checked backup of Gmail, Google Workspace and any IMAP
mailbox, then takes old mail out of the mailbox by rules you review, for
space or a tidier mailbox. Offloaded mail stays in the backup, where you can
search it, read it, export it and put it back.

It runs on your own computer, on macOS and Linux, with no service in
between. Backups use [Got Your Back](https://github.com/GAM-team/got-your-back)'s
format, so an existing gyb backup carries on where it is. Anything that
changes the mailbox is a dry run until you add a flag, and nothing is ever
deleted permanently. mailcellar is free and open source, and in beta:
commands may still change before 1.0.

- **[Documentation](https://mailcellar.github.io/mailcellar/)**: the quick
  start, the guides and every command
- **[mailcellar/mailcellar](https://github.com/mailcellar/mailcellar)**: the
  code, releases, issues and discussions
- **[PyPI](https://pypi.org/project/mailcellar/)**: `uv tool install mailcellar`

mailcellar is unrelated to the paid macOS app sold as "Mailcellar"
([how to tell](https://mailcellar.github.io/mailcellar/guide/troubleshooting/#is-this-the-mac-app-called-mailcellar)).

## Mail is personal data

Issues, pull requests and discussions here are public. Please never post real
mail, addresses, names, subjects, passwords, tokens or `client_secrets.json`;
use placeholders such as `alex@example.com`. For a security problem, report it
privately: see
[SECURITY.md](https://github.com/mailcellar/mailcellar/blob/main/SECURITY.md).

## About

Licensed under the Apache License 2.0. mailcellar is a separate project from
Got Your Back and is not affiliated with or endorsed by Google or the gyb
project. Gmail and Google Workspace are trademarks of Google LLC.
