# Linux Commands for Beginners  

A quick reference guide to some of the most useful Linux commands that every beginner should know.
All the commands are case-sensitive.

# Commands

- print current working directory
  
  ```bash
  pwd

- list all the files and directories/folders in the current directory

  ```bash
  ls

- clear the terminal

  ```bash
  clear
  ```
  you can use the shortcut `CTRL + l` for clear the terminal as well.

- create a directory/folder

  ```bash
  mkdir <folderPath>
  ```
  you can create multiple folders at once.

  ```bash
  mkdir exe build
  ```
  this will create two folders named `exe` and `build`.
  
- change directory

  ```bash
  cd <path>
  ```
  
- remove a directory/folder

  ```bash
  rmdir <folderPath>
  ```
  Note: This command is only work if the folder/directory you want to delete is empty.

- remove a nested folders/directories

  ```bash
  rm -r <folderPath>
  ```
  This command is used to a directory/folder and everything inside.
  if you type `rm -r *` then everything inside the current folder will be deleted including files and folders.

- remove a file

  ```bash
  rm <fileName>
  ```
- copy a file

  ```bash
  cp <sourceFile> <newFile>
  ```
  you can use `-R` flag to copy entire folder/directory.

- move a file or folder

  ```bash
  mv <source> <destination>
  ```
  you can this command to rename files as well.
  
   ```bash
  mv <oldfilename> <newfilename>
  ```
  you can move the all the contents inside a directory/folder to another folder using the command.

  ```bash
  mv * <destination Folder>
  ```

- cat command
  - This command can be used to various operations.
  1. write to a file

     ```bash
     cat > hello.txt
     ```
     this is will let you write to the file and you can quit by press `CTRL + d`.
     
  2. view the contents of a file

     ```bash
     cat hello.txt
     ```
     this will print the contents of the file `hello.txt`.
     
  3. add new lines to the file

     ```bash
     cat >> hello.txt
     ```
     this will let you add new lines to the end of the file `hello.txt` and you can quit from it by pressing `CTRL + d`.

- create a file

  ```bash
  touch <filename>
  ```
