# Claude Desktop Updates

> FIELD CARD / CLAUDE DESKTOP NOV–DEC 2026

**Boots On The Ground AI** — Founder, AI Applied Software Engineer · 25 years experience building enterprise agentic AI systems

What's new from Nov 5–Dec 10, 2026, in peekable form. Find your version, do the before-you-update items first, then scan what changed for your sessions.

**Check version > Update SSH hosts > Review settings > Test plugins/hooks > Update computers > Verify sessions**

## Dec 10, 2026 · 19.9903.1

- `SSH hosts need Claude Code 2.1.345` — If you install it on SSH hosts yourself, serve it from your own mirror, or start your own copy through a launcher, add it before computers update.
- `Stop in Code sessions` — Also ends background agents' use of your apps; a Stop button shows while they use them.
- `Plugins on Windows — fixed` — Staying on an old version when one of their programs was running during an update.
- `cleanupPeriodDays profile — fixed` — Older Code conversations deleted on Macs because of it under Settings in a com.anthropic.claudecode profile; Claude Code ignores it there again.
- `Windows session-start freeze — fixed` — App freezing each time a session started, after one slow start.
- `SSH/WSL worktree subfolder — fixed` — Commands refused in sessions opened on a subfolder when the repository has a hook with a relative path.
- `Bitbucket SSH worktrees — fixed` — New worktrees starting from old commits in Bitbucket repositories that use SSH.

> ⚠ Add Claude Code 2.1.345 before computers update, or they might not reach SSH sessions on hosts you provision yourself.

## Dec 10, 2026 · 19.9903.0

- `Undo clear / Redo clear` — New in Code sessions: bring back messages from before a /clear, also after a restart.
- `Cowork Ubuntu updates over HTTPS` — Through a firewall, allow HTTPS to archive.ubuntu.com and security.ubuntu.com, and on Arm computers ports.ubuntu.com.
- `Edit button reverted` — On messages that wait for Claude's reply in a chat.
- `macOS profile Settings applied` — Claude Code applies settings under Settings in a com.anthropic.claudecode profile in this build.
- `"Wait for Claude" / not closing — fixed` — Never closing when a Cowork task waited for your answer; some cases of not fully closing after quit, which on macOS kept Claude from opening again.
- `Crashes — fixed` — Windows when out of memory; Mac when macOS put in a text replacement late.
- `Windows update / installer — fixed` — Not updating where Windows can't download the update, e.g. Delivery Optimization off; installer failing or leaving Claude unable to start when rerun on an Arm PC with the x64 version.
- `Cowork tasks — fixed` — Failing to start/resume with many thousands of tasks; failing to open a task's own files on Windows when it began before an update moved the app's data folder.
- `claude_desktop_config.json MCP — fixed` — Hand-added MCP servers deleted at next save when a comma is missing or extra.
- `Auto-archive / unarchive — fixed` — Deleting files saved in a session's worktree after its pull request merged; SSH/WSL sessions losing ignored worktree files when unarchived right after archiving.
- `Mac app limits; Chrome; mapped drive — fixed` — Code sessions/worktrees failing where an organization limits which apps can run; scheduled tasks re-asking about a Chrome website after always-allow; freeze when a mapped network drive stops responding.

> ⚠ Remove cleanupPeriodDays under Settings in a com.anthropic.claudecode profile before updating to this build — it permanently deletes older Code conversations. 19.9903.1 ignores it there again.

## Dec 9–8 · 18.57950.2 / .1 — Changes

- `Dec 9: SSH hosts need Claude Code 2.1.341` — SSH helper unchanged. If you install Claude Code on SSH hosts yourself or serve it from your own mirror, add it before computers update; otherwise sessions there might not start.
- `Accept edits asks before mv` — Unless an allow rule such as Bash(mv *) approves it.
- `Bash on Windows: double backslashes` — Kept as written. Check saved commands and skills that doubled them.
- `Overdue-update restart notice` — Notification one minute before the app restarts itself to install an overdue update.
- `Plugins: local MCP servers off` — Where your organization turns off local MCP servers, most plugins' local servers don't start in Code sessions, and the session says so.
- `Dec 8: SSH 2.1.337 + helper b64ef881a84f…` — Hosts need Claude Code 2.1.337 and the SSH helper version beginning b64ef881a84f; add both before computers update if you install/serve them yourself.
- `Discard on branch switch` — Moves new files to the Trash instead of deleting them.

