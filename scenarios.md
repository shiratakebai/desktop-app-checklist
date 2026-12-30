# Walkthrough Scenarios

English | [简体中文](zh-CN/scenarios.md)

Combined scenarios exercise several items and the handoffs between them at once, which surfaces problems more readily than checking items one by one. To verify the checklist, pick the scenarios relevant to the product and run them in a real environment.

**Guidelines**: Choose scenarios by product; full coverage of every platform, device, and input method combination is not required. For scenarios that involve killing processes, disconnecting storage, overwriting, migrating, or uninstalling, use disposable samples and an isolated environment. When recording results, distinguish between two cases: evidence seen in the implementation, and behavior actually tested in the stated environment. Mark anything that could not be tested as "not verified".

Each scenario lists steps, checkpoints, and related items.

**Choosing by user moment**: The table groups scenarios by the moment the user is in, which shows which kinds of moments have not been walked through yet. The grouping is only for choosing scenarios and does not indicate priority. A scenario can appear under more than one moment.

| Moment | Scenarios |
| --- | --- |
| First use | S21, S23, S27, S40, S48 |
| Interruption | S05, S10, S32 |
| Leaving | S09, S11, S20, S41, S47, S50, S53 |
| Returning | S04, S26, S34, S41, S54 |
| Mistake | S42 |
| Environment change | S02, S07, S08, S12, S15, S16, S18, S22, S28, S29, S30, S33, S38, S45, S49 |
| System failure | S06, S13, S17, S31, S37 |
| Repetitive work | S19, S25 |
| After an update | S14, S24, S45, S52 |
| Migrating in / running alongside | S43 |

S01, S03, S35, S36, S39, S44, S46, and S51 test properties that hold at every moment (IME input, accessibility, local interface security, untrusted content, multilingual input, finding things in another language, what others can see, privacy and credentials) and are not listed in the table.

---

### S01 · Chinese or Japanese IME: confirm a candidate, then test save, undo, and Esc

Enable a Chinese or Japanese IME, type pinyin or kana in an input field, and press Enter to confirm a candidate. With the IME still on but no longer composing, press Ctrl/Cmd + S, Ctrl/Cmd + Z, and Esc. Then type more pinyin or kana and press Esc while the candidate window is open.

Checkpoints: Enter did not submit the content; the candidate window stays next to the insertion point; after confirmation, shortcuts and Esc worked and were not swallowed by IME handling; Esc during composition only cancelled the composition and did not close a dialog or panel.

Related items: INPUT-06 IME composition; INPUT-01 Platform shortcuts and the menu bar; INPUT-02 Dialog conventions

### S02 · Enlarge text, snap to half screen, unplug the dock

Set system text size to 125% or higher, snap the window to half of the laptop screen, move the window to an external display, then unplug the dock. With an unsent draft and an open menu, drag the window narrow enough to switch to a single-column layout, then widen it again.

Checkpoints: The main window, dialogs, menus, and key buttons can still be found and operated; the window returns to a visible area; the snap layout flyout can be opened, and the window fits into the selected zone; after crossing the layout breakpoint, the draft, selection, and focus are intact, and the menu has been repositioned or closed.

Related items: DISPLAY-01 System scaling; DISPLAY-02 Runtime display changes; DISPLAY-03 Mixed DPI; DISPLAY-04 Window size adaptation; DISPLAY-06 Text enlargement and reflow; WINDOW-01 Position and size restoration; WINDOW-02 Window state and system window management; WINDOW-12 Placement and stacking of owned windows

### S03 · Complete the core workflow with only a keyboard and a screen reader

Without a mouse, with NVDA, Narrator, VoiceOver, or Orca running, complete "launch → open or create → core action → save → close". Along the way, enter and leave an editing area once and close a dialog. Partway through typing in a text field, switch to another application and back, and continue typing. Finally, turn on voice control (Voice Access on Windows, Voice Control on macOS) and click a button by saying its on-screen label. Use a tool that reads the accessibility tree, such as a UI automation inspector or an AI agent that operates the desktop, to complete one main task from the accessibility tree alone. Then turn on the system high contrast setting (a contrast theme on Windows, Increase contrast on macOS, high contrast on GNOME) while the application is running, and move keyboard focus through a list and a menu.

Checkpoints: Every object and state is understandable; there are no keyboard traps; after a dialog closes, focus returns to the control that opened it; after returning from another application, typed text goes into the original text field at the original position; the screen reader announced that the save finished; voice control can click buttons by their on-screen labels; every control the task needs can be found and operated through the accessibility tree; under the high contrast setting, the focused item, the selection, and control boundaries are visible without restarting the application.

Related items: A11Y-01 Core workflows by keyboard; A11Y-02 Visible focus, logical order, focus return; A11Y-03 Assistive technology semantics; A11Y-04 Announced state changes; INPUT-02 Dialog conventions; AUTOMATE-02 Precisely addressable objects and actions; A11Y-05 Contrast and high contrast mode

### S04 · Filter a list, open details, go back, then trigger a background refresh

In a list, enter a filter, sort, and select several items. Open one item's details, return to the list, start renaming one item, and while typing, trigger an automatic refresh or sync.

Checkpoints: Filter, sort order, selection, scroll position, and tree expansion are unchanged; the refresh did not change the target under the pointer; an in-progress rename was not lost.

Related items: WINDOW-06 Workspace and view context restoration; DISPLAY-08 No flashing, no jumping, stable targets; INPUT-11 Multi-selection and batch actions; DATA-03 Protecting unsaved changes

### S05 · Out-of-order responses and account switching

Use throttling or a breakpoint so that the response to search A arrives after search B. In a networked product, switch accounts and then let a request from the previous account complete. Finally, start a search and close the window before the results arrive.

Checkpoints: The UI shows B's results; the previous account's response did not reach the new account's UI; no stale results appeared after the window closed.

Related items: TASK-11 Stale results do not override current intent; PRIVACY-05 Signing out and switching accounts or workspaces

### S06 · Save to an unwritable directory or full disk; test a forced kill separately

Using a sample document, make the target directory read-only or fill the disk, then save. Restore the condition and retry. In a separate round, edit past the autosave point, change a setting, then kill the process and relaunch. Repeat the forced-termination test with an encrypted sample document; load it from the recovery screen, edit it, save it, close it, and reopen it with a fresh configuration.

Checkpoints: The original file was not truncated to 0 bytes; in-memory content is still there and can be saved elsewhere; after the kill, the most recent autosave is recovered and the recovery UI shows its time; the setting changed before the kill is still in effect. Record the two tests separately; killing a process does not simulate power loss; the file saved after recovery still requires the original password to open; a password prompt during recovery alone does not show that the protection was kept.

Related items: DATA-06 Safe writes; DATA-02 Autosave and crash recovery; SETTINGS-04 Reliable persistence, tolerant of manual edits; DATA-01 Visible save state and one editing copy per file; HELP-03 Actionable, copyable error messages

### S07 · External replace-saves and renames; opening a cloud placeholder and content kept offline while offline

