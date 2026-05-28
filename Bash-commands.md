# Search

### Find files

`find -name "file.jpg"` - will find file by name

`find -name "*.jpg"` - will find all **jpg** files 

`find ~/dir/subdir -name "*.jpg"` - will find all files in specified folder

# Filtering output info

### grep

`grep "word" file.txt` - will find specific word in file

`grep -c "word" file.txt` - will counts how many times the word appears in the text

`grep -r "word" ~/` - will find word in home directory

# Text view, input, output, edit

### View file in CMD
`cat` - just view file in cmd and proceed to work

`less`- interactive text viewer (**UP**, **Down** to scroll text, **g** do to the 1-st string, **G** do to the last string, **q** exit) 
### Edit file in CMD
`nano` - interactive redactor with hints in the bottom
`vi` - interactive redactor ##### **TBD**
### input text manually to some file 
```
cat > EOF > textfile.txt
1-st string of some text
...
last string of some text
EOF
```
### Redirect output from **stdout** to file
`recive-some-output > text.file` - will redirect output of commant to file. Each time file content be **renewed**; _Example:_ `ps -ef > test_stdin.log`

`recive-some-output >> text.file` - will redirect output of commant to file. Each time file content be **appended**; _Example:_ `ps -ef > test_stdin.log`

### Redirect output from **stderr** to file
`recive-some-output 2> text.file` - will redirect output of errors to file. Like in previous case each time file content be **renewed**
`recive-some-output 2>> text.file` - will redirect output of errors to file. Like in previous case each time file content be **appended**

### Redirect **stdin** from file
`some-script.sh < sometext.txt` - will redirect content of file to **stdin** like it typed in cmd

# Pipes

### Redirection of streams
`first-app | second-app | third-app` - will redirect **stdout** from **first-app** to (->) **stdin** of **second-app** than redirect **stdout** from of **second-app** to (->) **stdin** of **third-app**. _Example:_ `cat /etc/passwd | grep '/bin/zsh' | less`

# Archives

### Unpacking

`unzip file.zip` - will unpack **zip** archive

`gunzip file.gz` - will unpack **gz** archive and delite arhive file

`tar -xvf file.tar` - will unpack **tar** archive

`tar -zxvf file.tar.gz` - will unpack **tar.gz** archive with **gunzip**

`tar -jxvf file.tar.bz2` - will unpack **tar.bz2** archive with **bunzip2**

`tar -xf file.tar.xz` - will unpack **tar** archive compressed by **xz**

### Packing

`zip archive_name.zip folder_with_files/*` - will archive all files in folder

`tar -zcvf archive_name.tar.gz folder_with_files/*` - will pack files or folders to **tar** file and archive with **gzip**

`tar -jcvf file.tar.bz2 folder_with_files/*` - will pack files or folders to **tar** file and archive with **bunzip2**

**Not easyest way of creating arcive *.tar.gz**

```
tar -cvf archive_name.tar folder_with_files/*
gzip archive_name.tar
```
 first line will add all files in folder to one file, second line will add .tar file in .gz arhive

# Network

### Download files with **wget**
`wget https://some-site.com/file.jpg` - will download file to existing directory

`wget -P ~/Desktop/pictures  https://some-site.com/file.jpg` - will download file to specified directory (~/Desktop/pictures)

`wget -O 1.jpg  https://some-site.com/file.jpg` - will download file to existing directory with specified name (1.jpg)

`wget -i links-file.txt` - will download files from each link listed in file

`wget --spider https://some-site.com/file.jpg` - will check if remote file exists, if not, responds 'broken lin'

more opitons:
`-q` - quiet mode, turn off wget output.

`nv` - no verbose. Turn off verbose without being completely quiet, which means that error messages and basic information still get printed.




grep --color -rnw '/Users/dsavchuk/gh/ucs-ansible' -e '- name: QUADRA-01' - paints with color recursively founded text which specified after argument  -e in folder wich specified after arguments -rnw

### Hard drive interaction
`lsblk` - will show all the drives with partitions
`df -Th` - view file system types with mount points and size details
`nvme list` - list a table with all NVMe devices, contains all info such S/N model name etc.
`sudo smartctl -A /dev/nvme0n1` - check NVMe device SMART information 
`echo $PASSWORD | sudo -S smartctl -A /dev/nvme0n1` - run SMART information check programmaticaly enter 'sudo' password

## Create partition

`sudo /sbin/parted -s /dev/nvme0n1 print` - check partition table details
`sudo parted /dev/nvme0n1 --script mklabel gpt` - create partition table GPT
`sudo parted /dev/nvme0n1 --script mkpart primary 0% 100%` - create a single partition with 100% disk space
`sudo mkfs.exfat -n TEST /dev/nvme0n1p1` - format the partition to exFAT for drive nvme0n1p1

## Mount the Drive
`sudo mkdir -p /mnt/TEST` - create a mount point
`sudo mount /dev/nvme0n1p1 /mnt/TEST` - mount the partition
`df -h | grep nvme` - verify the mount
`blkid /dev/nvme0n1p1` - find the UUID of the partition (for auto-mount on reboot)
`UUID=YOUR-UUID-HERE /mnt/DUT01 exfat defaults,nofail 0 0` - add this line to /etc/fstab (for auto-mount on reboot)