> ⚠ Before updating: change any hook that checks actions through a plugin local MCP server your organization turns off. Until SSH hosts get both Dec 8 pieces, updated computers might not start or reach SSH sessions there.

## Dec 8 · 18.57950.1 — Fixes

- `Cowork file damage — fixed` — Apps crashing/losing saved data when Claude read their SQLite database; attached file emptied when copied back into a connected folder; sometimes overwriting an edit you made after Claude read/saved the file.
- `Claude Setup on Windows — fixed` — Deleting Cowork tasks and settings when it replaced an installed Claude with the version needing no administrator rights.
- `Ignored clicks/keys, lost typing — fixed` — Many cases just after a button, menu, dialog or approval card appeared/moved/changed; typed words/messages lost or Send ignored while loading or a file was attaching.
- `Cowork disk full — fixed` — Commands failing for good once the workspace disk was full. Free space via Help > Troubleshooting > Free Up Cowork Disk Space, which can now also delete old sessions' working files.
- `Windows signed-out reopen — fixed` — Many cases of opening signed out when reopened right after closing.
- `Allow on long requests — fixed` — Doing nothing until you had scrolled to the end.
- `Worktree deletion — fixed` — Archiving/deleting a worktree session deleting a separate repository inside it; automatic cleanup of unused worktrees deleting new files.
- `Mounted folders — fixed` — Deleting a session, or Discard, Stash and Commit as WIP, deleting files of a disk, bucket or server folder mounted inside the session/project folder on macOS and Linux.
- `claude-code data folder — fixed` — Claude Code updates deleting other folders in the app's claude-code data folder, including conversations kept there.

> Disk full in Cowork: Help > Troubleshooting > Free Up Cowork Disk Space.

## Dec 3, 2026 · 18.35363.0

- `Sessions with no folder (setting)` — Lets your phone or claude.ai start a Remote Control session on your computer without choosing a folder. Off by default; not in third-party deployments or where a HIPAA restriction applies.
- `Saved SSH connections list` — On the settings.json page in Settings, to view a host's Claude Code settings. Not in third-party deployments, where allowedWorkspaceFolders is set, or where HIPAA applies.
- `Windows on Arm: x64 → Arm` — From 18.35363.0 on, the x64 version on Arm computers moves to the Arm version at its next update.
- `Download/save file names` — Downloads and automatic saves skipping the save dialog replace characters such as ampersands, quotes and emoji with underscores.
- `Plugins: byte-order mark files` — Load no connectors from a file such as .mcp.json starting with a byte-order mark, except organization-provisioned plugins in third-party deployments. The plugin page names the file and fix.
- `SSH hosts: Claude Code 2.1.335 + new helper` — Add both before computers update if you install/serve them yourself, or updated computers might not start or reach SSH sessions there.
- `Ignored clicks/keys — fixed` — Many cases just after a button, card or menu appeared/moved, including Allow and other approval buttons.
- `File/task loss — fixed` — Some network-drive file loss (Cowork shell on Windows saving over it; download replacing it as connection dropped); Cowork task missing from sidebar after app stopped while saving; scheduled Run now refusing instead of asking.
- `Worktree / Discard loss — fixed` — Losing work archiving/deleting a session, removing the worktree, or at automatic cleanup; Discard or starting on another branch deleting work in a separate repository/submodule.
- `Session start failures — fixed` — Skill syncing never finishing, folder only briefly unreachable, new worktree project file briefly unreadable; WorktreeCreate hook failing "This workspace isn't trusted" when only a parent was trusted.
- `Pipe results; SSH — fixed` — Test runs/builds/linters failing behind a pipe, e.g. npm test | tail, showing as passed; rare SSH-connection save removing settings.json connections; SSH task stopping when connection dropped/cut while reconnecting.

