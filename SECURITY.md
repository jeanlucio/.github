# Security policy

This policy applies to every public repository of this account that does not have its own
`SECURITY.md`: the Moodle plugins published here and the other projects.

## Supported versions

Security fixes are made for the **latest release** of each plugin, as published on the Moodle
Plugins directory and on GitHub Releases, and for the current version of the other projects. Older
releases do not receive fixes: please update to the latest one.

## Reporting a vulnerability

Please **do not** open a public issue, discussion or pull request for a security problem.

Report it privately on GitHub:

1. Open the affected repository.
2. Go to the **Security** tab and choose **Report a vulnerability**.

Please include the plugin or project and its version, the Moodle version when it applies, the steps
to reproduce, and the impact you observed.

If the repository is a **fork** (GitHub shows "forked from" under its name), the code belongs to
the original maintainer: report the problem in the original repository instead.

If the problem is in Moodle core rather than in a plugin, follow
[Moodle's security process](https://moodledev.io/general/development/process/security) instead.

## What to expect

- A first answer within **7 days**.
- Updates as the investigation goes on. Please keep the report private until a fix is released.
- The fix ships in a new release, and the advisory is published after it, crediting you if you
  wish.

## Scope

In scope: the code in these repositories.

Out of scope: Moodle core, the external services a plugin can connect to (such as AI providers),
and actions that need site administrator rights which already allow the same thing in Moodle.
