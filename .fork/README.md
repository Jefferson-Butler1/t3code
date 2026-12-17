# Jeff's maintained T3 fork

This fork checks the latest **published upstream Nightly** every **20 minutes** and builds each new one once. When upstream or the patch series changes, it applies the patches, runs typecheck and lint, and builds an Apple Silicon macOS DMG. A failed patch or build leaves the previous release available.

- **[Downloads](https://github.com/Jefferson-Butler1/t3code/releases):** successful patched Nightlies, checksums and source provenance.
- **[Workflow](https://github.com/Jefferson-Butler1/t3code/actions/workflows/fork-nightly.yml):** polls every 20 minutes; **Run workflow** with force rebuilds, or retries an upstream nightly that already failed.
- **`fork-maintenance` (default):** this automation and the small patch series. Edit this branch.
- **`patched-nightly`:** generated application source, replayed onto the latest published upstream tag. Do not edit it directly; successful builds replace it using an explicit force-with-lease. Its `.fork-build.json` records the upstream tag, source commit, maintenance commit and patch disposition.

The upstream `main` branch is retained separately. Upstream's own release, deployment and notification workflows are disabled in this fork. The generated `patched-nightly` branch preserves its previously published `.github/workflows` tree (or the maintenance branch's tree for the first release). Application source still follows the latest upstream Nightly. This lets the normal Actions token publish without workflow-editing credentials; `workflow_source_commit` records the preserved tree in the build manifest. Update fork automation on `fork-maintenance`.

## Patch lifecycle

`series` lists patches in application order. Each file under `patches/` is an ordinary `git format-patch` mailbox. To change a patch, generate a replacement from a clean upstream checkout and update this branch. The build uses `git am --3way`; conflicts stop the build. If a patch applies exactly in reverse, it is already present upstream and is skipped without making a duplicate commit. Equivalent upstream implementations still need human review.

Upstream's v2 orchestrator ([#2829](https://github.com/pingdotgg/t3code/pull/2829)) rolls back the provider conversation before restoring files, so a rejected rewind no longer touches the workspace. The fork retired `checkpoint-revert-recovery.patch` for that reason.

Upstream thread links now resolve in any connected environment ([#21505](https://github.com/pingdotgg/t3code/pull/21505)), so the fork retired `thread-links-any-environment.patch`.

Upstream already defaults the desktop build's publisher to `null` unless an update repository is configured ([#19277](https://github.com/pingdotgg/t3code/pull/19277)), so the fork retired `explicit-update-feed.patch`.

Upstream keeps the right panel's maximize control in narrow windows ([#25389](https://github.com/pingdotgg/t3code/pull/25389)), so the fork retired `right-panel-maximize-any-width.patch`.

The fork no longer carries `home-agent.patch`, upstream's open Home PR ([#15975](https://github.com/pingdotgg/t3code/pull/15975)). It conflicted with most upstream changes; Home returns with upstream once #15975 merges.

`inbox-order.patch` adds an Inbox order setting (web Settings → General, mobile Settings → Threads → Beta) for the Working section's time-ordered inbox. Oldest first lists threads by when each last needed you, longest-waiting on top, so the inbox works as a queue.

`usage-all-time.patch` adds an All time period to Usage on web, desktop and both mobile clients, charted from the first day with usage. Upstream's open [#31451](https://github.com/pingdotgg/t3code/pull/31451) covers the web half; retire this patch once an equivalent merges. Usage older than the server's `usageHistoryRetentionDays` (92 by default) is only counted while its transcripts stay on disk.

The workflow runs upstream's format, lint, type and Effect checks (`effect-tsgo vp check`) on every file the patches change. When a patch conflicts, regenerate it from a clean checkout of the failing upstream tag. To leave the fork entirely, disable the LaunchAgent described below and install an official T3 Nightly. Fork installation/removal does not require deleting T3 data.

## macOS installation and signing

The downloadable build targets Apple Silicon Macs. It is unsigned, matching upstream's macOS preview build process. Download the DMG from this fork's release, verify it against `SHA256SUMS`, quit T3 normally, and replace the application. Keep the previous app if you want a local rollback.

Native macOS automatic updates require a Developer ID signing identity; the unsigned fork does not configure a native update feed. The optional per-user LaunchAgent below installs new releases in place instead. No Apple certificate, notarization secret, private relay key or npm token is needed to build it. Public T3 Connect configuration comes from upstream `.env.example`.

Unsigned builds may require macOS permission approval, and native passkey support requires proper signing and associated-domain entitlements. Use the official build when those capabilities are required. Adding signed distribution later should use this fork's update repository, never upstream's feed.

Each machine has its own installed app and backend. A client connected to a remote environment executes server code there; installing only the local client does not patch the remote backend. The GitHub DMG replaces a desktop-managed backend with its app. Upstream's separate headless `t3` service updates through npm and is not covered by these desktop releases.

## Automatic installation on macOS

Run on each Mac from this branch, as the logged-in desktop user:

```sh
/usr/bin/python3 .fork/update_macos.py --install-agent
launchctl bootstrap "gui/$(id -u)" "$HOME/Library/LaunchAgents/com.jeff.t3-fork-updater.plist"
```

This enrolls `/Applications/T3 Code (Nightly).app` and installs the updater under `~/Library/Application Support/T3 Fork Updater/`. It checks this fork's successful releases every 15 minutes and at login, so new builds install once the Mac is awake, online, and idle. It does not wake the Mac or run before login. It verifies release checksums, stages and smoke-tests the downloaded app with temporary data, waits for agent turns to finish, requests a normal quit, and replaces the same application path. A running app is reopened; the initial installation also opens it. Later updates leave a closed app closed.

After reopening, the updater requires a fresh backend and the expected version from `/.well-known/t3/environment`. A failed start restores and restarts the previous app, and that release is not retried automatically. The last app remains available as a hidden sibling backup in `/Applications`. The live T3 database is only read to detect active work. Unknown database schemas defer updates; they do not bypass the idle guard. There is a small race between the final idle check and normal quit, so avoid starting a new turn while an installation is beginning.

Inspect `status.json`, `installed.json`, `updater.log`, and `updater-error.log` in the updater directory. `waiting-for-idle` means it will retry at the next interval. Check launchd with `launchctl print "gui/$(id -u)/com.jeff.t3-fork-updater"`. To check immediately, use `launchctl kickstart "gui/$(id -u)/com.jeff.t3-fork-updater"` without `-k` (never terminate an installation in progress).

The updater pauses if another installer changes the app. To remove it, first ensure its status is not `installing`, then:

```sh
launchctl bootout "gui/$(id -u)" "$HOME/Library/LaunchAgents/com.jeff.t3-fork-updater.plist"
rm "$HOME/Library/LaunchAgents/com.jeff.t3-fork-updater.plist"
```

Install the official Nightly over the fork. No T3 data needs to be removed. The maintenance scripts are deliberately separate from the application patch, and do not download or execute new updater code automatically. To update these scripts, unload the idle LaunchAgent, pull this branch, rerun the installation commands, and reload it.

## Maintainer checks

```sh
python3 -m unittest discover -s .fork -p '*_test.py'
```

The workflow tests patch replay, exact upstream detection, and conflict behavior, then typechecks and lints the patched source before building. Unchanged inputs skip rebuilding only if the matching release has its DMG, checksums and provenance. No automatic PRs or comments are created.