> ⚠ SSH hosts need both Claude Code 2.1.335 and the new SSH helper before computers update.

## Dec 1 · 18.19841.1 — New & Settings

- `Install artifact as an app (beta)` — Own window and icon, macOS and Windows. Enterprise: an owner must turn it on first; IT can turn it off via policy-template settings. Not in third-party deployments.
- `HKLM blocks HKCU policy — warning` — Windows warning when machine policy in HKLM keeps per-user HKCU policy from applying; log/diagnostic name unapplied settings. To apply one, set it in HKLM, then restart Claude.
- `Edit settings.json in Settings` — Claude Code's settings.json on this computer, under Claude Code. Not in third-party deployments, where allowedWorkspaceFolders is set, or where HIPAA applies.
- `Version numbering moves to 18` — Notes also cover 18.19841.0 (Claude Code 2.1.332). Updating from 6.28899.6 or earlier: also read 7.37095.0 notes — those changes arrive too.
- `MDM app-behavior-only profiles` — E.g. disableWslSessions: override user values, and server values in third-party deployments, only for keys set and keys that could undo them; other values such as an old proxy now apply. To enforce a key, add it.
- `Local MCP servers: fixed start folder` — Including an administrator's, and most desktop extensions: home on Linux, / on macOS, System32 for MSIX or else Claude's program folder on Windows.
- `Marketplace plugins without plugin.json` — A command the marketplace entry defines by name can be missing; to keep it, ship it as a file in the plugin's commands folder.
- `Approval cards: shortcut / number keys` — Cmd+Enter on macOS or Ctrl+Enter on Windows/Linux usually no longer needs a second press. Number keys answer only while the card has keyboard focus; from an empty message box the shortcut allows and Esc denies.
- `SSH hosts need Claude Code 2.1.334` — Add before computers update if you install/serve it yourself, or updated computers might not start or reach SSH sessions.

> ⚠ Use full paths for files a local MCP server's configuration names — its start folder is now fixed (see above).

## Dec 1 · 18.19841.1 — Sessions, SSH, Fixes

- `OpenTelemetry service.name` — Changed from claude-code to claude-code-desktop when no service name is set, often on SSH hosts and in WSL. Update dashboards/alerts/filters matching claude-code to also match claude-code-desktop.
- `allowedWorkspaceFolders: ro / rw` — Where Claude Code managed settings apply (computer or Linux/macOS SSH host), file-tool changes to a ro folder are refused; set mode rw to let Claude edit. On SSH, if a listed folder is a broken symlink, list the project folders where it leads.
- `SSH launcher exit code 137` — Behind an organization launcher that stays running: once Claude Code runs, exit 137 counts as a kill; the app usually restarts Claude Code and continues the turn. The launcher shouldn't exit 137 for any other reason.
- `Worktree folder can't be set up` — A session you start usually starts in the project folder instead of stopping, with a notice; Claude edits your files directly on the current branch. Change Worktree location in Settings.
- `Deleting a local session` — You may not be able to resume its conversation in a terminal afterwards, including one continued there or opened by resuming/importing. Delete can offer to delete closed side chats.
- `Split view: other Code sessions` — Claude in a local session can open your other Code sessions beside it, not only ones it started; asks first in Manual, Accept edits and Plan. Opening can start it and continue its work.
- `SSH Password saved / Forget` — Dialog shows both whenever a password is saved, including one kept after your organization turned saved SSH passwords off. Select Forget to delete it.
- `Download replacing a file — fixed` — One cause of loss on network/virtual drives; saving there can still fail, sometimes silently, or lose the replaced file. Two simultaneous same-name downloads: second saves as e.g. report_1.pdf.
- `Branch pick without worktree — fixed` — Losing commits, edits or an ignored file such as .env; app now stops and says why. Not in third-party deployments.
- `Lost messages / unsaved edits — fixed` — Messages kept when conversation file locked/unreadable, Claude Code failed to start, or queued after rewind/edit; unsaved edits on close/archive/delete — app asks first or keeps the session; worktrees with work left on disk.
- `SSH faults; Rewind fork; file damage — fixed` — First messages refused/no-op/Manual, slow-link endings, commands stopped after reconnect, ProxyCommand on Windows. Fork Rewind restores only files edited in that fork. Also Files-pane full-disk emptying, marketplace folder moved aside, ~/.claude.json syntax-error reset in no-folder sessions.

