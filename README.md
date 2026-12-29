# Recover your photos and videos

**[Deutsch · Fotos und Videos wiederherstellen](DE.md)**

A recovery guide for [Private Photo & Video Vault by RingPapers](https://play.google.com/store/apps/details?id=com.alexoko.veilberry), Android package `com.alexoko.veilberry`. These instructions apply only to this app. Use the section that matches the controls you see. Newer controls may not be available in your installed version.

> **Keep the old phone and the original files.** Do not uninstall the app, clear its storage, reset the phone or overwrite an existing backup while you are trying to recover files. Keep the device charged. Never post passwords, photos, screenshots or backup files here.

## What do you still have?

| Situation | First step |
| --- | --- |
| The vault still opens | [Make a separate backup](#make-a-separate-backup) before changing anything. |
| You have a file ending in `.vb1` | [Restore a backup](#restore-a-backup). You need the password used when that backup was made. |
| The vault looks empty | [Check filters and storage](#find-missing-photos). |
| You forgot the password | [Keep any remaining access](#forgot-your-password). |
| A backup failed or a photo is unreadable | [Keep both copies](#if-restore-fails). |

## Restore a backup

You need your encrypted `.vb1` file and the password you used when you saved it. A device PIN, pattern or fingerprint alone cannot open the file.

**What do you see on your phone?**

- [Restore backup on the first screen](#new-phone)
- [Only Create vault on the first screen, as in version 1.1](#version-11)
- [An unlock screen or a vault that is already open](#existing-vault)

These screenshots show a sample vault. Tap any image to enlarge it. The dark app screens show version 1.2. The Android file picker may look different on your phone.

### New phone

<table>
<tr>
<td width="58%" valign="middle">
<strong>1. Start the restore</strong>
<p>On your <strong>new phone</strong>, tap <strong>Restore backup</strong> under the “Create vault” card.</p>
<p>Leave the app and photos on your old phone in place until you have checked everything.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/en/welcome.png"><img src="screenshots/en/welcome.png" width="310" alt="First screen with Restore backup below the Create vault card."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>2. Pick your backup file</strong>
<p>In the Android file picker, tap your <strong>.vb1 file</strong>. The example shows a backup in Downloads.</p>
<p>Search for <code>Vault-</code> or <code>.vb1</code>. Check Documents, external drives and any cloud folders you used. Work from a copy if possible. Renaming another file does not turn it into a backup.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/en/choose.png"><img src="screenshots/en/choose.png" width="310" alt="Android shows a sample file named Vault-2026-12-29.vb1 in Downloads."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>3. Fill in the three fields</strong>
<p><strong>Top</strong> — Enter the <strong>Backup password</strong> you used when you saved this file.</p>
<p><strong>Middle</strong> — Choose a <strong>New vault password</strong> with at least ten characters.</p>
<p><strong>Bottom</strong> — Repeat the new password, then tap <strong>Restore backup</strong>. The original backup still needs its original password.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/en/passwords.png"><img src="screenshots/en/passwords.png" width="310" alt="The fields for Backup password, New vault password and Repeat password, in that order."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>4. Check the files on the new phone</strong>
<p>This example shows <strong>14 items added</strong>. Your count may differ. Tap <strong>Back</strong>, compare the count with your old phone and open several photos, videos and notes.</p>
<p>Use <strong>Check vault</strong> to check local copies. Keep your old phone until you have found and opened your important files.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/en/result.png"><img src="screenshots/en/result.png" width="310" alt="Restore result with 14 items added and zero unreadable items."></a>
</td>
</tr>
</table>

### Version 1.1

<table>
<tr>
<td width="58%" valign="middle">
<strong>If you only see Create vault at first launch</strong>
<p>Create a vault <strong>on the new phone only</strong> and remember its new password. If you already have a vault on that phone, unlock it.</p>
<p>In the gallery, tap the <strong>cloud to the left of Add</strong>. On the Protection screen, tap <strong>Restore backup</strong> below Check vault.</p>
<p>Choose your <code>.vb1</code> file. Unlock your current vault first if prompted. In the Restore backup window, enter the <strong>original backup password</strong> in the field marked Password.</p>
<p>Open the photos afterwards. In this version the number of newly added copies does not tell you if earlier copies are readable.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/en/protection-1-1.png"><img src="screenshots/en/protection-1-1.png" width="195" alt="In version 1.1 the Protection screen lists Restore backup below Check vault."></a>
</td>
</tr>
</table>

### Existing vault

You can restore a backup into a vault you already use. Existing entries are kept. For backups with albums, use version 1.1 or later. These screenshots show version 1.2.

<table>
<tr>
<td width="58%" valign="middle">
<strong>1. Open Protection and backup</strong>
<p>Unlock the vault. In the gallery, tap the <strong>shield to the left of Add</strong>. You can also find Protection and backup in the sliders menu.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/en/toolbar.png"><img src="screenshots/en/toolbar.png" width="310" alt="The bottom bar of the gallery shows a shield just to the left of Add."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>2. Choose Restore backup</strong>
<p>Tap <strong>Restore backup</strong> and select your <code>.vb1</code> file as shown above. To check a file first without importing anything, tap “Check a backup file”.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/en/options.png"><img src="screenshots/en/options.png" width="310" alt="Save backup, Check a backup file and Restore backup in the backup menu."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>3. Unlock again if asked</strong>
<p>The app locks when it goes into the background. Unlock the <strong>current vault</strong> here. The app will continue the action you selected.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/en/unlock.png"><img src="screenshots/en/unlock.png" width="310" alt="The Unlock prompt for the current vault after choosing a file."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>4. Enter the backup password</strong>
<p>In the Restore backup window, enter the password you used when you saved the backup. It may be different from your current vault password.</p>
<p>Tap <strong>Restore backup</strong> and wait for the result.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/en/old-password.png"><img src="screenshots/en/old-password.png" width="310" alt="The Restore backup dialog asks for the backup password."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>5. Read the result</strong>
<p>In this example, <strong>0 added</strong> and <strong>14 already intact</strong> means all 14 files were already present and readable. The app skipped those copies.</p>
<p>If “Still unreadable” is above zero, keep all copies and try another backup.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/en/intact.png"><img src="screenshots/en/intact.png" width="310" alt="The result shows zero added and 14 already intact."></a>
</td>
</tr>
</table>

### What do the four numbers mean?

If your version shows four counts after a restore, use them to check what happened.

| Result | Meaning |
| --- | --- |
| Added | The app imported entries from the backup into this vault. |
| Already intact | A matching local copy passed verification. The app kept it. |
| Repaired | A local copy was missing or damaged. The app recovered it from the backup. |
| Still unreadable | The backup had no usable match for these local entries. Keep all copies and try another backup. |

The last count refers to the local vault. Do not add it to the number of items in the archive. Even if every item is readable, a photo added **after** the backup was made may still be missing.

## Make a separate backup

If you can still open the vault on your old phone, save a backup there before switching devices. Make a new backup after changes. There is no automatic RingPapers cloud copy.

<table>
<tr>
<td width="58%" valign="middle">
<strong>1. Save a new file</strong>
<p>In the gallery, tap the shield or cloud. Tap <strong>Save backup</strong>. Pick a new filename in a dedicated folder in Documents or on an external drive.</p>
<p>If you see “Choose a backup folder”, you can have the app remember a folder. You still need to start each backup yourself.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/en/backup.png"><img src="screenshots/en/backup.png" width="310" alt="Protection and backup with Save backup and options to check or restore a file."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>2. Wait for confirmation</strong>
<p>Unlock the vault again if prompted. In version 1.2 this message confirms the app read back the file it saved.</p>
<p>Copy the encrypted <code>.vb1</code> file to another device or drive. Keep the password separately.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/en/saved.png"><img src="screenshots/en/saved.png" width="310" alt="The app confirms the backup was saved and read back."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>3. Check your second copy</strong>
<p>Tap <strong>Check a backup file</strong>, select the second copy and enter its original password. In this example, all 14 entries could be read.</p>
<p>A past check cannot confirm the file is still available today. If possible, try restoring the copy on another device.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/en/verified.png"><img src="screenshots/en/verified.png" width="310" alt="The selected backup is readable and the app checked 14 items."></a>
</td>
</tr>
</table>

A file stored on the same phone can survive app removal but may be lost if the device goes missing or is reset. A provider you choose may sync files independently. **Export a copy** creates one unencrypted file. To back up the vault, use **Save backup**.

### What happens if I change the backup folder?

**Forget folder and keep files** releases the app’s access to the folder. Earlier backups stay there until you or the storage provider delete them. You can select them again with the Android file picker. The encrypted vault in private app storage is separate from these files. Only a previously saved backup can be opened as a `.vb1` archive.

## Find missing photos

<table>
<tr>
<td width="58%" valign="middle">
<strong>Clear the filters</strong>
<p>If a view looks empty, tap <strong>Show all items</strong>. If that button is missing, clear the search and select <strong>All</strong> and <strong>All albums</strong>.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/en/filter.png"><img src="screenshots/en/filter.png" width="310" alt="No matches in this view with the Show all items button."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>Restore from trash</strong>
<p>If available, open <strong>Protection and backup → Trash</strong>. Find the filename and tap <strong>Restore item</strong>.</p>
<p>After 30 days, the app removes expired items the next time you open the vault. Permanent deletion skips trash. New backups exclude trash. Earlier backups may still contain the photo.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/en/trash.png"><img src="screenshots/en/trash.png" width="310" alt="Restore item appears above Delete permanently below the filename and removal date."></a>
</td>
</tr>
</table>

- If you selected a calculator, a gallery or a screen light, find that icon in the app list. Tap the lock once for the gesture hint, then double-tap or hold it as configured and sign in. The opening gallery shows separate selections before sign-in. It does not show your private vault.
- Imports create encrypted copies. Check the original location, your phone gallery, its trash and any photo services you used. A gallery copy may still be visible outside the vault.

## Forgot your password?

If device unlock was enabled and still works, use it now. Export essential files to a private, trusted location and verify each one. The app does not encrypt these exports. Do not disable device unlock or change your screen lock while this is your only access. A backup made via device unlock still requires the vault password to restore.

RingPapers cannot reset the vault password, retrieve your files or supply a master key. If the vault and all backups are gone, only other copies can help. Reinstallation does not bring back app-private storage.

## If restore fails

Keep every backup and the existing vault. Check free space, the exact password, the provider connection and the file size. Download a complete local copy if the provider is offline. Try a different verified backup or a separate device. In version 1.1, a damaged local entry can cause an intact copy in the backup to be skipped. **Do not delete the damaged item to force a restore.** Use a separate device with a fresh vault if possible.

If a write or verification fails, keep the old backup. A new file may be incomplete. Choose a different location and save under a new name. After an interrupted import, check each item before doing anything to its original.

## Private support

Email [support@ringpapers.com](mailto:support@ringpapers.com) with the app version, Android version, the step that failed and the error text with private details removed. **Never send passwords, backup files, personal media or recovery credentials.** No recovery software or file uploads are provided here.

[Privacy](https://ringpapers.com/veilberry/policy.html) · [Terms](https://ringpapers.com/veilberry/terms.html)
