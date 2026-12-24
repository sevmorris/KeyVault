# Changelog

All notable changes to KeyVault are documented here. Every released version has a matching `v*` git tag. The entries start at 1.9.0, the first version with curated release notes; for anything older, read the commits between its tags.

Write a version's entry before releasing it, and put the same prose in `release-notes/v<version>.md`: `release.sh` publishes that file as the release's notes, and stops when it is missing.

## [Unreleased]

**Developer**
- `release.sh` no longer waits for CI. It stops only when the commit's CI run has failed, or a job in an unfinished run has, and warns when CI has no result yet. It still runs the test suite itself before it builds.
- CI's Mac tests run only when they are started by hand, with `gh workflow run ci.yml`. `release.sh` still runs the full suite before it builds.
- `build.sh` always refuses to replace a signed release build without `--force`. A race between `codesign` and `grep` could skip that check.
- The shell scripts are checked on every push and pull request.
- The shared-files check compares against Downlord too, the tenth app that carries them.

## [1.13.4] — 2026-12-24

KeyVault can update itself when it is kept on another drive. This takes effect from the update after this one, because the version you have now installs this one.

**Fixed**
- **KeyVault can update itself when it is kept on another drive.** macOS can report 0 free space there however much is free, and the updater then said there wasn't enough disk space to install the new version. It now goes by the plain free-space figure when that happens.

**Developer**
- `SelfUpdater.swift`, shared verbatim with the sibling apps, falls back to `volumeAvailableCapacity` when `volumeAvailableCapacityForImportantUsage` is 0. All ten copies changed together.
- CI tests with Xcode 27.3, the version releases are built with, in place of 27.0.
- `release.sh` refuses to release a commit unless GitHub's CI run for it finished green; `--allow-red-ci` overrides it.
- `release.sh` re-checks that nothing else has moved the clone's `HEAD` before each commit and the push, and commits only the release's own files.
- The self-updater's disk image tests skip when hdiutil cannot mount the image, as they already did when it could not build one.

## [1.13.3] — 2026-11-23

Updating works while a prompt is open. This takes effect from the update after this one, because the version you have now installs this one.

**Fixed**
- **An update finishes even with a prompt open.** If the passphrase prompt, an editor or a save panel was open when an update was ready to restart KeyVault, macOS refused to quit the old copy. The new version was already in place, but the old one kept running and never restarted. The update now quits and restarts KeyVault whatever is open. Until you are on this version, unlock or cancel the passphrase prompt before you click **Update**.

**Developer**
- `SelfUpdater.swift`, shared verbatim with the sibling apps, asks AppKit to quit for the relaunch and, when an open sheet is what refused, finishes the quit itself. A refusal from an app's own delegate still stands. All ten copies changed together.
- The tests' scratch defaults suite starts empty on every run. On macOS 27.2 a suite named by a path keeps reading what its file held when it loaded, so a test run stopped part-way left settings behind that failed four of the five `AppSettingsTests` on every later run.

## [1.13.2] — 2026-11-23

Quit works again while a prompt is open.

**Fixed**
- **⌘Q quits at launch.** KeyVault opens with the passphrase prompt, and while it, or any other sheet, alert or file picker, was open, macOS refused to quit the app with no sign of it. Closing the window then left KeyVault in the Dock, "Running in Background". The Dock's Quit, logging out and restarting were refused the same way. Quitting now always works, and anything left unsaved in an open sheet is discarded.

**Developer**
- Quit is a command of KeyVault's own, and the quit Apple Event has a handler of its own (`AppQuit.swift`). Each asks AppKit to terminate as usual and, when AppKit refuses because a sheet is open, finishes the quit itself.

## [1.13.1] — 2026-11-13

Updating is sturdier. Most of this takes effect from the update after this one, because the version you have now installs this one.

**Changed**
- **Cancel stops an update at once.** While KeyVault was checking a download, Cancel waited for the check to finish.
- **A download that stalls is given up.** An update stops waiting when the download makes no progress for 30 seconds, or runs past 15 minutes, and offers the download instead. A slow connection could leave it waiting indefinitely.
- **An update stops early when the disk can't hold it.** It checks the free space as the download starts and again before the new version is unpacked, rather than failing partway.
- **A copy that can't update itself where it is says so up front.** On a drive that can't swap an app in one step, such as an exFAT or network drive, the prompt explains and offers **Download**. It used to download everything first and then fail.

