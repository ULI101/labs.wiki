# UNIX / LINUX FILE MANAGEMENT CONCEPTS
## Main Objectives of this Practice Tutorial
* Understand the purpose of directories and directory pathnames.
* Use common Unix / Linux commands to perform directory management tasks.
* Use Text Editors to create and modify text files
* Use Common Unix / Linux commands to manage and manipulate text files.

## Tutorial Reference Material
| Course Notes  | Linux Command/Shortcut Reference | YouTube Videos |
| ------------- | ------------- | ------------- |
| Slides: | Content Cell  | Content Cell  |
|   | Content Cell  | Content Cell  |

# KEY CONCEPTS
## Unix / Linux Directories
To better organize files (eg. text, images, documents, spreadsheets, programs) within your Matrix account, they should be stored in directories. To further organize many files, directories
may contain sub-directories.

![In Unix / Linux (as opposed to MS Windows), there are no drive letters (such as C:, or D:). All files and directories appear under a single ancestor directory called "the root directory".](https://raw.githubusercontent.com/ULI101/labs/main/images/Directory-structure-1.png)

The Unix/Linux file system is hierarchical, like other operating systems such as Windows, Mac OSX, etc. In Unix / Linux (as opposed to MS Windows), there are no drive letters (such as C:, or D:).
All files and directories appear under a single ancestor directory called the "root directory".

Learning how to issue Linux commands for navigating and manipulating directory and files within the the Linux filesystem are essential skills for Linux users and Linux system administrators (i.e. sysadmins).

In the Linux (Unix) OS, the "root directory" / is the starting directory, and other "child directories", "grandchild directories", etc. can be created as required. The hierarchical structure resembles an "upside-down tree". There is actually a command called tree that displays a "directory tree diagram"!

## Directory Pathnames
A pathname is used to specify a route to a file within the file system.

A pathname points to a file system location by following the directory tree hierarchy expressed in a string of characters in which path components, separated by a delimiting character, represent each directory. The delimiting character is most commonly the slash ("/"). Reference: https://en.wikipedia.org/wiki/Path_(computing)

The following table displays and defines commonly used directories (listed by directory pathname) for ALL Unix / Linux Filesystems:

| Directory Pathname | Purpose | 
| ------------- | ------------- |
| / | Root directory (ancestor to all directories) |
| /home | Used to store users’ home directories |
| /home/username | A specific User's Home Directory |
| /bin | Common system binaries (commands) |
| /usr/bin | Common utilities (commands) for users. |
| /usr/sbin | Common utilities for system administration |
| /etc | System administration files (eg. passwd) |
| /var | Dynamic files (log and mail files) |
| /tmp , /var/tmp | Temporary files for programs |
| /dev | Device driver files (terminals, printers, etc.) |

When you log into your Matrix account, you are automatically directed to your home directory.

This directory is where the user can store files, and create subdirectories to organize their files.

# INVESTIGATION 1: CREATING & MANAGING DIRECTORIES
In this investigation, you will learn how to create, navigate, list directory contents and remove directories in your Matrix account.

### Directory File Naming Rules

Before you learn how to create directories, it is important to understand what represents an appropriate directory filename.

Listed below are some common file-naming rules:
* Unix/Linux characters are case sensitive. It is recommended to be consistent (e.g. use all lowercase letters)
* Adopt a consistent directory naming scheme (this will help you to navigate within your directory structure)
* Make your directory names meaningful
* Avoid non-alphanumeric characters, as they may have a special meaning to the system that will make your work more difficult when changing to directories, etc.
* Avoid using spaces for directory names (consider periods, hyphens, and underscores instead)

## Part 1: Creating Directories
Creating subdirectories within your home directory makes it more efficient to save and access files on your Linux server.

A comparison would be rooms in a house. If there were no rooms, just one large room in a 3,000 square foot house, it would be "messy" and difficult to locate items. Each room in a house is used to for a specific purpose to be more productive to perform a task such as a kitchen, bedroom, bathroom, etc.

You will be creating the following directory structure within your home directory (refer to diagram on the right side).

### Perform the Following Steps:
**NOTE:** For several of the following commands, you will be using your Seneca username to replace the text: "your-seneca-id" in a pathname.

For example, if your Seneca user ID was _mkhan_ then you would display the pathname /home/your-seneca-id as: _/home/mkhan_

1. Login to your matrix account (you should know how to do this from performing [Tutorial 1 INVESTIGATION 1](https://wiki.cdot.senecacollege.ca/wiki/Tutorial_1:_Using_Your_Matrix_Server_Account#INVESTIGATION_1:_ACCESSING_YOUR_MATRIX_LINUX_ACCOUNT).

1. Issue a command to confirm that you are located in your home directory (you should know how to do this from performing [Tutorial 1 INVESTIGATION 2](https://wiki.cdot.senecacollege.ca/wiki/Tutorial_1:_Using_Your_Matrix_Server_Account#INVESTIGATION_2:_USING_THE_LINUX_SHELL).

1. Issue the following Linux command: `mkdir /home/your-seneca-id/uli101xx` (remember: use your Seneca username instead of "your-seneca-id") _NOTE: You should always confirm that you have created a directory. This can be done by issuing the ls command._

1. Issue the following Linux command: `ls /home/your-seneca-id/uli101xx` There are no contents that are contained in this newly-created directory; therefore, no contents appear. A useful option -d can be used to confirm that the actual directory has been created as opposed to viewing the contents of the directory.

1. Issue the following Linux command: `ls -d /home/your-seneca-id/uli101xx` You should now see just the directory listed. You can also combine the -d and -l options to provide more detail regarding the newly-created directory.

1. Issue the following Linux command: `ls -d -l /home/your-seneca-id/uli101xx` How can you confirm from the output of this command that the file uli101xx is a directory?

1. Issue the following Linux command: `ls -ld /home/your-seneca-id/uli101xx` Is the output from this command the same was the output from the previous command? If so, what does this say about how to use multiple options for Linux commands?

1. Issue the following Linux command to create the acp100xx and xyz100xx directories: `mkdir /home/your-seneca-id/acp100xx /home/your-seneca-id/xyz100xx` NOTE: You can create multiple directories by issuing the mkdir command with multiple arguments.

1. Issue the following Linux command to confirm that those directories have been created: `ls -ld /home/your-seneca-id/acp100xx /home/your-seneca-id/xyz100xx` Using a FULL pathname starting from the root directory (i.e. /) requires is a LOT of typing! Since we are already located in our home directory, we don't have to start from the root directory. This is called a "relative" pathname.

1. We will now create the subdirectories that are contained in the uli101xx directory. Issue the following Linux command to move to the uli101xx directory using a relative pathname: `cd uli101xx`

1. Issue a Linux command to confirm that your current location is in the uli101xx directory. You should know how to issue this command from a previous tutorial.

1. Issue the following Linux command to create the directories called notes, tutorials and samples: `mkdir notes tutorials samples`

1. Issue a Linux command to confirm that those directories have been created (you should already know how to do this).

1. There are better ways to create the same directory structure without using the cd command. Issuing the cd command prior to issuing other commands indicates to others that you are a novice or "newbie". You can actually lose marks on quizzes or tests if you issue multiple Linux commands to performed tasks that can be performed using a single Linux command with pathnames. Issue the following Linux command to return to your home directory: `cd`

1. Issue a Linux command to confirm that you are now located in your home directory.

1. Although we will teach you how to remove directories and their contents in another investigation, let's remove the created directory structure' and recreate the same directory structure using just one command using pathnames. Issue the following Linux command to remove all of the directories that you have created: `rm -r uli101xx acp100xx xyz100xx`

1. Issue a Linux command to confirm that the uli101xx, acp100xx and xyz100xx directories have been removed.

1. Issue the following single Linux command to create the entire directory structure: `mkdir -p uli101xx/notes uli101xx/tutorials uli101xx/samples acp100xx xyz100xx` _(NOTE: The -p option allows "parent" directories to be automatically created first to then create their subdirectories.)_

1. Issue the following Linux command to confirm that all of the directories have been created: `ls -ld uli101xx/ uli101xx/notes uli101xx/tutorials uli101xx/samples acp100xx xyz100xx`

### Running a Shell Script to Check your Work

Although you are being asked to create the directory structure, you might have made some mistakes.

For example:
* Forgetting to create a directory.
* Making syntax errors (eg. spelling or mixing up character case)
* Not creating subdirectories within specified directories.

To check for mistakes, a shell script has been created to check your work. If the checking shell script detects an error, then it will provide feedback and offer constructive feedback on how to fix that problem so you can re-run the checking shell scripts until your work is correct.

### Perform the Following Steps:

1. Make certain that your current directory is your home directory.
1. Issue the following Linux command to run a checking script: `~uli101/week2-check-1`
1. If you encounter errors, then view the feedback to make corrections, and then re-run the checking script. If you receive a congratulation message that there are no errors, then proceed to the next part.