> ⚠ For downloads replacing a file, choose a local folder on the computer that runs Claude instead of a network/virtual drive.

## Nov 24, 2026 · 7.37095.0

- `Delete no-folder session warning` — Warns before deleting, naming the files that would be lost with it.
- `Plugin hooks on macOS changed` — In Cowork and Chat, and Code tab of third-party deployments: some hooks can now block actions they didn't block before.
- `Python desktop extensions` — Packages and downloaded Python kept in Claude's data folder, so the app downloads them again after this update; without a package index/Python downloads, install/reinstall/start can fail.
- `Picture-in-picture removed` — For videos in pages shown in the app, including the built-in browser.
- `SSH hosts: Claude Code 2.1.331 + new helper` — Add both before computers update if you install/serve them yourself, or updated computers might not start or reach SSH sessions.
- `disableRemotePreviewScripts / disableBrowserExternalNavigation` — In Claude Code managed settings, also cover the Files pane, showing SSH/WSL .html files as code where either is true. In a new settings file add "parentSettingsBehavior": "merge" to keep Desktop's policy.
- `syncClaudeAiSkills / syncClaudeAiPlugins false` — Code sessions usually start without the synced skills/plugins, including required plugins and hooks. Third-party deployments don't get this content.
- `fileCheckpointingEnabled false` — Local Code sessions save no file snapshots; Rewind then restores only the conversation.
- `Local MCP tool timeout — fixed` — "Request timed out" after 60 seconds in Code, Cowork and third-party Chat; in Cowork/Chat a call can now run up to 3 minutes by default.
- `Unsaved work / incognito update — fixed` — Loss without warning quitting while Claude works, relaunching to update, or reloading; incognito chat lost on self-restart — update now waits up to 72 hours by default and asks before quitting.
- `Rewind / Stash / Discard — fixed` — Side chat rewinds only its conversation; main session restores no files while a side chat works; second rewind/edit says it leaves files. Stash/Discard dialog stops and names ignored/assume-unchanged files at risk.

> ⚠ Test your plugins' hooks on one Mac with this version before other computers update.

## Nov 20–19 · 6.28899.6 / .2 — Changes

- `Plugin themes: message styles + sound` — Sound plays only after you press the speaker in the session's title bar.
- `Nov 20: SSH hosts need Claude Code 2.1.330` — Add before computers take the update if you install/serve it yourself; until then they can't start SSH sessions there and may not reach running ones.
- `allowedMcpServers / deniedMcpServers reverted` — Back to pre-6.6395.0: in Chat/Cowork they don't apply to Settings > Developer servers, so stopped servers run again. To apply there, set desktopMcpServersListScope to all where you set them.
- `PostToolUse hooks: refused calls` — Managed-settings hooks no longer run for tool calls refused before the tool started; logs they write lose those entries.
- `(breaking) SSH ignores project plugin settings` — Project/local-scope plugins no longer reach the same path on the host — install there or at user scope. User-scope plugins the project turned off now do reach it, unless managed/user settings stop them.
- `Auto mode: any-package allow rules ignored` — E.g. Bash(pnpm dlx *); covers pnpm dlx, npm exec, yarn dlx, bun x, pnpx — safety check decides. A rule naming the package, e.g. Bash(pnpm dlx cowsay:*), keeps working.
- `Local file previews tightened` — No code run in a PDF, picture or video; only looks at PDFs. Embedded/called sites in HTML/SVG show as signed out; web content loads only after Load web content or opening it yourself.
- `SSH saved mode; browser ZDR limit` — Sessions saved in Auto/Accept edits/Bypass stay in Plan/Manual at launch if they moved there while closed. Built-in browser can't use claude.ai/artifact pages in Code at zero-data-retention organizations; not third-party.
- `allowedWorkspaceFolders: Plan mode` — Claude can read plans in Claude Code's plans folder and write there in Plan mode, though outside the listed folders.
- `SSH setup first-line check` — Won't connect to a Linux/macOS/Git Bash host whose login wrapper, ForceCommand or startup file drops/changes the first line setup prints; a banner before it is fine. ssh.log shows what came instead.
- `SSH/WSL file umask; load-changing env vars` — Files Claude creates follow a stricter login-shell umask — other accounts may be unable to read them. Sessions start without env vars that can change how Claude Code loads; the environment editor names saved ones and where to move them.

