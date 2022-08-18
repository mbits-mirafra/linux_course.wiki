# Symbolic Links

**Link**

 The connection between the file and the actual data on the disk .

A symlink is a symbolic Linux/ UNIX link that points to another file or folder on your computer, or a connected file system. This is similar to a Windows shortcut.

There are two types of symbolic link forms :

## Soft link
Soft links are similar to shortcuts, and can point to another file or directory in any file system.

Soft link will be removed if original file removed or delete.
**Syntax**: ln -s /<path to file/folder to be linked> <path of the link to be created>



***


## Hard link
Hard links are also shortcuts for files and folders, but a hard link cannot be created for a folder or file in a different file system. These can be created in the following way on Linux and Mac operating systems.

Deleting , renaming or removing file will not effect the hard link .

Hard links are useful  as a kind of backup for files.

**Syntax**: ln /<path to file/folder to be linked> <path of the link to be created>

To check it write command "ls -ltr".


***