Use another editor to save an open file several times in a row (most editors write a temporary file and rename it), then rename the file and rename it back. Separately, take an online-only OneDrive or iCloud file, disconnect from the network, open it in the application, then index the whole folder. Then mark a piece of content with subpages and attachments to be kept offline, run the application's cache cleanup, disconnect from the network, restart, and open it. On removable media, open a file and close it, then eject the media while the application is still running. For a task that writes to removable media, connect another test drive under the same drive letter and run the task again. For an item with an edit made offline, use the command that frees up local space.

Checkpoints: Every external save is detected, not just the first; after the rename, the application tracks the file or offers to relocate it; the placeholder is not reported as corrupt, there is no blocking without feedback, and no mass download is triggered; content kept offline still opens after the cache cleanup and restart, and parts that could not be prepared were indicated before going offline; the media is ejected without quitting the application; the task stops before writing to the other drive; the offline edit is still there after space is freed.

Related items: DATA-07 External changes and conflicts; FILE-05 Network drives, removable media, and cloud placeholders; FILE-04 Move, rename, delete, and overwrite; NETWORK-11 Content kept offline; FILE-08 File locks and stale lock files; DATA-19 Deletion and overwrite safeguards for automatic and bulk changes; DATA-10 Protection for bulk deletion and migration

### S08 · Two clients edit the same content offline, then reconnect

Take two devices or two accounts offline at the same time. Edit different parts and the same part of one document on each, then reconnect. Also change an attachment and a setting on each side. Use a third client to delete one of the objects, set one device's clock a day ahead, and connect that device only after the deletion. Have the server reject one change for insufficient permissions.

Checkpoints: Conflicts are surfaced and both versions can be recovered; conflicts in attachments and settings are surfaced in the same way, with both versions recoverable; the pending sync queue is visible before reconnecting; the deleted object does not reappear because of the device that connected late; the order of changes does not depend on device clocks; the rejected change stays on the device with its reason and is not shown as synced.

Related items: DATA-07 External changes and conflicts; NETWORK-04 Visible sync queue; DATA-05 Version history and backup; NETWORK-10 Sync state follows confirmed versions

### S09 · Recovering a background tool with notifications off, a hotkey conflict, and the tray missing or collapsed

Turn off the application's notifications at the system level. Have another program take the application's global hotkey. Launch the application on a desktop without a tray (GNOME without extensions). On Windows 11, move the tray icon into the overflow area, close the window, and find the icon by following the notice. Pause a background task once, make it fail once, and let it recover. Restart Explorer in a test environment. Update the application once. With the final release package, turn on launch at login and look at the application's entries in the system's list of startup items. Where the system allows it, move the taskbar to the top or a side and open the panel from the tray icon. Turn on Sticky Keys and trigger the global hotkey by pressing its keys one after another.

Checkpoints: The settings page does not show the hotkey as active, and the notification setting states that notifications are turned off in the system; the application can still be reopened and quit through its icon, a menu, or the command line; the process can always be found and ended; the notice on closing the window said where the icon is; the tray icon and tooltip showed paused, failed, and recovered in turn; the tray icon came back automatically after Explorer restarted; after the update the icon was still where the user had placed it; the startup entries can be traced to the application, and no old entries were added by the update; the panel opens along the taskbar and is fully visible; with Sticky Keys on, the hotkey works and no modifier key stays pressed.

Related items: SYSTEM-04 Global shortcuts; SYSTEM-02 Tray or menu bar entry; SYSTEM-11 Alternatives when system features are unavailable; SYSTEM-03 System notifications and attention; SYSTEM-20 Tray icon placement, continuity, and status; SYSTEM-01 Launch at login; WINDOW-03 Clear close, minimize, and quit behavior

### S10 · Cancelling, sleeping, switching networks, and interrupting a long task

Start a download, conversion, or recording and cancel it partway. Start it again, close the lid for a few minutes, and wake the machine. Start it again and switch Wi-Fi or toggle a VPN. Finally, forcibly interrupt a recording or generation task and open the output in a downstream application. Schedule a task with no external side effects, keep the computer asleep through its scheduled time, and wake it after one missed run and again after several.

Checkpoints: The fate of partial output after cancellation is clear; after wake and network changes, the task either continues or fails clearly without a cascade of errors; the sleep prevention request is released when the task ends; the usability of the interrupted output and its secondary information are described separately; missed runs are shown as missed, and catch-up or skipping follows the stated policy, including for several missed runs; the task list shows the last actual run time and the next scheduled time.

Related items: TASK-03 Stop waiting, cancel the task, or revert the result; TASK-09 Sleep, wake, network, and device changes; TASK-12 Output after an interrupted long task; SYSTEM-08 Preventing sleep; TASK-05 Retry and idempotency; TASK-17 Scheduled tasks and missed runs

### S11 · Drag in from various sources; paste after closing the source; copy a secret, then plain text

Drag content in from a file manager, an email client, a screenshot tool, and a browser, and cancel one drag. Copy content in the application, close the window or quit, and paste elsewhere. Copy password or token A and wait for the clear timeout. Copy A again, then copy plain text B in another application, and wait for the timeout again.

Checkpoints: Every source produces drop feedback, and unsupported sources are explained; content can still be pasted after the source closes; target applications receive the correct format (test once each with a plain text editor, a document editor, and a chat application); in the first round A was cleared; in the second round B is still on the clipboard.

Related items: INPUT-09 Drag in; INPUT-10 Clipboard formats and lifetime; INPUT-13 Drag out; INPUT-21 Dragging within the application; PRIVACY-07 Displaying and copying sensitive content

### S12 · Moving a project to a new drive, user name, and machine; case-conflicting names

Move a project folder, together with the images, attachments, and fonts it references, to another drive or another computer with a different user name. Place `Readme.md` and `readme.md` in the folder and sync it to a case-insensitive file system.

Checkpoints: Resources can be relocated, a single relocation fixes the whole batch, and records for missing resources are not deleted; files that differ only by case are not silently overwritten, and the resolution is clear.

Related items: DATA-11 Relocating external resources; DATA-09 Transparent, movable data location; FILE-03 Paths, characters, and name collisions

### S13 · Back up during editing and restore to an empty directory; export a complex project

While editing is in progress, export using the application's backup feature, copy the result to an empty directory or another computer, and restore it. Separately, export a project with multiple layers or sheets to an open format and open it in the target application. When saving or exporting, enter a name without an extension, then switch to another file type; do this once more where the completed name matches an existing file. Two more checks. First, sync and back up, delete or change the data on another device, restore the backup while offline, and reconnect sync. Second, restore an encrypted export or backup into a new, isolated account or a different service instance.

Checkpoints: Restored data includes the latest changes and attachments, and databases in use were exported through a backup interface; the scope and losses were stated before export; users can tell the full project apart from the delivered output; the extension of the saved file matches the selected type, and an existing file is replaced only after confirmation; after reconnecting, the restored content is not deleted again by the remote state, or the user can keep the restored copy and confirm what is replaced; an unsupported restore target states the reason (bound to an account, a changed key, a wrong password, or a damaged file).

Related items: DATA-05 Version history and backup; DATA-08 Import, export, and data portability; DATA-07 External changes and conflicts; DATA-10 Protection for bulk deletion and migration; DATA-17 Recovery conditions and protection scope for encrypted data; NETWORK-10 Sync state follows confirmed versions; DATA-06 Safe writes; FILE-01 Platform file dialogs and persistent access

### S14 · Upgrade with the final release package; go back to the previous version; open a copy of the data in the older version

