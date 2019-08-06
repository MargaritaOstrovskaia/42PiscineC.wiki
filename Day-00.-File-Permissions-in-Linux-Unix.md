# File Permissions in Linux/Unix
![](https://github.com/MargaritaOstrovskaia/42PiscineC/blob/master/instructions/day%2000/description_file_info.png)
![](https://github.com/MargaritaOstrovskaia/42PiscineC/blob/master/instructions/day%2000/files_permissions.png)
![](https://github.com/MargaritaOstrovskaia/42PiscineC/blob/master/instructions/day%2000/chmod.png)

# How to Create Hard Links in Linux
To create a hard links in Linux, we will use ln utility. For example, the following command creates a hard link named tp to the file topprocs.sh.
* `$ ln topprocs.sh tp`

![](https://github.com/MargaritaOstrovskaia/42PiscineC/blob/master/instructions/day%2000/create-a-hard-link.png)

Looking at the output above, using ls command, the new file is not indicated as a link, it is shown as a regular file. This implies that tp is just another regular executable file that points to the same underlying inode as  topprocs.sh.

To make a hard link directly into a soft link, use the -P flag like this.
* `$ ln -P topprocs.sh tp`

# How to Create Symbolic Links in Linux
To create a symbolic links in Linux, we will use same ln utility with -s switch. For example, the following command creates a symbolic link named topps.sh to the file topprocs.sh.
* `$ ln -s ~/bin/topprocs.sh topps.sh`
* `$ ls -l topps.sh`

![](https://github.com/MargaritaOstrovskaia/42PiscineC/blob/master/instructions/day%2000/create-a-symbolic-link.png)

From the above output, you can see from the file permissions section that topps.sh is a link indicated by l: meaning it is a link to another filename.
If the symbolic link already exist, you may get an error, to force the operation (remove exiting symbolic link), use the -f option.
* `$ ln -s ~/bin/topprocs.sh topps.sh`
* `$ ln -sf ~/bin/topprocs.sh topps.sh`

![](https://github.com/MargaritaOstrovskaia/42PiscineC/blob/master/instructions/day%2000/force-creation-of-existing-symbolic-link.png)

To enable verbose mode, add the -v flag to prints the name of each linked file in the output.
* `$ ln -sfv ~/bin/topprocs.sh topps.sh`
* `$ $ls -l topps.sh`

![](https://github.com/MargaritaOstrovskaia/42PiscineC/blob/master/instructions/day%2000/enable-verbosity-when-creating-a-symbolic-link.png)