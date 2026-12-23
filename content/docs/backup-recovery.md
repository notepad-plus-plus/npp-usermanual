---
title: Backup & Recovery
linktitle: backup-recovery
weight: 20
---

# Backup & Recovery

Notepad++ has two main features for backing up the files being actively edited.  There is the "Session Snapshot and Periodic Backup", which is how it helps protect against losing changes that you haven't saved to disk; and there is the "Backup on Save" feature, which allows you to save older copies of the file, so that you don't lose a previous good copy of the file.

The Notepad++ Community Forum also has a ["backup" FAQ](https://community.notepad-plus-plus.org/topic/21782/faq-periodic-backup-vs-autosave-plugin), which provides more information.

## Session Snapshot and Periodic Backup

Notepad++ can auto-save your changed file once every `N` seconds to the listed directory (defaults to `%AppData%\Notepad++\backup\` for a normal installation; see [Config Files Location](../config-files/#configuration-files-location) for more): auto-saving will not happen for a given file if that file has not been changed during that interval.  This feature is controlled by the [**Settings > Preferences > Backup > Session Snapshot and Periodic Backup](../preferences/#backup) section of settings.

When you exit Notepad++ with unsaved changes, Notepad++ will _not_ ask you to save changes.  It will just keep the periodic backup file, and reload from there rather than from the normal disk location for the file.  If you want Notepad++ to ask you to save edited files every time you close the file or exit Notepad++, do not enable this option.

**WARNING**: The Notepad++ periodic backup feature in multi-instance setups will work only for the first Notepad++ instance; there will be no periodic backup for subsequent instances.

**WARNING**: This is _not_ a long-term backup option.  Every time you do a manual save, or every time you close the file's tab while leaving Notepad++ open, this periodic backup of the file will be deleted.  If there is a Notepad++ crash or Windows crash, it is possible for you to lose data (see [Data Recovery](#data-recovery), below).  Leaving unnamed files open for long periods of time without saving them to a known location on disk increases the likelihood that you will unexpectedly lose track of your data; if you care about the data in a file, saving it to a known named location on disk is safer rather than relying on Notepad++ to keep temporary copies of all your `new #` tabs for you.

### Periodic Backup file naming

For _named_ files (existing or saved files that have recent edits) the name of the backup file (in the listed directory) is `filename.ext@yyyy-mm-dd_hhmmss`, where `filename.ext` is from the main file.  As soon as you manually save the file (so it’s written to disk in the real location), the backup goes away, because the purpose of the periodic backup is to save a copy of a file that you’ve edited but not saved. The timestamp part of the periodic-backup-name is based on the first automatic save after the last manual save. Example: if you saved a file at 8:10:00am, the backup would go away; then, at 8:12:30am, you type something but don’t save, so sometime within N seconds of that (8:12:30+N) it will periodic-backup-save and make a file with a timestamp about then – something like `filename.ext@2021-06-23_081234`. If you left for a while (or exited Notepad++ and reloaded) and came back at 12:34:56pm and typed another character, it would do it’s periodic-backup-save on that file again so the last-modified time of the backup would be updated), but the name of the periodic-backup file will remain the same.

For _unnamed_ files (new files that haven't been saved) the name of the backup file (in the listed directory) is `new NNN@yyyy-mm-dd_hhmmss`, where `new NNN` matches the name listed in the tab title. Since `new NNN` files are by definition not manually saved, the timestamp in the periodic-backup filename is based on when it did the first periodic-backup-save for that unnamed file.

## Backup on Save

Notepad++ can auto-save your original file to a backup location whenever you save the main file. This feature is controlled by the [**Settings > Preferences > Backup > Backup on Save](../preferences/#backup) section of settings.  This feature is set to `None` to have no backup on save, by default.

There are two types, "simple" and "verbose" backup.

Simple backup will save a copy of the existing file, in the appropriate location, with `.bak` appended to the filename.  It can have all backups, no matter where the source is, go into a defined Custom Backup Directory; or it can save the `.bak` file in the same directory as the original.

Verbose backup will save a copy of the existing file, with a date-and-timestamp added to the filename (in the format `yyyy-mm-dd_hhmmss`) as well as the `.bak` extension.

With either Simple or Verbose backup, if you are using a Custom Backup Directory, then if you edit two files from different directories with the same filename (like `C:\path\a.txt` and `C:\other\a.txt`), both will try to backup to the same custom directory as `a.txt.bak` (for simple) or `a.txt.yyyy-mm-dd_hhmmss.bak` (for verbose).  For Simple backup, so that backup file will contain the previous version of the file that was most-recently saved (overwriting the backup of the other); for Verbose backup, they will be in separate files, because of the unique timestamps, but you will not be able to tell from the name which directory a given verbose backup refers to.  If you frequently edit files with the same name in different paths/directories, using Custom Backup Directory may not be the right choice for you.

**WARNING**: using version control software, or at least having an external backup system (or cloud data storage) that can track more than one previous "version" of a file will always be more complete than relying on `.bak` files generated by Notepad++. If you care about being able to revert to a previous version of your files, make sure you understand all the settings, and evaluate how much external control you want compared to what features Notepad++ provides.  Notepad++ does not claim to be a version control system, but does provide these options for Backup on Save as a way to not completely lose the old copy of your files when you save changes, but cannot and will not replace a true version control solution.

## Important Backup Information

This bears repeating: with `☐ Enable session snapshot and periodic backup` on, Notepad++ will allow you to exit with unsaved changes without asking you to save, and unless an error occurs, the next time you run Notepad++, your unsaved changes will still be there.  Notepad++ has been coded in such a way as to make this periodic backup as reliable as possible.  However, there are crashes and errors possible outside of Notepad++'s control, and there is no guarantee or warranty that your unsaved data will remain after a crash or other major system error.  Once you manually save, the periodic backup is deleted.  The builtin periodic backup should not be considered a long-term backup option, and unsaved changes in files should always be considered as volatile and unsaved.

Backup on save is the long-term backup solution built into Notepad++: Simple backup will just keep one copy that matches the most recent save of the file; verbose backup keeps multiple copies with date stamps.  The location of backup-on-save backup files is described above.

If you are editing mission-critical files: Your data is your responsibility.  It is recommended to always use dedicated backup software in addition to any periodic-backup or backup-on-save features you have enabled.  You may want to look into the AutoSave plugin (available through **Plugins > Plugins Admin**) for better control of automated-saving while changes are being made -- though if you install that plugin, understand that you have to configure it before it will automatically save your file(s) for you; the Community Forum's ["backup" FAQ](https://community.notepad-plus-plus.org/topic/21782/faq-periodic-backup-vs-autosave-plugin) explains how to configure and use that plugin.  Using cloud-based folders may provide backup and/or revision history.  A dedicated revision control system, such as Git or Subversion, will provide control over your version history.

## Data Recovery

In general, the sections above, combined with the [Config files location](../config-files/#configuration-files-location), will help you know where to look for your data, when you need to recover missing data.  Below are a few common scenarios for data loss, if the backup settings descriptions and config file location information doesn't help you find it.

### Corrupted Session

Sometimes, the loss of your unsaved data is as simple as your session file being corrupted.

If you ever find that you open Notepad++ (especially after an update or a system crash) and find that the files opened weren't in the same state as when you left them: Notepad++ stores `session.xml.inCaseOfCorruption.bak` next to `session.xml`, and will automatically use that if `session.xml` is corrupted. You can _try_ this procedure to recover that list of files, which may be all you need to do:

- Exit Notepad++
- Windows Explorer, go to `%AppData%\Notepad++` (or in your appropriate config-file location if you aren't using AppData for config)
- Rename `session.xml` to `session.xml--keep`
- Copy `session.xml.inCaseOfCorruption.bak` to `session.xml`
- Run Notepad++

If it's now showing the right copy of your files, great! If not, exit Notepad++, delete `session.xml`, and rename `session.xml--keep` back to `session.xml`, so at least you won't lose things that have happened while you were experimenting on your own before checking this section in the manual.

### Recovery after Crash

![](../images/bak-exception.png)

Unfortunately, app crashes happen. It is not necessarily an error within the Notepad++ app itself - there could also be
loaded plugins, other running software, or some unique, unforeseen situation or setting that might cause such a crash.
In such a case, the main priority is to prevent any loss of unsaved data – so Notepad++ will attempt an emergency dump
of this data to files.

![](../images/bak-recovery.png)

The possible emergency dump creates a unique (crash-time based) sub-folder in the Windows `%LocalAppData%`,
e.g. look for a new folder like:

```
"C:\Users\[LoginName]\AppData\Local\Temp\Notepad++_RECOVERY_yyyymmdd_hhmmss\"
```

where you should then find all the Notepad++ "dirty" doc/tab buffers ("dirty" documents or tabs are buffers that had unsaved changes) stored into files like:

`File0001_utf8.dump`, `File0002_utf8.dump`, etc.

Any files that Notepad++ creates the `.dump` file for will be not be in the active session the next time Notepad++ opens, so you will have to navigate to the RECOVERY folder and open the `.dump` files in order to access the contents.

#### Crash Dump: To Help Debug

![](../images/bak-crashanalysis.png)

For WIN32 unhandled exceptions, Notepad++ offers to create an optional minidump of the crash in the %LocalAppData%,
for a possible analysis by the Notepad++ devs later. If so, look for a file like:

```
"C:\Users\[LoginName]\AppData\Local\Temp\NppDump_yyyymmdd_hhmmss.dmp"
```

This dump file from the crash may allow a Notepad++ developer or volunteer contributor to diagnose the problem that led to the crash, thus finding a way to prevent it in the future.  Thus, it can be useful if you reply YES to that, and then provide that file if you are asked to share the "minidump" or "dump file".
