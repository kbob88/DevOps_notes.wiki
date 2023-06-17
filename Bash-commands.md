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
`some-script.sh < sometext.txt` - will redirect content of file to **stdin** like it typed in cmd.

# Pipes

### Redirection of streams
`first-app | second-app | third-app` - will redirect **stdout** from **first-app** to (->) **stdin** of **second-app** than redirect **stdout** from of **second-app** to (->) **stdin** of **third-app**. _Example:_ `cat /etc/passwd | grep '/bin/zsh' | less`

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