**Developer**
- `SelfUpdater.swift`, shared verbatim with the sibling apps, runs hdiutil and ditto with a deadline and real cancellation, and limits downloads by stall time, size and free space. All ten copies changed together.
- `release.sh` prunes no release pages unless the list of releases it must keep proves itself, and the shared-files check compares against Transcoder, the newest sibling app.

## [1.13.0] — 2026-11-01

**Added**
- **KeyVault updates itself.** The update prompt now offers **Update and Relaunch**. KeyVault downloads the new version, checks that it's a signed release, replaces itself and reopens, with no disk image to open or app to drag. This starts with the update after this one: to get this version, download it as usual.

**Changed**
- **If KeyVault can't update itself, it says why.** A copy running from the disk image, or one you don't have permission to change, still offers **Download**, with the reason. So does any update that fails, and the installed app is left as it was.
- **Relaunching locks the vault**, as quitting does. Your Keychain access carries over to the new version.

**Developer**
- `SelfUpdater.swift` is shared verbatim with the sibling apps and needs no update feed or new key: it relies on the Developer ID signature that release DMGs and apps already carry.

## [1.12.0] — 2026-10-16

**Before you update**
- **No downgrading.** Older builds can't read secrets once they're re-saved in the new encryption format. Each secret is now bound to its own Keychain item, so ciphertext copied from one item onto another no longer opens there. Export a backup before updating.

**Added**
- **Change Passphrase.** Settings ▸ Change Passphrase… re-encrypts every note, API key and file under a new master passphrase. If it is interrupted, the next launch finishes it or rolls it back.
- **Locking on sleep, screen lock and user switch.** The vault now locks at once in each case, whatever the idle setting. On a Mac without Touch ID, the idle lock also forgets the key, the way Lock Vault Now does, because nothing could use a kept key to reopen the vault.
- **Search, with ⌘F.** A search field in the toolbar filters the list by name, service, category and notes. Secrets are never searched.
- **Backup shows when this Mac last exported**, in orange once that was more than 30 days ago.

**Changed**
- **Backup passphrases now need at least 12 characters.** Restore still accepts whatever passphrase an older archive was made with.
- **Notes and files appear before the key lists finish loading.** A gpg or ssh-keygen that hangs is stopped after a time limit, so "Loading keys…" can no longer stay up forever.
- **Backup says up front when GnuPG isn't installed**, and now also finds the gpg that GPG Suite installs.

**Fixed**
- **A login keychain KeyVault can't read no longer looks like a vault with no passphrase.** Before, KeyVault then listed every stored file as unreadable, offered to set up a new master passphrase, which would have made every secret and file unreadable, and could save new notes unencrypted. Now it says the keychain can't be read and offers to try again once it is unlocked.
- **Secrets stored without a master passphrase keep the Keychain's permission prompt.** Every save used to open the item to any app on the Mac, so until a passphrase was set, any app could read notes and API keys without asking. Notes saved by earlier versions stay readable that way until they are encrypted under a master passphrase.
- **SSH key passphrases no longer appear in the process list.** ssh-keygen now gets the passphrase through a helper instead of on its command line, and if a key still comes out unprotected, it is deleted rather than kept.
- **Cancel in Settings discards your changes.** Before, edits took effect as you made them, and Cancel only skipped saving them to disk.
- **Smaller fixes.**
  - A wrong archive passphrase is recognised even when gpg is translated.
  - Locking clears a secret you had just copied, if it is still on the clipboard.
  - A colon in a GPG name now shows as a colon.
  - A passphrase with accented characters opens the vault however it was typed.

## [1.11.1] — 2026-09-23

**Fixed**
- **The vault key can no longer be read while another thread replaces it.** The session and suspended keys were plain statics, touched from several threads at once: a passphrase derived on a detached task, an export reading the key on its own actor, and the main thread locking, suspending and resuming. A lock or an idle suspend landing during an export, or Touch ID racing a passphrase unlock, could read the key as another thread released it — rare, and a crash when it happened. Both keys now sit behind one lock, held for the read or the swap and never across a derivation or an encryption, so a large file never holds up locking the vault.
- **A downloaded copy is properly notarized on its own.** Only the disk image carried the notarization ticket, so the app lost it the moment it was dragged to Applications, and Gatekeeper had to ask Apple instead — which needs a working network on first launch. The app now carries its own ticket. The image itself is also signed now; unsigned, it read as having no usable signature to Gatekeeper even with a valid ticket stapled to it.

