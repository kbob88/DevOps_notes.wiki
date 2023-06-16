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
### input text from stdin
`recive-some-output > text.file` will redirect outut of commant to file. Each time file content be **renewed**; _Example:_ `ps -ef > test_stdin.log`

`recive-some-output >> text.file` will redirect outut of commant to file. Each time file content be **appended**; _Example:_ `ps -ef > test_stdin.log`




grep --color -rnw '/Users/dsavchuk/gh/ucs-ansible' -e '- name: QUADRA-01' - paints with color recursively founded text which specified after argument  -e in folder wich specified after arguments -rnw