Upgrade from the previous version using the installer that is actually distributed, then sign out and back in. Check launch at login, file associations, recent files, and sandbox grants. Then place an older backup next to a copy of the data, install the previous version, and open the copy. If the product has been renamed or its distribution identity has changed, upgrade from the last version before the change. Prepare a document whose results depend on calculation rules, note the results in the old version, then open and save it in the new version. In products that need inbound connections, allow the application in the system firewall and change one of the resulting rules. Update once from the previous public version through the in-app updater, then check the firewall rules and the icon pinned to the taskbar or Dock. On Windows, turn on controlled folder access, allow the application, and write to a protected folder before and after the update. On macOS, turn off background activity for the application in system settings and update once more through the in-app updater. Also let an update finish downloading without quitting the application, dismiss the first prompt, keep editing for a while, and confirm that the pending state can still be found in the interface. Leave an unsaved change, then restart from the pending-update command. For products that depend on a separately updated runtime, after the runtime updates, compare the runtime version actually in use before and after the restart in the About page or diagnostic information. When the product manages its own updates, go back to the previous version using the method the application provides. In a test environment, have the update source offer an older signed update package under a higher version number. In the same environment, end the update process in the middle of an installation, and separately remove one program file, starting the application after each. Where the test service can refuse old versions, start an older release package while signed out and have the service refuse it as too old.

Checkpoints: Registrations and grants work after the upgrade; when the upgrade changes the data format, this was stated beforehand and a pre-upgrade copy was kept; when the older version opens newer data, it refuses clearly, opens read-only, or enters a recovery flow, and the data is not damaged; when a safe downgrade is not possible, the reason is given; after a rename, the existing installation is recognized and settings, data, and credential access carry over; calculation results match the old version, or the difference was explained before conversion; the in-app update completes download, verification, replacement, and restart; no forced restart happens while editing, and the pending update can still be found in the interface after the prompt is dismissed; before the restart, the user is prompted to handle unsaved changes; after the restart, the new version is running, and so is the new version of the runtime it depends on; the firewall rules still apply, and the changed rule was not reset; writing to the protected folder still works after the update; the pinned icon still works and the running window is grouped with it; the older version does not replace data written by the newer version with the older backup; after going back to the previous version, the data is usable or can be restored from the pre-upgrade copy; the older update package is rejected even though the manifest gives a higher version number; after the interrupted update, the previous version starts, or the application reports that the installation is incomplete and offers repair or reinstallation; a missing program file is reported in the same way; with background activity turned off, the update completes, or the reason and a way to open the system setting are shown; settings and user data are kept; when the service refuses the old version, the minimum version and an update path that works without signing in are shown, managed devices state whom to contact, and an alternative such as a web client is pointed to when the device cannot be upgraded.

Related items: INSTALL-05 Program rollback and data downgrade; SETTINGS-08 Migration on upgrade; SYSTEM-01 Launch at login; FILE-01 Platform file dialogs and persistent access; INSTALL-02 Versions and update responsibility; INSTALL-08 Update download and installation; SYSTEM-17 Launch entries and running windows are one item; DATA-13 Handling corrupted data files; INSTALL-07 Update authenticity; INSTALL-03 Update preferences; DATA-03 Protecting unsaved changes; INSTALL-04 Usable after a failed update; INSTALL-14 Update path after the service retires old versions; INSTALL-12 Signing, source verification, and system gatekeeping

### S15 · Switch keyboard layouts; browse remotely loaded items with arrow keys