**Changed**
- **The toolbar is three groups on macOS 26.** macOS 26 draws a run of buttons as a single capsule, so all eight read as one strip with nothing to say where adding a secret ends and backing up the vault begins. They are now grouped the way the sidebar is: the secrets KeyVault stores, the keys it indexes, and the vault as a whole. Earlier versions of macOS draw no capsule, and see the toolbar exactly as before. The order is unchanged.
- **The idle timer no longer insists on waking the Mac at its own moment.** It ticked every 15 seconds with no tolerance; it now allows a few seconds' slack, which a lock measured in minutes cannot tell from being on time.
- **Built in the Swift 6 language mode**, where data-race safety is a compile error rather than a hope — the race fixed above is the kind it refuses to build.

## [1.11.0] — 2026-09-18

**Added**
- **Control-click a note to file it.** The list's context menu has a Category submenu: every category in use, with the note's own checked, then None, and New Category… for a name that does not exist yet. It takes effect straight away. Organise Notes is still the way to file many notes at once.

**Changed**
- **Saving in Organise Notes no longer blanks the list while it reloads.** It now refreshes only the stored items it changed, instead of rescanning every SSH, GPG and Age key behind a spinner.

## [1.10.0] — 2026-09-18

**Added**
- **Categories can be renamed and removed.** Organise Notes (⇧⌘O) now lists every category under the notes, each with how many notes are filed under it. Its menu renames it on all of them at once — so a misspelling is fixed in one step, and renaming onto a name already in use merges the two — or removes it, leaving those notes uncategorised. As with everything else in Organise Notes, nothing is written until Save.

**Fixed**
- **A misspelt category no longer lingers in the pickers after every note has left it.** The pickers listed what was stored rather than what was in front of you, so a category stayed on offer until Save.
- **A note that fails to file is now reported.** Saving in Organise Notes reported a failure and then cleared the report while reloading the list, so the sheet closed as if everything had worked and that note quietly kept its old category.

## [1.9.2] — 2026-09-18

**Fixed**
- **Selecting a stored file, or a key with long details, no longer pushes the window's contents up and out of it.** The rows describing the selection were held at the height they would need in a window almost no width wide, where every value wraps a character to a line. A file's name, kind, size, date and notes, or an SSH key's fingerprint and path, could then ask for more height than the screen had. They now take their full height whenever there is room, and give way when there is not.
- **SSH keys and API keys have their icons back.** Both named SF Symbols that do not exist, so their rows had drawn no icon since the first release.

## [1.9.1] — 2026-09-18

**Fixed**
- **A first file added before a master passphrase was set is no longer lost.** Add File offered to set the passphrase by closing itself, and the file you had chosen or dropped went with it: the passphrase got set, and the file was never stored. The sheet now asks for the passphrase first, and once it is set carries straight on to the file, still chosen.

**Changed**
- **Secrets are shown as plain text in an ordinary box.** The phosphor screen is gone — the glow, the scanlines, the blinking cursor, and the Secret display setting that chose between green, amber and plain. Notes, API keys, stored files and public keys all read as ordinary text now.

## [1.9.0] — 2026-09-18

**Added**
- **Files: whole files, stored encrypted in the vault.** A password manager's CSV export, a service-account key, a recovery kit — anything up to 25 MB. Use Add File… (⌥⌘N), the toolbar or the + under the Files list, or drop a file on the list. Each file is encrypted with your master passphrase before it is written, and kept in KeyVault's own folder rather than the Keychain. Its name and notes are encrypted with it, so nothing about a stored file is readable without the passphrase — not even what it is called. Files can be stored only once a master passphrase is set.
- **The original can go to the Trash once the file is stored.** On by default, and done only after the stored copy has been read back. The Trash keeps it readable until the Trash is emptied.
- **Text files show on the screen, and every file leaves by Save a Copy.** The first 500 lines of a text file are shown the way a note is. Save a Copy writes the file back out, readable only by you. Nothing is opened in another app, since that would mean leaving a decrypted copy wherever that app kept it.
- **Files are in the encrypted backup.** Each one travels inside the archive, in base64 beside the name it had, and the archive's own instructions now say how to write one back out with `jq` and `base64` — no KeyVault needed. An older KeyVault restoring a new archive skips the files and says so.

**Fixed**
- **Restoring a backup no longer strips note categories, and backups now carry them.** Exports never recorded a note's category, and a restore rewrote every note it touched without one, so rehearsing the restore drill quietly un-filed your notes. Categories are now in the archive, and a restore keeps the category a note already has when the archive does not name one. Archives made with 1.8.1 or earlier contain no categories: restored onto a new Mac their notes come back uncategorised, and restored onto the Mac they came from they keep the categories they have.
