# Symbolic Links

**Link**

 The connection between the file and the actual data on the disk .

A symlink is a symbolic Linux/ UNIX link that points to another file or folder on your computer, or a connected file system. This is similar to a Windows shortcut.

There are two types of symbolic link forms :

## Softlink
Soft links are similar to shortcuts, and can point to another file or directory in any file system.

Soft link will be removed if original file removed or delete.  
  
**Syntax**: ln -s /<path to file/folder to be linked> <link_name>



***


## Hardlink
Hard links are also shortcuts for files and folders, but a hard link cannot be created for a folder or file in a different file system. These can be created in the following way on Linux and Mac operating systems.

Deleting , renaming or removing file will not effect the hard link .

Hard links are useful  as a kind of backup for files.

**Syntax**: ln /<path to file/folder to be linked> <link_name>

To check it write command "ls -ltr".


***
## Unlink 

We can also unlink the hardlink and softlink . This can be done by using the command "unlink" and is same for both softlink and hardlink .  

**Syntax** : unlink <link_name>
***
**To learn ps command**: https://github.com/muneeb-mbytes/linux_course/wiki/ps-command

