File-monitor is a file change monitor framework that receive notifications when the contents or attributions of specified files or directory changes.Now, File-monitor implements two kinds of monitors:
* A monitor based on inotify, a Linux kernel subsystem that reports file system changes to applications.
* A monitor which periodically stats the file system, saves file modification times in memory and manually calculates file system changes, which can work on any operating system where stat can be used.

You can add other monitor mechanism on other OS platform.