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

## Make a separate backup

1. Unlock the vault. In the main gallery, open the backup icon near **Add**. Depending on your version, it looks like a cloud or a shield. Newer versions also offer **Protection and backup** in the sliders menu.
2. Select **Save backup**. Choose a **new file** in a folder you control, for example a dedicated folder in Documents or on an external drive. If you see **Choose a backup folder**, select a dedicated folder and then use the save button. Choosing the folder alone does not save anything.
3. If Android asks you to sign in again after choosing the destination, unlock the vault and wait for the result. An empty or partial file can appear before the operation finishes.
4. Copy the encrypted `.vb1` file to another device or drive. Keep the password separately. A file in Documents on the same phone can survive app removal but cannot protect you against losing the phone or a factory reset.
5. Where available, use **Check a backup file** on the copy, with its original password. **Check vault** only tests the local vault. A past verification cannot confirm a file is still available today. If possible, restore on a second device and open a few photos, videos and notes before giving up the old phone.

Backups are snapshots. Save a new one after changes. There is no automatic RingPapers cloud copy. A provider you choose may sync files under its own terms. An individual **Export a copy** creates an unencrypted file. Do not confuse it with an encrypted vault backup.

## Restore a backup

Find the file in the Android file manager. Search for `.vb1` or `Vault-` in Documents, Downloads, removable drives and the cloud storage you used. If possible, work from a copy. Do not rename an unrelated file to `.vb1`.

- **New phone with a Restore backup button at startup** — choose the backup, enter the password used to create it, then set and confirm a password for the new vault. The original backup still needs its old password.
- **New phone with only Create vault (including version 1.1)** — create a vault on the new phone, then follow the next step. Do not reset the existing vault on the old phone.
- **An existing vault** — unlock it, open the backup screen and choose **Restore backup**. Select the file, unlock the current vault again if prompted, then enter the password of the backup. Existing entries are retained. For backups with albums, use version 1.1 or later.

Compare item counts, open a few items and check the local vault. A count of zero can mean that matching items were skipped. It does not prove that the local files are readable. The device PIN, pattern or fingerprint cannot open the backup on another device.

### What do the four numbers mean?

If your version shows four counts after a restore, use them to check what happened.

| Result | Meaning |
| --- | --- |
| Added | The app imported entries from the backup into this vault. |
| Already intact | A matching local copy passed verification. The app kept it. |
| Repaired | A local copy was missing or damaged. The app recovered it from the backup. |
| Still unreadable | The backup had no usable match for these local entries. Keep all copies and try another backup. |

The last count refers to the local vault. Do not add it to the number of items in the archive. Even if every item is readable, a photo added **after** the backup was made may still be missing.

### What happens if I change the backup folder?

**Forget folder and keep files** releases the app’s access to the folder. Earlier backups stay there until you or the storage provider delete them. You can select them again with the Android file picker. The encrypted vault in private app storage is separate from these files. Only a previously saved backup can be opened as a `.vb1` archive.

## Find missing photos

- Clear the search, select **All** and **All albums**. If available, tap **Show all items**. An empty filtered view can hide existing items.
- If your app offers **Trash**, open it in **Protection and backup**. Restore items promptly. Items moved there are excluded from new backups. The app removes expired entries when the vault opens after 30 days. Permanent deletion skips the trash. Earlier backups may still contain the item.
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