> ⚠ Breaking: SSH sessions ignore your computer's project plugin settings — install needed plugins on the host or at user scope.

## Nov 19 · 6.28899.2 — Fixes

- `Windows session start — fixed` — Failing when the organization sets hundreds of tool rules, allows marketplaces with very many plugins, or a session has very many saved approvals.
- `Remote MCP after outage — fixed` — Staying disconnected after e.g. a VPN drop; most https servers retried in background for about a day. Third-party managedMcpServers: retried when next used.
- `Managed plugins with own git repo — fixed` — Never installing; sessions fetch in background unless nonessential traffic is off (disableNonessentialTelemetry in third-party). Adds git and npm traffic.
- `Windows freezes / managed settings — fixed` — Likely cause with no Claude Code managed settings in registry; if you add them, app checks such as allowed SSH hosts can take about 6 hours, not 30 minutes, unless fully quit and reopened.
- `Stopped / Quick Entry messages — fixed` — Chat/Cowork message looking sent then disappearing on Stop before Claude read it — now Stopped with Retry. Quick Entry messages lost while main window loading.
- `SSH proxy URL — fixed` — "The proxy setting isn't a valid URL" when https_proxy/HTTPS_PROXY is host and port with no http:// in front.
- `"File has not been read yet" — fixed` — Edits on Sonnet 4.6, Opus 4.7 and newer after compaction, for an unchanged file outside the project already read in full.
- `zsh = word; WSL listing — fixed` — Shell commands stopping "not found" at a word starting with =, e.g. [ a == b ]. WSL starting a wsl.exe process for every folder when listing files.
- `Removed MCP server; shortcuts — fixed` — New session running a server just removed from ~/.claude.json when unreadable (not third-party). Terminal/Changes/Files/Rewind shortcuts doing nothing in a session's own window.

## Nov 17, 2026 · 6.6395.0

- `iPhone Duo in iOS Simulator pane` — Fold closed, half open, or open. Requires Xcode 27.1 or later; not yet in third-party deployments.
- `Wait for Claude Code download` — Sessions wait after an app update instead of starting a much older copy. Third-party: only Code sessions wait, and an older copy still starts if download doesn't finish in time.
- `(breaking) macOS user profile ignored` — Where a machine (computer-level) profile exists, a user-level configuration profile is ignored; diagnostic report afterward lists settings lost.
- `Approval shortcuts: second press` — Needed when keyboard focus is outside the approval card: first press moves focus to the button, press again after a moment to confirm. (Dec 1 later relaxed this.)
- `Transcript text size removed` — Transcripts read at one size; use zoom to make them larger.
- `Worktrees stop updating base branch` — And your checkout's files with it, in the background. Use git pull to update that branch.
- `Auto mode: wildcard shell rules ignored` — Some rules naming no program or starting with $HOME, in managed settings too; the safety check decides those commands.
- `Sandboxed commands: .git symlink quarantine` — A symlink appearing in a repository's .git folder during the session is renamed to .<name>.claude-sandbox-quarantine-<id>, or deleted if disk full/name too long. Rename back once no session uses the repository to keep it.
- `Admin-off MCP/extensions — fixed` — Staying available in open Cowork/Code sessions after an admin turned them off in the admin console. Not in third-party deployments.
- `Storage detached-HEAD worktree — fixed` — Settings > Storage offering to remove a worktree with a detached HEAD, which could lose commits on no branch.
- `Archive/Delete all; auto-archive — fixed` — Ending a still-running SSH task after app quit/update with no warning; automatic archive deleting new uncommitted files after its pull request merged.

