During my recent project development I had to create a windows batch file, which can be used in start-to-end automation, so this wiki documents all learning from the exercise. I may start from basic things, just to make sure that, I revise things fast even i visit this page later.

### Current Date -

To print current date
`# echo %date%`

### pushd/popd command - 
This is important set of command and important point to note here is, they both work in command line program stack.

`pushd` - Saves the current working directory location to memory
`popd` - Retrieves the last working directory location from memory pushed by `pushd` command.

Note that both are alias for commands `Push-Location` `Pop-Location`. And both serve basically the same purpose as the Unix-like `pushd `and `popd` commands.

Syntax -

`pushd <path>`

The optional command-line argument specifies the directory to make the current directory. If path is omitted, the `pushd` command prints the entry from the stack, as shown below; but doesn't change the current directory.

`C:\Users\vaibhav\AppData>pushd e:\users`

`e:\users>pushd`
`C:\Users\vaibhav\AppData`

`e:\users>`