Switch to a non-US keyboard layout (German, French, or Japanese) and test punctuation shortcuts and normal character input, including characters such as @ and { typed with AltGr on Windows. Then switch to a non-Latin layout (Russian or Greek) and test Ctrl + C and Ctrl + S. Move between items in a list or tabs using only arrow keys, where each item's content loads remotely.

Checkpoints: Shortcuts are displayed for the current layout and can be triggered; AltGr combinations type characters and do not trigger Ctrl + Alt shortcuts; under the non-Latin layout, Ctrl + C and Ctrl + S still work; arrow key browsing did not trigger external actions or irreversible changes, and previews loading with the selection did not block further movement.

Related items: INPUT-01 Platform shortcuts and the menu bar; INPUT-26 Keyboard layouts and character input; INPUT-17 Separating browsing from activation; INPUT-04 Customizable shortcuts

### S16 · Change settings on another device and sync

For products with settings sync: on a desktop, change a local path, a device selection, and a shortcut, then check on a laptop.

Checkpoints: Machine-specific values did not overwrite each other; platform-specific shortcuts are kept separately; credentials were not synced.

Related items: SETTINGS-06 Exportable, editable, syncable configuration; SETTINGS-05 Clear scope

### S17 · Temporarily disable extensions to troubleshoot, restore, then export a diagnostic bundle

Install a plugin that fails or breaks the layout, confirm the problem in safe mode or with temporary isolation, then leave temporary mode and return to the original environment. Export a diagnostic bundle, extract it, and review it. Before exporting the bundle, raise the log level temporarily or start a network capture, reproduce the problem, and stop. Then prepare a submission through the feedback entry point. Use the same test marker string during sign-in, sharing, and one failure recovery; after exporting the diagnostic bundle, search for it in the log directory and rotated logs as well.

Checkpoints: Temporary mode did not change the original configuration; plugin states are restored after troubleshooting; the bundle describes its contents and can be previewed before sending; test markers placed in file names, paths, and the personal dictionary do not appear in the bundle; the capture's state and stop control are visible while it runs, and the log settings return to their previous values afterward; before submitting, it is clear who can see the description and each attachment; the test marker does not appear in the logs, rotated files, or the diagnostic bundle.

Related items: HELP-07 Safe mode and self-recovery; HELP-05 Diagnostic logs and bundles; HELP-06 Feedback entry point

### S18 · Sign in, download, and update behind a proxy; cancel one authentication

In a supported proxy environment, sign in, call the core API, load images, download a file, and check for updates, in that order. Behind a proxy that performs TLS inspection, with its root certificate deployed to the system, sign in, update, and install a plugin. Cancel a browser sign-in partway through, then complete a full sign-in. Behind a proxy that requires authentication, sign in, check for updates, and install a plugin from the interface and, where provided, from the command line. Then, in a new session that has not authenticated, start several requests at once, cancel the proxy authentication prompt once, and enter wrong credentials once. With no matching client certificate installed, connect from the interface and, where provided, from the command line to a server that requests an optional client certificate. Then install two matching test certificates and, in separate connections, choose one, change to the other, and cancel once. Finally, connect to a server that requires a client certificate, cancel the selection, then choose a certificate and retry.

Checkpoints: Every path goes through the proxy, and failures identify which service failed; after cancelling sign-in, the user returns to the original screen with input intact; after signing in, the user returns to the correct window and task; with the root certificate deployed to the system, sign-in, updates, and plugin installation connect without turning off certificate verification; behind the authenticating proxy, every entry point passes authentication, the message distinguishes a proxy authentication request from a lost connection, after the prompt is cancelled or the credentials are rejected, it does not reappear for each pending request, the original task states that authentication failed and completes when the user retries; when the client certificate request is optional and no matching certificate is installed, every entry point connects without one; the server received the certificate the user chose, and after the cancellation it still received the request, without a certificate; when the server requires a certificate and the user cancels, the application states that a client certificate is required, and the connection succeeds after a certificate is chosen.

Related items: NETWORK-05 Proxies and corporate networks; NETWORK-07 Sign-in return path; NETWORK-01 Connection state and proxies; NETWORK-08 Transport encryption and server identity; NETWORK-12 Client certificates

### S19 · Repeated successes and repeated failures

Run a batch save twenty times in a row. Let reconnection fail ten times in a row. Repeat an action that produces the same error. Keep typing in another application while these run.

Checkpoints: Success feedback is lightweight and local, with no twenty toasts; failure messages are grouped, and the important one is still findable with an actionable option after the toast disappears; none of the messages took focus from the other application.

Related items: SYSTEM-03 System notifications and attention; HELP-03 Actionable, copyable error messages; WINDOW-08 No focus stealing; SYSTEM-16 In-app notices and notice history

### S20 · Resource usage when hidden and idle

Minimize the window or hide it in the tray for thirty minutes. Separately, leave it visible but untouched for ten minutes. Also minimize the window while a continuous task such as playback, recording, or a transfer is running. Record visible idle, hidden idle, and continuous task states separately. On a laptop, unplug the power or turn on the system's power saving mode and repeat the hidden idle test, starting a deferrable indexing or maintenance task during it and plugging the power back in afterwards. Record the "Power usage" column in Task Manager, or the "Energy Impact" and "Graphics Card" columns in Activity Monitor. With the computer plugged in, start a rendering or conversion task, then minimize the window and, separately, switch to another application, and compare the time taken with the time when the window stays in front. On a dedicated test machine or virtual machine, limit the available memory and watch how the application's usage changes. Do not cause overheating or near-exhaustion of memory on a computer in daily use.

Checkpoints: CPU usage is near zero, memory does not keep growing, and there is no pointless disk or network activity; unnecessary animation and polling have stopped or slowed down; on battery or in power saving mode, background activity is reduced further, and the deferred task states why and resumes once power is reconnected; the high-performance GPU is not used while only the ordinary interface is shown or after graphics work ends; with the computer plugged in, the time taken when minimized or switched away is close to the time with the window in front; when available memory is limited, the application's usage drops and unsaved content is kept. The resource budget is set by the product; monitoring products are exempt for their necessary work.

Related items: TASK-08 Idle resource budget; SYSTEM-02 Tray or menu bar entry; TASK-18 Resources do not accumulate over long runs and repeated use; TASK-19 Adapting resource use to power, thermal, and memory conditions

### S21 · Open an unfamiliar project: view read-only first, then grant trust

Download a project or document containing build scripts or macros, open it directly, and read it. Then grant trust once. Then open another new file in the same folder. Separately, download a Markdown or SVG file that contains scripts, event handlers, and links to application commands, open it from a different folder, and click its elements.

Checkpoints: No script ran on open, and the UI explained which capabilities were suspended; the grant stated whether it covers this time, this file, or this folder; the new file in the same folder was not trusted along with it unless the grant stated that it covers the folder; hovering over external links in the document shows the real target; in the Markdown or SVG file, scripts and event handlers did not run, and clicking its elements did not trigger application commands.

Related items: TRUST-01 Restricted view first; TRUST-02 Clear scope of trust; TRUST-04 Verifiable link targets; TRUST-07 External content is displayed passively

### S22 · License expired and the old device is gone

Launch with an expired trial or subscription account. Then simulate an unreachable license server. Finally, activate on a new device while the old device is unavailable.

Checkpoints: After expiration, users can still view and export their work and know which parts cannot be exported; with the server unreachable, network failure is distinguished from an invalid license, and the application did not close in the middle of a save; the new device can be activated through remote deactivation or a support path.

Related items: LICENSE-01 License state and available scope; LICENSE-02 Retrieving existing work after expiration; LICENSE-03 Handling failed verification; LICENSE-04 Changing or losing devices; DATA-08 Import, export, and data portability

### S23 · Silent deployment on an isolated network, then a policy lock

On a machine without internet access, deploy using the administrator's silent install command. Then push a policy that locks "Automatic updates". Sign in as a standard user and use the application.

Checkpoints: Installation did not stall on a hidden dialog, and the administrator received the result and any failure reason; the first launch did not require downloading a runtime or activating online; the locked setting shows that it is managed, and the user's change is not shown as saved; configuration is written to the standard user's own directory.

Related items: MANAGED-01 Unattended deployment; MANAGED-02 User and machine scope; MANAGED-03 Visible policy control; MANAGED-04 Complete path for isolated networks; SETTINGS-05 Clear scope; INSTALL-03 Update preferences

### S24 · Recovering from a failed extension update

Install several extensions. Let one of them update automatically to an incompatible version. Then disable it, roll it back, and uninstall it.

Checkpoints: When the update fails, the main application and other extensions still work; the UI shows which extension updated and when; after disabling, its background tasks have stopped, or the UI stated that a restart is needed; uninstalling did not delete content the user created; data and settings compatibility was stated before rollback.

Related items: EXTEND-02 Identifiable origin and dependencies; EXTEND-03 Controlled updates; EXTEND-04 Effects of disabling and removal; HELP-07 Safe mode and self-recovery

### S25 · Unattended batch conversion with one failure

Use the command line or scripting interface to convert a batch of files into a specified directory, with one deliberately corrupted input file. Have the caller judge the result by exit code. Then run it again.

Checkpoints: Success or failure of each file can be determined from the exit code or a result file, not only from printed text; no hidden dialog is waiting for input; the rerun did not duplicate the previous run's successful output; steps requiring interaction are documented.

Related items: AUTOMATE-01 Composable entry points for repetitive tasks; AUTOMATE-03 Determinable input, output, and completion; TASK-05 Retry and idempotency; TASK-03 Stop waiting, cancel the task, or revert the result

### S26 · Searching for something that exists and finding nothing

In a previous session, set a search scope or exclusion (current folder only, exclude a type, regex enabled). Close the application. After reopening, search for an object within the scope, then for an object that is excluded, then widen the scope as suggested and search again.

Checkpoints: The object within the scope is found; the current scope and active mode are shown near the search field; with no results, the UI suggests widening the scope or checking the conditions, and after widening, the excluded object appears in the results; the result list can be traversed with the keyboard and returns to the original position.

Related items: FIND-01 Visible scope and exclusions; FIND-02 Recognizable matches, navigable results; FIND-03 Visible matching mode; HELP-02 Empty states that suggest a next step

### S27 · First core task on a fresh system; decline a component download once

On a supported system with no development tools or extra runtimes, install the final release package as a standard user. Use a feature that needs an external component for the first time, then decline the component download once. Install into a directory whose path contains non-ASCII characters, then use one feature that depends on bundled resources (language resources, templates, fonts, or offline data) and one that depends on a helper executable. On an Apple silicon Mac without Rosetta installed, install and start the product, and use its helper executables and plugins.

Checkpoints: No hidden dependency on PATH or the development environment; the missing component has a name, purpose, and download path; after declining, the user can quit or keep using other features; bundled resources and helper executables for the target architecture are found and run; for resources the product declares as on-demand, both declining the download and placing the resources offline in advance have been tested; without Rosetta, installation and startup complete, and a plugin that is not loaded because of its architecture is identified with the reason.

Related items: INSTALL-09 Runtime dependencies on a fresh system; COMPONENT-02 Acquiring and removing on-demand resources; INSTALL-01 Installation scope and first launch; INSTALL-12 Signing, source verification, and system gatekeeping; INSTALL-11 Processor architecture; COMPONENT-03 Identity and lifetime of helper processes; INSTALL-13 Run unelevated, elevate on demand

### S28 · Launch from a DMG or read-only share and save; then move the program

Launch from a read-only share or a mounted DMG, read and save once; where the platform allows, move the running program, then trigger a helper feature that has not loaded yet.

Checkpoints: Nothing is forced into the program directory; the data location is clear; lazily loaded resources and helpers are still found, or a clear restart prompt appears.

Related items: INSTALL-10 Running from a read-only or protected location; COMPONENT-01 Coexistence with system copies; DATA-09 Transparent, movable data location

### S29 · Stable and beta side by side; switch system user; uninstall one

Install the stable and beta releases side by side, launch each and open a file externally; switch to another system user and launch again; select several associated files in the file manager and open them together; finally uninstall one of the two.

Checkpoints: Instance locks and open routing are not confused; no cross-version configuration is overwritten without notice; user data stays isolated; uninstalling does not affect the other version; all of the selected files opened, following the product's window rules.

Related items: WINDOW-04 Multi-window and multi-instance rules; WINDOW-05 Routing on relaunch and external open; MANAGED-02 User and machine scope; INSTALL-06 Uninstallation scope

### S30 · Incompatible tool of the same name on PATH; paths with spaces and non-BMP characters

Place an incompatible FFmpeg, Python, or download engine of the same name on PATH; give the user directory, temp directory, and resource directory names with spaces, emoji, and non-Latin characters.

Checkpoints: The application uses the intended component; no wrong copy is called, no command is split, no characters are mangled; component versions are identifiable.

Related items: COMPONENT-01 Coexistence with system copies; FILE-03 Paths, characters, and name collisions

### S31 · Kill the conversion helper; then quit normally and kill the main program

While editing a document and running a conversion, kill the conversion helper; then test a normal quit and a forced kill of the main program, checking for leftover processes, lock files, and ports. Quit again, choose Cancel at the unsaved-changes prompt, keep editing, and save. Quit once more while saving fails. Finally, quit from the tray menu and a shortcut almost at once. In products that change system-wide settings (proxy, power, Do Not Disturb), force-quit the main program while the setting is in effect, then launch it again. Separately, change the system proxy by hand while the setting is in effect, then quit normally.

Checkpoints: The local failure does not lose other edits; the failed object and recovery entry are clear; no child processes, capture, or ports remain after exit; the next launch is not blocked by a stale lock file; changes made after cancelling the quit can be saved; when saving fails, quitting stops and the application remains usable; simultaneous quit requests run the quit sequence only once; system settings are restored, or the next launch reports what was left behind and offers to restore it; the value changed by hand is kept.

Related items: TASK-14 Keeping work through subsystem failures and resource exhaustion; COMPONENT-03 Identity and lifetime of helper processes; FILE-08 File locks and stale lock files; WINDOW-03 Clear close, minimize, and quit behavior; DATA-02 Autosave and crash recovery; SYSTEM-13 Restoring changes to system-wide settings

### S32 · Two applications competing for media control

Play music first, then play an attachment in the application under test; use the headset media keys and the system media controls; adjust per-application volume; stop the attachment and press the media key once more.

Checkpoints: Now-playing information and the controlled target are correct; no unprompted exclusive access or changes to other applications' audio; system volume applies; the per-application volume list shows the application's own name, not a helper process's; media keys are not captured after playback ends.

Related items: MEDIA-01 System media controls and now-playing information; MEDIA-02 Volume, mixing, and exclusive access; COMPONENT-03 Identity and lifetime of helper processes

### S33 · Confirm the capture source, then lose the capture target

Select a muted or signal-less input, check the preview, then switch to a working input; capture a single window, close that window, watch the recording or the receiving side for a while, then stop capturing. In products that can capture sound, capture a single window with sound included while another application plays audio. In products with push-to-talk, hold the key, click into a text field, and release the key there. With Bluetooth headphones playing music, start the application and open the preview before a call with the computer's own microphone selected. With HDR turned on in the system, take a screenshot or record the screen.

Checkpoints: The missing signal is visible before starting; the actual capture state is shown throughout; after the window closes, the output stays blank or capture ends, and no other window, application, or display appears in it unless the user picks a new target; the scope of the sound was shown before starting and matches what the recording or the receiving side contains; after push-to-talk is released, the microphone is off; stopping releases the device; the headphones keep their music quality until a call that uses their microphone starts; the image captured with HDR on is not washed out or overexposed.

Related items: MEDIA-03 Confirming the capture source; MEDIA-04 Actual capture state and stop control; MEDIA-05 Confirming the screen capture scope; DISPLAY-10 Color management and HDR

### S34 · Source changed before resume; problematic names, checksums, and disk space

Quit halfway through a download, replace the file at the same server address with another version, then launch and resume. Separately: download the same file twice, use a suggested file name containing path fragments and a reserved name, download a file with a wrong checksum; fill the target disk and the temp disk in turn. Then download a document and an archive with the application (in products that can extract archives, also extract it with the application), and open each with the system default program.

Checkpoints: The two versions are not spliced together; resume information is kept; name handling stays inside the target directory and does not overwrite silently; partial files are not treated as final results; a wrong checksum is not shown as success; running out of space keeps the recovery context; downloaded and extracted files carry the origin mark and go through the system's trust checks when opened with another program.

Related items: TASK-04 Pause and resume; TRANSFER-01 Integrity verification; TRANSFER-02 Boundary between partial files and final results; FILE-03 Paths, characters, and name collisions; DATA-06 Safe writes; TRUST-06 Handing over origin marks on downloaded content

### S35 · Reach the local interface from unexpected callers

In an authorized test environment, try to reach the application's local service and IPC entry points from another device on the LAN, from an ordinary web page, and from another system user. Then, from a web page and the command line, launch the application through protocol links with unusual arguments (extra command-line options, file paths, overly long strings).

Checkpoints: Sample data cannot be read and unauthorized actions cannot be triggered; listening on loopback alone is not treated as the whole authorization mechanism; legitimate callers still work; unusual arguments are rejected or ignored and are not treated as commands, launch options, or file operations.

Related items: PRIVACY-09 Access boundaries of local services and IPC; AUTOMATE-04 Delegation that can be enabled, stopped, and reviewed; MANAGED-02 User and machine scope; SYSTEM-06 Protocols and deep links

### S36 · Import archives with escaping paths or huge expansion; modify a signed document; export a sample with hidden information

Import an archive containing `../` paths and symbolic links; open a small sample that declares a huge decompression dictionary or image size; view the signature details of a test-signed document, modify it and save a copy, then run the application's repair on a damaged copy; share and export a sample containing author, location, comments, and hidden content; redact a passage in the sample and export a copy for sharing. In products that sync or share folders, put a symbolic link or directory junction that points outside into the folder, then sync or share it, and create an item under the link's path from another device.

Checkpoints: The import stays inside the target directory; the oversized sample is announced before processing and can be cancelled, the application stays responsive, and other unsaved work remains; the signature status updates after the change, and the repaired copy is not shown as validly signed; private metadata is identifiable and removed as chosen; required content and dependencies are not removed by mistake; in the shared copy, redacted text cannot be copied, found by search, or recovered by removing the overlay; content outside the folder was not sent, written, or deleted, and skipped links were listed.

Related items: TRUST-05 Directory boundaries for archives, sync, and sharing; PRIVACY-11 Hidden information in exports and shares; DATA-08 Import, export, and data portability; TRUST-10 Resource limits for external files; TRUST-09 Document signature status

### S37 · Launch with a corrupted data file; shut down while editing and downloading

Corrupt a few bytes of the data file with a hex editor and launch. Separately, shut down or sign out while an edit and a download are in progress, then check after the restart.

Checkpoints: The corrupted file is not overwritten with defaults, a recovery or export path is offered, and there is no crash loop; state is saved quickly on shutdown and any shutdown block states its reason; the session is restored after the restart.

Related items: DATA-13 Handling corrupted data files; SYSTEM-12 Shutdown, sign-out, and system restart; DATA-02 Autosave and crash recovery

### S38 · IPv6-only network; certificate failure; clock and time zone changes during a task

On an IPv6-only test network, sign in, make core requests, and download; use a test certificate to force identity verification to fail; move the system clock forward and back while a task runs. Products with reminders or schedules prepare three samples in advance: a reminder that follows local time, an event fixed to a specific time zone, and a date-only item. If the fixed-zone event supports reminders, set one to fire during the test and note its UTC time. Change the system time zone, across a date boundary for the samples, while the application is running. Then change an unrelated setting on a schedule's edit page and save it. Let a background connection keep meeting the invalid certificate and cancel the prompt once. While signed in, have a test network answer the renewal of the sign-in session with a captive portal page, then restore the network.

Checkpoints: No hidden IPv4 dependency; a failed verification does not turn into an insecure connection; errors are distinguishable; the clock jump causes no retry storm or absurd durations; times in open views and reminders that follow local time use the new zone and fire at the matching moment; events fixed to a time zone keep their original local time, and their reminders fire at the noted UTC time; date-only values stay the same; the edit page and the list show the same date, and saving an unrelated setting does not change the schedule; after the cancellation, the certificate prompt does not return on its own, and the status shows the reason; the user is still signed in once the network is restored.

Related items: NETWORK-09 IPv6 networks; NETWORK-08 Transport encryption and server identity; NETWORK-01 Connection state and proxies; TASK-09 Sleep, wake, network, and device changes; LOCALE-04 Time zones and time display; NETWORK-02 Timeouts and reconnection

### S39 · Multilingual input and authentication forms

Type composed emoji, combining marks, and Arabic file names; enter numbers in a decimal-comma region; enter several quantities and switch languages; paste a complete password and verification code from a credential manager; submit a form with one invalid field. With Caps Lock on, focus the sign-in, unlock, and change-password fields in turn, then turn Caps Lock off while the field still has focus. Where the in-app sign-in page offers a passkey, sign in with one.

Checkpoints: Editing does not split characters; the real identity of file names is clear; number parsing matches display; plural grammar is correct; authentication needs no manual transcription; the error points to the field and valid input is kept; every password and PIN field shows the Caps Lock notice, and it disappears as soon as Caps Lock is turned off; the system passkey interface appears, or sign-in is completed in the system browser.

Related items: INPUT-07 Standard text editing behavior; LOCALE-02 Complete translations; LOCALE-03 Dates, numbers, units, and currency; LOCALE-07 Numeric input, copying, and precision; LOCALE-06 Right-to-left scripts; INPUT-18 Input constraints and inline correction; INPUT-19 Assisted authentication

### S40 · Purchases, license materials, and policy access

Go through a trial and purchase flow in a store sandbox or with a test account and check the final charge terms; restore the purchase after reinstalling; look up third-party licenses and the accepted terms while offline.

Checkpoints: Cost and renewal terms are complete before purchase; entitlements can be restored or the identity mismatch is explained; license materials and policy text are reachable.

Related items: FAIR-05 Clear pricing, trial, and renewal terms; LICENSE-04 Changing or losing devices; COMPONENT-04 Third-party licenses and notices; PRIVACY-12 Terms and privacy policy remain accessible

### S41 · Leave mid-draft, close, and relaunch; finish reading on another device

Write a draft in two objects without submitting, then switch to a third object. Close the window and relaunch, then wait longer than the autosave interval, force-quit, and relaunch again. On another device, read the new content in one of the objects, then return to this machine.

Checkpoints: The list or a central entry point shows which two objects have unfinished work; the drafts survive the relaunch and the forced quit, and the marker disappears after submitting; content read on the other device shows as read here, and the badge updates.

Related items: DATA-14 Unfinished work is discoverable after leaving; SYSTEM-14 Accurate unread and pending state; DATA-02 Autosave and crash recovery; DATA-07 External changes and conflicts

### S42 · Recovering from a wrong deletion, overwrite, or click

Delete several objects in a batch, restore one with undo, and recover the rest from the trash or the application's restore entry point. Import a file that overwrites existing content, then undo. Generate a preview for a batch rename or sync; before running it, modify one of the targets and add a file from another client, then run it. Copy a file onto one with the same name, choose to replace it, and then undo the copy. Make a change in each of two windows, switch focus, and press Ctrl/Cmd + Z. Mess up a group of settings and reset that category. Perform a frequent action that takes effect immediately (move, archive, or send), then undo it. Select a few characters in an inspector or rename field, press Delete, then press Ctrl/Cmd+A. Look at the confirmation when deleting an object.

Checkpoints: Deleted objects can be recovered with their location and properties unchanged; the import can be undone, and manual edits made before the import remain; targets modified after the preview are skipped or previewed again, and the added file is not overwritten or deleted without confirmation; the replaced file can be recovered, or the UI said before replacing that it could not be, and the undo confirmation named the step being undone; undo affects only the object that has focus; the reset stated its scope before running, and settings in other categories were unaffected; the immediate action could be undone within the undo period, and the UI showed where to undo; edit commands act only on the text in the field, and objects selected in the list are unaffected; confirmations for irreversible actions name the object or state the count.

Related items: INPUT-14 Undo over confirmation; DATA-04 Undo and redo targets; DATA-10 Protection for bulk deletion and migration; FILE-04 Move, rename, delete, and overwrite; SETTINGS-07 Reset by category; INPUT-24 Edit commands act on the focused area; DATA-16 Previewing and simulating bulk changes; DATA-19 Deletion and overwrite safeguards for automatic and bulk changes

### S43 · Migrating from a similar product

In the shortcut settings, choose the scheme preset that matches a comparable product. Export a batch of tagged or categorized objects from the similar product and import them. In a submit-style input, press the send key that was habitual in the previous product. After installing a new major version, import settings from the previous version. Import a file whose extension does not match its actual format, such as an HTML table named `.xls`.

Checkpoints: The preset is available, and after applying it a key lookup returns the right action; the import offers a choice of how tags are merged, and the result states what was discarded; the send key can be switched and is not reverted by "reset all shortcuts"; the imported settings take effect, and obsolete ones are explained; the format mismatch is stated.

Related items: INPUT-04 Customizable shortcuts; DATA-08 Import, export, and data portability; INPUT-22 Configurable send key in submit-style inputs; SETTINGS-08 Migration on upgrade; DATA-18 Import interpretation and foreign formats

### S44 · Find settings, commands, and collapsed panels after switching the UI language

Switch the UI to Chinese or another non-English language. Search for settings and commands such as font, proxy, and shortcuts by English name, by localized name, and by pinyin initials. Search for an advanced setting that is hidden by default and for a setting that appears only in a dialog. Then search for a word that appears only in a setting's description, not in its label. In a product with several components or contexts, switch to another component and repeat the same query. Collapse the sidebars and panels by dragging, by shortcut, and by button, then restore each one without consulting the documentation. Using only the keyboard, press F6 to move between regions.

Checkpoints: Both the English name and the localized name find the item, and results show the English name; advanced settings and settings inside dialogs can be found, or the results indicate where they are; a word from a description finds its setting, and when nothing matches it is clear whether the setting does not exist or is outside the current component; unavailable commands show the reason; each way of collapsing leaves a visible control for restoring the panel; F6 moves focus one region at a time and handles collapsed regions consistently.

Related items: LOCALE-05 Multilingual text handling; SETTINGS-02 Searchable settings; INPUT-05 Command palette; APPEARANCE-05 Adjustable, resettable panels; A11Y-01 Core workflows by keyboard; LOCALE-02 Complete translations

### S45 · A multi-user host with non-persistent profiles: sign in twice, with an update in between

On a Windows multi-session host that uses roaming profiles or a profile container, install the final release package per machine. As a standard user, launch the application for the first time, change a few settings, turn on launch at login, sign out, and sign in again. While a second user is signed in and using the application, trigger an update.

Checkpoints: The application starts for a standard user, and a failed start shows a visible reason; after signing in again, settings and the launch-at-login choice are still there and first-run onboarding does not reappear; the application's share of the profile matches the directories the documentation lists as discardable; the update does not close the instance the other user is working in, or that user is notified first and can save.

Related items: MANAGED-02 User and machine scope; INSTALL-03 Update preferences; SYSTEM-01 Launch at login; HELP-01 First run and guidance; WINDOW-05 Routing on relaunch and external open

### S46 · Revoke a share; look from the other side

Prepare two test accounts. For one document, invite the other account directly, create an "anyone with the link" link, and publish it to the web; cancel only the web publishing first, then check the link from a private browser window and the direct invitation from the invited account; give the link an expiration date and let it expire. Move the document into a folder shared with other people. In a product that shows messages from other people, turn off read receipts, typing indicators, and view history one at a time and observe from the other account; rename one account's display name to another participant's name and send a message; put a login form styled like the application's own into a message or note.

Checkpoints: The sharing UI lists every access path, and after one is cancelled the others are shown accurately; the link stops working after it expires; stopping a share states that downloaded copies are not affected; the people who would gain or lose access were stated before the move; turned-off status no longer appears on the other side, and exceptions are stated in settings; notifications and conversation titles show the account identity; the imitation form stays inside the content area and cannot be submitted from within the application.

Related items: PRIVACY-14 Sharing scope and revocation; PRIVACY-15 Activity status shown to others; TRUST-08 Application UI is distinguishable from external content; PRIVACY-11 Hidden information in exports and shares

### S47 · View the application's files in the file manager and system search; turn off integrations, then uninstall

Install the final release package. In the file manager, browse a sample folder in small icon, large icon, and details views, in both light and dark themes. The folder holds a file in each of the product's own formats, a damaged file, and an online-only cloud file. Open the preview pane or Quick Look. Use system search to look for a word from the sample content. Share a passage of text or a file to the application. If the product can print, print a document with numbered pages to PDF with only pages 2 to 3 selected, and open the result. If it can print directly, send the same page range to a virtual printer. Turn off one context menu entry in the application's settings, then update once. Finally, uninstall from the system's list of installed apps.

Checkpoints: Each type has a recognizable document icon and type name; thumbnails and previews reflect the content, the damaged file falls back to the document icon, the file manager stays responsive, and the online-only file is not downloaded; system search finds the sample; after sharing, the new object is shown; the output of each printing method contains only pages 2 and 3; the context menu entry that was turned off is still off after the update; after uninstalling, the document icons, thumbnails, context menu entries, and the list entry are gone, and the sample files themselves remain.

Related items: SYSTEM-05 File associations and Open With; SYSTEM-18 Own file formats are recognizable in the file manager and system search; SYSTEM-19 Context menu and New menu entries in the file manager; SYSTEM-09 Sharing, printing, and system services; INSTALL-06 Uninstallation scope; FAIR-02 Installation and updates respect prior choices

### S48 · First run: skipping, interruption, launching with a target, tips, and help

Start with a fresh user configuration, skip the guidance, then reopen it from help or settings. Change a few choices in the guidance, go back a step and forward again, close the window partway, and restart; after finishing the guidance, upgrade once. Separately, with a fresh configuration, cold-start by double-clicking a file. Turn off "Show welcome page on startup" and restart. Trigger a feature tip in a small window at 200% scaling, dismiss it, restart, and return to the same page. In a dialog, press F1 or click the help button; open help while offline; switch the interface to a language without a help translation and open help again.

Checkpoints: Choices made in the guidance can be found and changed in settings; choices remain after going back, the guidance can be resumed after restarting, and cancelling stated which settings had taken effect; the guidance did not reappear after the upgrade; the double-clicked file opened after any required first-run setup and was not replaced by the welcome page; the welcome page no longer appears automatically and remains available manually; the feature tip did not cover controls and did not return after being dismissed; help opened at the relevant topic and the original dialog stayed open; help worked offline or stated that it needs a connection; help stated which language it used instead.

Related items: HELP-01 First run and guidance; WINDOW-05 Routing on relaunch and external open; HELP-04 Help and documentation; SETTINGS-01 Discoverable, task-oriented, usable defaults

### S49 · Using text fields and windows the way another platform's users do

With the final release package, work on the platform the team does not use day to day. Right-click in an input field, a search field, and the editing area. On macOS, press ⌃A, ⌃E, and ⌃K, type the abbreviation of a system text replacement, press and hold a letter key and pick a character from the accent menu, and, with a keystroke-monitoring tool that uses an event tap running, type into a password field and then into an ordinary field. On Linux, select some text, middle-click to paste it into another application, then turn off middle-click paste on the desktop and try again. For windows, on Windows press Alt + Space and right-click the taskbar thumbnail; on macOS set title bar double-click to minimize and double-click the title bar; on Linux start the application in a GNOME Wayland session. While the application is in the background, click its icon again, then click one of its notifications. On Windows, tap an input field by touch. Set the system's cursor blink to off. Turn on the system screen magnifier, set to follow the text cursor, and extend a selection with Shift and the arrow keys.

Checkpoints: The context menu has the standard editing items and spelling suggestions, plus Look Up and Services on macOS; system text key bindings and text replacement work; pressing and holding a letter key showed the accent menu, and the chosen character was inserted at the insertion point; the monitoring tool recorded nothing typed into the password field and recorded the ordinary field again; middle-click pasted the text just selected without replacing the clipboard, and did nothing once turned off; the system window menu appeared and its commands worked; double-clicking the title bar minimized the window; under Wayland the window can be moved, resized, and closed; the window came to the front, or the taskbar or Dock signalled it; the touch keyboard appeared and the input position stayed visible; the text cursor stopped blinking; the magnifier followed the moving end of the selection.

Related items: INPUT-25 Text areas follow platform text conventions; INPUT-26 Keyboard layouts and character input; INPUT-19 Assisted authentication; INPUT-12 Touchpad, touchscreen, pen, and extra mouse buttons; WINDOW-02 Window state and system window management; WINDOW-08 No focus stealing; A11Y-07 Respecting reduced motion

### S50 · Widgets, system search, and system actions: main window closed, signed out, uninstalled

With a test account, add two widgets or system controls and find one of the application's objects in system search. Quit the main application normally, go offline, wait past the data's validity period, and run an action from a widget. Switch between light, dark, and the system's tinted display. Type a query in system search without choosing a result, then choose one. Go back online and, while signed in, invoke an action that requires sign-in through a system action. Turn on the app lock, look at the widgets, and unlock. On a laptop that unlocks with biometrics, connect an external display, close the lid, then lock and unlock the application again. Sign out and invoke the same system action. Wait for one background reindex and search again. Finally, uninstall with the final release package.

Checkpoints: The widget shows when its data was updated or that it has not been updated, and does not present old values as current; the offline action showed a failure and returned to the true state; content is legible in every display mode; typing a query alone did not open a window or change the view, and choosing a result opened that object; while signed in, the system action completed and its result was visible where it was invoked; with the app lock on, widgets did not show protected content; with the sensor unavailable, the password unlocked the application, and settings still showed the chosen unlock method and why it was unavailable; while signed out, the system action was unavailable or stated why; after signing out, the previous account's content did not appear in widgets or search results and did not return after reindexing; after uninstalling, the widget, control, and system action entry points were gone.

Related items: SYSTEM-21 Widget and system control content and state; APPEARANCE-01 Themes and runtime switching; AUTOMATE-01 Composable entry points for repetitive tasks; AUTOMATE-02 Precisely addressable objects and actions; AUTOMATE-03 Determinable input, output, and completion; AUTOMATE-04 Delegation that can be enabled, stopped, and reviewed; PRIVACY-05 Signing out and switching accounts or workspaces; PRIVACY-13 Scope of app lock protection; INSTALL-06 Uninstallation scope

### S51 · Deny and revoke permissions; make the keychain unavailable; check where credentials, clipboard content, and telemetry go

Deny a system permission on first use and keep using the other features. Revoke a granted permission in system settings, return to the application and use the corresponding feature, then grant it again. On a system that supports partial grants, grant access to only one folder, then have a feature that reads files by path, such as scanning, indexing, or backup, process files inside and outside it, without using an open dialog or drag and drop. Lock the system keychain, or delete the application's entries from it, then launch the application. Enter a connection address that contains a password in the application and use it once, then check the UI, the copied address, logs, diagnostic packages, and recent files. In products that read the clipboard continuously, copy a password from a password manager, then deny automatic clipboard access in the system (where supported) and paste ordinary text. Turn off telemetry, and in products that work mainly locally, also turn off the master switch for network access. Then use the application for ten minutes while recording the connections it makes.

Checkpoints: After a denial, the other features work, and the permission request explained its purpose; after a revocation, the application shows a notice and a way to grant the permission again, and once it is granted again the feature works without a restart, or the application says that the platform requires one; with a partial grant, the interface shows the granted scope, files inside the folder are processed normally, and files outside it are reported as not permitted; when the keychain is unavailable, the application offers to use the credentials for this session only or to sign in again, and does not write them to an ordinary configuration file; the UI, the copied address, logs, diagnostic packages, and recent files contain no password; the password copied from the password manager does not appear in clipboard history; with automatic access denied, monitoring is shown as off and pasting still works; with the switches off, no telemetry or undisclosed connections are made.

Related items: PRIVACY-01 Task-based permission requests; PRIVACY-02 Permission status and revocation; PRIVACY-03 Credential storage; PRIVACY-04 Transparent, optional telemetry; PRIVACY-10 When and why the clipboard and keystrokes are read

### S52 · Failed and interrupted data migration

Upgrade once with a copy of data that makes the migration fail. Also upgrade directly across several versions from a supported older version, and terminate the process during migration and launch again.

Checkpoints: A failed migration leaves the data as it was before the upgrade; the multi-version upgrade completes the migration or guides the user through an intermediate version; after an interrupted migration, the next launch completes it or returns to the pre-upgrade state.

Related items: DATA-10 Protection for bulk deletion and migration

### S53 · Several days of continuous use: resources and responsiveness after repeated actions

Start the application from the final release package and use it normally for at least three days. During that time, open and close windows, tabs, documents, and previews dozens of times each, take dozens of screenshots, exports, or captures, and always keep one unsaved edit and one unsent input. In products that reclaim resources automatically, also keep a call, recording, or transfer running at the time resources are reclaimed. At the start, every day, and at the end, return to a similar set of open content and record uptime, committed private memory, working set, handles, graphics objects, and threads, recording each helper process separately (the Details page of Windows Task Manager can show the "Commit size", "GDI objects", "User objects", and "Handles" columns, Activity Monitor serves the same purpose on macOS, and on macOS and Linux the number of open file descriptors is recorded as well). Finally, use the application's own usage view, if there is one, to find the part using the most resources, and stop or reload it.

Checkpoints: With a similar set of content open, none of the counts keeps growing from day to day; on the third day the application can still open new windows, run tasks, and save, input does not lag in common operations, and responsiveness is close to the first day; usage shown in the application matches the system tool's records, with shared-process figures labeled as totals or estimates; after one part is stopped or reloaded, the other parts and unsaved content are unaffected; when the application unloads views or restarts itself to reclaim resources (if it does), unsaved edits and input are kept and activities in progress are not interrupted.

Related items: TASK-18 Resources do not accumulate over long runs and repeated use; TASK-07 Interaction responsiveness; TASK-13 Resource control during work; TASK-14 Keeping work through subsystem failures and resource exhaustion

### S54 · Data grown tenfold: startup, search, and history retention

Prepare two data samples: one of normal size, and one with roughly ten times the history, items, and attached data (annotations, tags, attachments). With each, cold-start the application, open recent content, search, scroll continuously through long lists, and save. Separate one-time costs, such as first indexing or upgrade migration, from costs incurred every time. For products with automatically accumulated history, mark one item in the sample as pinned or kept, then lower the history limit. In a long list or conversation, drag to select from beginning to end, copy, and compare the pasted text with the original.

Checkpoints: With the larger sample, recent content can still be opened first without waiting for the full history to load; input does not lag during search and scrolling, and saving does not block the interface; one-time preparation shows progress or an explanation; history is kept according to the stated count or period, and the pinned or kept item remains after the limit is lowered; the pasted text is complete, or the scope of the copy was stated.

Related items: DATA-12 Handling growth in data size; DATA-19 Deletion and overwrite safeguards for automatic and bulk changes; TASK-01 Cold start feedback; TASK-07 Interaction responsiveness; TYPO-06 Selectable and copyable text