> ⚠ Before updating: move settings you still need, including retention periods, from a user-level macOS profile to the machine profile.

## Nov 13–12 · 5.11492.5 / .0

- `Sandboxed shell commands ask first` — On macOS/Linux most ask in Manual and Accept edits; Auto checks many — a routine can stop at a prompt. To undo, add "autoAllowBashIfSandboxed": true to the sandbox block of ~/.claude/settings.json, creating it if needed.
- `Sandbox: worktree git limits` — git worktree add, move and remove fail, as does a commit in a worktree the session was not started in or given.
- `Allow rules naming a variable` — Some, such as Bash(NODE_ENV*), stop matching, so those commands ask for approval.
- `Workflows pause at usage limit` — Local sessions pause at your Claude plan's limit and continue after reset if within a day and Auto-continue when limits reset is on.
- `Developer > Export Configuration Template` — Exports ADMX and Profile Manifest policy templates for standard Claude Desktop, third-party inference, or both.
- `(breaking) Client certificates in browser/preview` — Sent only to sites device management lists in builtinBrowserClientCertificateHosts; a site requiring one stops loading until listed. Behind a proxy asking on every site, use *.
- `builtinToolPolicy ask rules with arguments` — E.g. Bash(curl *) in Code or Read(~/.ssh/**): now show the prompt on devices with their own Claude Code managed settings, unless those set allowManagedPermissionRulesOnly.
- `macOS update restart waits for keychain` — While locked, up to 72 hours. A locked keychain doesn't delay restarts timed by autoUpdaterEnforcementHours or installedUpdateEnforcementHours.
- `cleanupPeriodDays precedence` — One set on the computer in managed settings counts if server-managed set none and the person's own (default 30 days) isn't shorter. Not in third-party deployments.
- `"Needs approval" connector tools` — Local/SSH/WSL Code sessions except scheduled runs ask in every permission mode; outside Auto/plan the prompt can offer "Allow for this session". Not in third-party deployments.
- `SSH builtin transport MCP; Auto sub-sessions` — With sshTransport (beta) set to builtin, Mac/Linux hosts run claude_desktop_config.json MCP servers under Claude Code on the host, following host rules, stopping with the session. Auto: a Claude-started session can start more with no approval if Auto's check allows — 10 per message you type, 5 at once.

> ⚠ Breaking: list client-certificate sites in builtinBrowserClientCertificateHosts (or * behind an asking proxy) or they stop loading in browser/preview panes.

## Nov 10, 2026 · 5.1231.0

- `Scheduled task run status` — Cards can say "Last run failed", "Last run failed, will try again", "Needs input" or "Didn't run", or why a due run hasn't started, e.g. "Waiting for its previous run to finish".
- `Windows data: %LOCALAPPDATA%\Claude-Data` — New installs start there (Windows 10 21H2+ and Windows Server 2022, as on Windows 11); existing data moves there on Windows 10 21H2+. Microsoft Store and third-party deployments unchanged.
- `Computer use: "Use system shortcuts"` — Needed on Windows before it presses the Windows key with Tab, a number key or a symbol key.
- `File opening refuses install types` — Windows types that install/apply at double click: .msix, .appx, their bundles and encrypted forms, .msu, .ppkg, .xbap, .gadget, .sct, themes, styles and troubleshooter packs.
- `"Claude could not start" on Windows` — Can stop at launch when another program keeps using a needed file; at sign-in it stops with no message. Close other programs or restart, then open Claude again.
- `MCP allow/deny/plugins-only in Code` — Desktop-app MCP servers and extensions follow an administrator's managed-settings lists in Code sessions on this computer; the session's MCP list says which are kept out.
- `SSH/WSL worktree .git unusable` — Refused in most cases with the card saying why; such a session used to start without a worktree.
- `SSH jump hosts: no repeated redial` — Mac/Linux behind several jump hosts: once one asked for a password/code in this version, a dropped session retries rarely and tells you to sign in.
- `Scheduled notifications — fixed` — "Scheduled task skipped a step" when approval was needed and nobody was there; "A safety check blocked a step" in Auto mode.
- `Deleting a session leaving files — fixed` — Oldest of over 1,700 earlier conversations, saved command output/temp files after a mid-session folder move, and on Windows the conversation file after a data-folder copy move.
- `Network-path edits — fixed` — UNC shares, WSL folders, /net mounts: changing only the first match, replacing a whole file, or deleting/overwriting a notebook's first cell.

> ⚠ Expect Windows data to move to %LOCALAPPDATA%\Claude-Data on Windows 10 21H2 or later (Store/third-party unchanged).

## Nov 9–5 · 4.23118.1 / .0

- `Windows program lookup (e.g. git)` — Claude Code no longer finds programs it starts through network (UNC) or relative PATH entries, or behind a link to a network share. Where Git is found only that way, sessions use PowerShell instead of Git Bash.
- `macOS signing certificate changed` — Newer Developer ID certificate, same Anthropic team (Team ID Q6L2SF6YDW). Rules matching Team ID unaffected; rules pinning the certificate need the new one added beside the old.
- `Subfolder .claude/skills under sandbox` — Skills in a subfolder's .claude/skills no longer load during a session when the sandbox is on; start the session in that subfolder to use them.
- `"API Error: EPROTO: The TLS handshake failed" — fixed` — Replies stopping when the connection broke partway; Claude now keeps what arrived and continues.
- `Bash wrong folder; worktree menu — fixed` — Commands running in the wrong folder when several sent at once and an earlier one changed folders. Skills/commands/agents a worktree lacks (e.g. untracked) disappearing — main project copies listed and run there.
- `Minimize Terminal/Browser/iOS Simulator panes` — Minimized pane stays as a small live view in a chat corner or the session rail; expand or close it, and in a corner move/resize it. Not yet in third-party deployments.
- `Organization account block widened` — Once a member has signed in on a computer, the Claude API key, Console sign-in and the computer's own third-party setup are unavailable too while the block lasts.
- `SSH sign-in-every-time hosts; held messages` — Sessions ride out longer network gaps without a new sign-in. A message waiting over a day for its host stays above the message box until you press Send now.
- `SSH reconnect through slow proxy/jump host` — Mac/Linux: your message or Retry waits up to 90 seconds, unless the SSH config sets ConnectTimeout.
- `Cards at 400% zoom — fixed` — Permission/question cards and "Paused"/"Switched to" notices cut off with buttons out of reach in very short/narrow windows.

> ⚠ If you pin the macOS signing certificate itself, add the new certificate beside the old one; Team ID rules need no change.

_Coverage: Expanded toward a readable multi-page card, but still trimmed: many one-off crash, freeze, sign-in, dictation and UI fixes were shortened, combined or left off, especially in the Nov 10–24 and Dec 1 fix lists. Repeated SSH-version notices are kept per release; action-required, breaking, data-loss and permission changes were kept first._

---

**Damara Carlentine, Founder of Boots On The Ground AI, LLC** · [bootsagentai.com](https://bootsagentai.com)

A version-by-version reference to Claude Desktop changes from November 5 to December 10, 2026, for checking update actions, SSH requirements, and session fixes before updating.

v1.0 · Dec 19, 2026