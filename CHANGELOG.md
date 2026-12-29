# Changelog

What changed for people who use Orcargo. Versions follow [semantic versioning](https://semver.org); before 1.0, a minor version may
break something, and says so here.

## Unreleased

**New:**

- `orcargo init` names services without a health check in the Compose file and explains why adding one helps.

**Before you upgrade:**

- **Breaking:** `orcargo deploy` and `orcargo tunnel` no longer connect to a server whose key SSH does not know, unless a person says yes in the
  terminal, also when the SSH settings say `StrictHostKeyChecking no` or `accept-new`. A script needs the key in `known_hosts` first.
- In a terminal too, `deploy` forwards no agent, display or port, and shares no connection that is open already. Where a server asks for a
  password or a code each time, it asks more often; a key in an SSH agent avoids that.

**New:**

- `orcargo logs` shows what all services write, in one order and with the values of the env file hidden. It searches (`--find`, `--around`), starts
  at a time or at the last update (`--since`), follows through an update (`--follow`), and reads on the server from a laptop (`--server`).
- The panel can show the lines around each match in a log.
- The screen **Commands** now has every command with its options. It says where to run each one, and whether it can change anything.

**Fixed:**

- An update to `1.1` was taken as running while the stack still ran `11.1`, or another version that contains the new number.
- A secret of the env file is hidden also in base64, as in the header of a request, as part of an address, and inside JSON.
- A login or a token inside `health.url` is no longer shown in reports, `--json`, the panel and alerts.

## [0.8.0] - 2026-12-29

Deployments you review first and that take their place as a whole, a restore that keeps what it replaces, and a calmer panel.

**Before you upgrade:**

- **Breaking:** `orcargo deploy` needs this version on the server too. With an older one there it stops before it sends anything; add
  `--program <file>` once to bring the newer one along.
- **Breaking:** a file that `deploy` sent earlier and that is no longer in git is now removed on the server. One that `deploy` never
  sent stays, and so does the env file.
- **Breaking:** `orcargo rollback --database restore` first makes a backup with `backup.command`. Without that setting it is refused;
  set it, or add `--without-backup`. The command runs without `ORCARGO_UPDATE` then and must not write over the backup of the update.
- **Breaking:** in the panel only an owner who gave the password again can put a database back. An operator or a key gets `403`; going back
  with the database as it is stays open to them.
- **Breaking:** `orcargo deploy` refuses a release that nothing can prove healthy: no `health.url`, no `health.command`, and no
  `healthcheck` in the Compose file on a service that runs the version. Add one, or set `health.required: false`. An older Orcargo does
  not know that setting, so bring the newer one to the server first.
- A version that runs without such proof is now written down as "not verified" instead of as a success like any other, for `update`,
  `install` and `rollback` too, and for apps made in the panel. `health.required: true` refuses it everywhere.
- The database of the data folder did not change, so 0.7.0 can still open it.

**Deployments**

- `orcargo deploy --review` shows what a release would bring, and changes nothing on the server: the images and their digests, what changes in
  the Compose file, the steps, and what could not be checked. Every `deploy` shows it before it asks. `--approve <id>` deploys only
  while everything is still as in that review. See [what a review tells](https://github.com/faridlab/orcargo/blob/v0.8.0/docs/guide/servers.md#what-a-review-tells).
- A deployment stops before the migration when an image on the server is not the reviewed one.
- `orcargo history --server` shows the history of the server and the deployments started from your computer as one, with the ways to
  go on after a failure. See [what happened on the server](https://github.com/faridlab/orcargo/blob/v0.8.0/docs/guide/workspace.md#see-what-happened-on-the-server).
- Each environment on a server has a page in the workspace panel: its services, releases with their review, every attempt with its
  stages, and the ways back. It connects to the server only when you ask.
- The files of a release change all at once or not at all. A connection that breaks, a check that finds a problem, settings that the
  server cannot read, and another change that runs each leave the server with the files it had.
- `orcargo rollback`, and going back by itself after an early failure, bring back the files of the old version, not only its number.
  Containers of services that only the newer version has are removed; volumes stay.
- `orcargo deploy --follow` names the deployment that it shows.
- A deployment is no longer refused because another program has the process number of an earlier one, and no longer begins beside
  one that another user of the server started.

**The panel**

- **Commands** in the menu searches the commands of the terminal and leads to the screens that go with them.
- A stack where everything runs and nothing is wrong reads "Running", with what has no check, and stands with the good ones without being called good. "Not checked"
  is only for what could not be asked. `status --json` marks a finding that nothing is set for with `no_check`.
- A panel that stops answering is noticed within seconds: the page says that it may be out of date, and its buttons go off.
- Every time on the page is in the time of your computer, on 24 hours; point at it for UTC.
- When Start and Restart are off after an unfinished update, the page says why.
- The log of a service can be paused, shown with or without wrapped lines, copied as it is filtered, and read further back, 500 lines
  at a time up to 2000. A line of another day shows its date.
- After a reload of the form of a one-time link, the page says to open the link again instead of looking as if the link were gone.
- On a tablet, at 200% zoom and on a phone on its side the menu is a bar at the foot, so the screen has the whole width.
- A viewer sees how full the disk is and when the last backup was made. What is kept from a viewer reads "The details are for
  operators." instead of "an operator can read why", also in the answers of the API.
- A mistake in a settings file is one line in the list, such as "orcargo.yaml, line 6: unknown field"; the page of the stack shows
  the lines around it, and the command that checks the file.
- With the keyboard: "Skip to content" is the first stop, the open menu keeps the keyboard and the finger, and a long report can be
  scrolled. Copy buttons are named by the words on them. No text is under 12 px, and no link or button under 24 px.
- A screen that your role may not see has a heading and a way on. A shared panel offers no "Open Workspace", and its commands can
  be filled in with the environments of its stacks. Only admins and owners can choose "People and sign-ins" in the activity.
- The text of a stack in the list and of a service stays readable on a tablet and in a half-width window.

**In the terminal**

- Ctrl-C during `update`, `install` and `rollback` no longer ends Orcargo without a word. The step that runs is stopped, the end is written
  into the history, and Orcargo says how things stand: before the database could change the old version starts again, after that you
  get the same choices as after a failure. A third Ctrl-C ends it at once.
- In a terminal, `--help` and the reports of `status`, `check`, `config`, `history`, `stacks` and `disk` fit its width, and long names
  of stacks and containers are shortened in the middle. What goes into a pipe or a file, and `--json`, is not fitted.
- In a terminal, `history` and the check before `update` and `install` look like the other reports.
- The help says that exit code 1 also covers a change that its check stopped before anything was changed.
- Wording: "1 service", "1 second", "1 entry", and the heading "only its own" of `disk` stands apart from "size".
- `orcargo reset-password` in a project folder also works for the workspace panel.
- Each restore drill is written into the history of its stack.

**Not proven yet:** a deployment to a real server over a slow or broken connection, Ctrl-C over SSH there, a screen reader, and
browsers other than Chrome.

## [0.7.0] - 2026-12-27

Apps from the panel, backups you can order and test, and a panel that is easier to read.

**Before you upgrade:**

- Once this version has opened the data folder, 0.6.0 cannot open its database any more. Keep a copy: stop `serve` first
  (`systemctl stop orcargo.socket orcargo.service`, with `--user` for a service of your own; on a Mac `orcargo service remove`,
  and install it again after), then copy the whole [data folder](https://github.com/faridlab/orcargo/blob/v0.7.0/docs/guide/stacks.md#the-data-folder).
- **Breaking:** `orcargo` without a command no longer prints the help. In a terminal it sets up or opens the panel of the project
  you are in; without a terminal it stops and says so. The help is `orcargo --help`.

**Apps**

- An owner makes an app in the panel: from a Docker image, or from a catalogue with PostgreSQL, MariaDB, Valkey, Uptime Kuma and
  Gitea. `orcargo stacks compose` imports a Compose file in the terminal, and first shows what it would reach on the machine.
  Each app is a folder of plain files that also runs with `docker compose`. See [apps](https://github.com/faridlab/orcargo/blob/v0.7.0/docs/apps.md).
- Docker starts an app from an image or the catalogue again after the machine restarts. An app from an image with a tag can be
  updated and can go back; Orcargo makes no backup of it, and says so.
- An owner sets the variables of an app. A secret value is stored sealed and never shown again.
- An owner removes an app by typing its name. One with a backup command always gets a verified final backup first. One without
  is removed only after the owner confirms that there is no backup. Its files and volumes stay, and its own unused networks go,
  also when the app had an address. The names that were added to it are free for another app.

**Backups**

- `orcargo backup`, and **Back up now** in the panel, run the new setting `backup.command` under the same lock as an update, and
  check that a new backup is reported.
- An owner can keep only the newest backups of a catalogue app, at least 2. Nothing is removed until a number is chosen, and
  the backup needed to go back always stays.
- `orcargo restore-drill` restores the latest backup of a catalogue app beside the running one and looks whether it answers.

**Alerts**

- An owner sets one Telegram bot and chat in the panel, and sends a test message. `serve` watches every app made in the panel
  and tells that chat. **Problems** says when nobody is told.
- `watch.logs` tells of errors in the logs of chosen services, in Telegram or to a webhook. See
  [alerts](https://github.com/faridlab/orcargo/blob/v0.7.0/docs/guide/alerts.md#log-error-alerts).

**The panel**

- It has a new look, in light and dark, and Orcargo has a logo. The menu shows how the work stands, a change shows its steps, and each screen says what to
  do next.
- A new screen **Disk**, and `orcargo disk`, show what Docker keeps on the machine, which images no container uses, and which of
  those a stack still needs. They remove nothing.
- "Shut out" is called "Block" in the panel.

**In the terminal**

- `orcargo` in a project folder sets up a panel for that project alone. `orcargo setup` adds another environment.
  See [workspace](https://github.com/faridlab/orcargo/blob/v0.7.0/docs/guide/workspace.md).
- `orcargo tunnel` opens a private database port of a server on your laptop, over SSH.
- `orcargo preview start` runs the attested image of a GitHub pull request by itself, and `preview close` removes it once the pull
  request is closed. See [previews](https://github.com/faridlab/orcargo/blob/v0.7.0/docs/guide/previews.md).
- `orcargo export` and `orcargo plan` write down what a stack declares and compare it later, without values of settings.
- The install script has `--check` and `--upgrade`, which asks before it replaces the program.
  See [upgrading](https://github.com/faridlab/orcargo/blob/v0.7.0/docs/guide/upgrading.md).

**Not proven yet:** a restart of a real machine, public certificates on a real server, alerts from the panel through the real
Telegram, removing old backups on Linux, and browsers other than Chromium.

## [0.6.0] - 2026-12-26

Names for stacks, on your own machine and on a server.

**Before you upgrade:** once this version has opened the data folder, 0.5.0 cannot open its database any more. Keep a copy:
stop `serve` first (`systemctl stop orcargo.socket orcargo.service`, with `--user` for a service of your own; on a Mac
`orcargo service remove`, and install it again after), then copy the whole [data folder](https://github.com/faridlab/orcargo/blob/v0.6.0/docs/guide/stacks.md#the-data-folder).

- `orcargo gateway install` starts one Caddy container that serves names such as `http://shop.localhost`, taken from `routes` in
  `orcargo.yaml` or added with `orcargo gateway add`. No file of a stack changes and no port needs to be published.
  `gateway status`, `give`, `leave`, `apply` and `remove` go with it. See [names for stacks](https://github.com/faridlab/orcargo/blob/v0.6.0/docs/guide/addresses.md).
- `orcargo gateway install --public` serves public names on ports 80 and 443 with certificates that Caddy gets and renews. A
  certificate is asked for only once the name leads to the machine; `gateway status` shows the DNS record to make.
  Docker opens the ports past a firewall such as `ufw`. This was proven with a test certificate authority, and not yet on a
  real server with a real name.
- A stack that has its own proxy can keep it, let the gateway lead to it, or [move to the gateway](https://github.com/faridlab/orcargo/blob/v0.6.0/docs/guide/addresses.md#moving-from-a-proxy-of-your-own).
- The panel has a screen **Addresses**: every name with its link and state, and the gateway. Admins and owners add, remove and
  give names there; the page of a stack and the list of stacks show the links. For a public name it shows the DNS record to
  make and how long the certificate holds.
- `orcargo serve` keeps the names right: it hears from Docker when a container is made again.
- `orcargo check` says when a route names a service the Compose file does not have, or a name another stack has.
- With a gateway, `update`, `rollback` and the start button leave a network first when the Compose file asks for another one,
  because `docker compose up` would otherwise stop the app and fail.
- `orcargo status`, `check` and `watch` warn about the certificate of each public address. `check` and `watch` also say when
  the gateway no longer runs, and `check` calls a route good only when a gateway serves it.
- The alerts no longer say that a problem is over when it only cannot be checked any more, such as the disk or a certificate. It
  ends when it is seen to be good, or when its setting is taken away.
- Orcargo's own `curl` calls, also the Telegram alerts, no longer read `~/.curlrc`; the check of `health.url` still does.
- `gateway status` does not call an address good when its app only sends visitors on to the same https address, which goes
  round in a circle, and says what to change.
- An `orcargo.yaml` that is not valid is explained once, not twice.

## [0.5.0] - 2026-12-25

A panel that runs by itself, for people who sign in. `orcargo web`, with its key, is still there.

**Before you upgrade:** open the new link of `orcargo web` after each start, and see the three lines with "Breaking".

- `orcargo serve` is one program for every stack of a machine: it serves the panel on `127.0.0.1` and runs the alerts of every stack
  that sets `watch`. A stack added or removed counts within seconds. One that hangs or breaks does not stop the others.
- `orcargo stacks` keeps the list of those stacks: `stacks add`, `stacks remove`, and `--json`. A stack that moved or cannot be
  read is shown with why. A settings file that others can change is refused. `orcargo web` without folders, where there is no
  settings file, shows this list.
- `orcargo service install`, `status` and `remove`: `serve` starts with the machine, with systemd (as a system service for root, as
  a user service otherwise), or as a `LaunchAgent` when you sign in to a Mac. With systemd the system holds the port, also while the
  panel restarts.
- People sign in with a password and, if they like or an owner requires it, an authenticator app. Roles are owner, admin, operator
  and viewer; a viewer reads no logs and no text of other programs. Programs use keys with a name, a role and an end.
  `orcargo setup-link` shows the link that makes the first account, and `orcargo reset-password <name>` helps who is locked out.
  See [people and keys](https://github.com/faridlab/orcargo/blob/v0.5.0/docs/guide/people.md).
- The page is now a panel: the stacks and which one is not well, what was done and by whom, what the alerts see now, people and
  their roles, your account, and the settings. Each role sees only what it may do. It works on a phone and with the keyboard alone.
- Every change writes down who asked for it: the name of your system user in a terminal, the person or the key in the panel.
  `history --json` shows it as `by`.
- The page shows the history 50 changes at a time, and of a change the newest 256 KiB of what it showed.
- A flood of requests from strangers does not keep out who is signed in, up to a limit that
  [the design of the panel](https://github.com/faridlab/orcargo/blob/v0.5.0/docs/panel.md) names. Many idle connections no longer keep
  out who has the key of `web`.
- A data folder with one SQLite file holds the list and the accounts: `ORCARGO_DATA`, `/var/lib/orcargo` for root on Linux, else
  `~/.local/share/orcargo`. Looking at and updating a stack never needs it.
- New address `/api/v1/problems`: what the alerts see now, since when, and how many messages wait.
- **Breaking:** `web` makes a new key at every start, so an old link stops working. `~/.config/orcargo/web.key` holds the current one.
- **Breaking:** for programs that use the addresses of `web`: they moved from `/api/` to `/api/v1/`, a stack is asked for by the
  `number` of `/api/v1/stacks`, `history` answers in parts, and a change needs `Content-Type: application/json`.
- **Breaking:** no program that Orcargo starts gets the variable `ORCARGO_SECRET`; it is kept for the passphrase of stored secrets.
- Building from source now needs a C compiler.

**Not proven yet:** a restart of a real machine (it was tried in a container with systemd, and by loading the service again on a
Mac), and browsers other than Chromium.

## [0.4.0] - 2026-12-25

- **Breaking:** Mobydock is now called **Orcargo**, and nothing of the old name works any more. Rename `mobydock.yaml` to `orcargo.yaml`,
  the folder `.mobydock` (the history) to `.orcargo`, and `MOBYDOCK_` to `ORCARGO_` in your steps. Do it while no update runs. The page
  makes a new key.
- The licence is now Apache 2.0.
- A demo stack in `examples/demo`: an application, PostgreSQL, migrations, a backup and a restore, to try an update that
  works and one that fails. `scripts/demo.sh` runs it through updates that work and fail, and every way back, and checks each result.
- A version that stands alone in the env file, such as `APP_VERSION=1.4.0`, is no longer shown as `[hidden]` in the output
  of steps and other programs.
- `init` writes a first `orcargo.yaml` from the Compose files of a folder. It never writes over one, and copies no value of
  a setting into it.
- `config` checks the settings file alone, without Docker or the env file, and `config --schema` prints a JSON schema for
  editors.
- Programs for Mac, an install script that compares the checksum, and `brew install faridlab/tap/orcargo`. GitHub builds the files
  of a release from its tag and signs where they come from.

## [0.3.0] - 2026-12-25

- `web` now does things: start, stop and restart a service or the stack, read and follow logs, open a port, check, update and go
  back, with the questions of the terminal in the page. It also shows CPU, memory and the history.
- A change that was started on the page goes on when the page or `mobydock web` stops. Everything done there is written down first and
  kept with what it showed.
- `web` takes several stacks, each with its own environment: `mobydock web shop:production blog:dev`. `--open` opens the browser.
- **Breaking:** `web` wants an access key. It makes one at the first start and shows the link that holds it.
- **Breaking:** `/status.json` is gone. Use `mobydock status --json`.
- More secrets are hidden in messages and logs: the password inside an address such as `postgres://shop:password@db`, values with
  escaped quotes, and the values of a `.env` beside the Compose file when no `env_file` is named.
- `status --json` also has the `ports` of a service.

## [0.2.0] - 2026-12-25

- `web`: the same as `status`, as a page in a browser, on phone and desktop. It listens on this machine only and changes nothing.
- An update that finds nothing here now says first that the project name may have changed, before it names the first start.

## [0.1.0] - 2026-12-25

The first release, for Linux on x86-64 and ARM. Each file is one program that needs nothing else from the system; it calls
`docker compose` and `curl`, and `deploy` also calls `git` and `ssh` on your computer.

- `check`: is this machine ready for the stack? `status` and `history`: how is it now, and which version ran when?
- `update` and `rollback`: back up, migrate, start, and wait until healthy. A failure before the migration starts the old version again.
- `install`: the first start on a new server.
- `deploy`: from your computer, send the files of a version over SSH and update or install there. The work goes on when the connection breaks.
- `watch`: tell a Telegram chat when something goes wrong, and when it is good again.
