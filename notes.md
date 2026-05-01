- `grep` is a powerful search tool with many options for customization.
- `>`, `>>`, and `|` are different ways of redirecting output.
- `command > file` redirects a command's output to a file.
- `command >> file` redirects a command's output to a file without overwriting the existing contents of the file.
- `command_1 | command_2` redirects the output of the first command as input to the second command.
- `for` loops are used for iteration.


# Key Commands
- (command + shift + p): opens command prompt in VSCODE, lets you log into ron
- (command + p): opens file manager? in VSCODE, lets you open different files
- (tab): use for autocomplete when typing file/directory names. if there are multiple names that start the same it fills to where they diverge, then you need to provide more info to tell which one. you can hit tab 2x to pull up all the options
- (up arrow): cycles through past commands you have used, helpful to avoid retyping long commands
- (^C or ctrl + C): escape if the command is weird. if you get a bunch of < on new lines you should escape.
    - ending commanding with ' will also cause <'s, so type other ' to escape
- options: type -letter after command to access options. 
- (control + r): opens reverse search, which lets you search your history more easily
# Using BASH
`ls`: list, see what is in the directory you are in
- `ls directory`: see what is in that directory (with relative or absolute path)
- `ls -F`: tells you which if things in a directory are files or directories (directories will end with /)
- `ls -lrth`: prints info about all the stuff in whatever directory you're in, also orders them with newest at the bottom
    - `-l`: lists thing with info
    - `-r`: idk
    - `-t`: orders with newest first
    - `-h`: newest last/at bottom
- `ls *thing`: ls things that end with whatever you put behind *
    - `thing*`: only things that start with what you put before *
- `ls -a`: shows hidden files
    - hidden directories/files have a . in front of their name
- `ls -lh`: puts the files in human readable format, so it tells you how by the files are in a directory

`echo`: prints what you type after echo to the terminal (useful for combining with other commands)
- `echo *.txt`: this would return any names that ends with that file type (replace with any file type)

`cd`: opens a directory
- `cd`; `cd $HOME`: both of these send you to your home directory in ron (i.e.g mgg1026@ron)
- `cd (tab tab)`: pulls up all the directories in your current directory (all the places you could cd into, since you haven't specificed anything yet)
- `cd ../`: open directory behind you, ../../ will go back two, etc. 

`git clone`: clones a repository from github (need to put url after clone in the command)

`pwd`: print working directory, tells you where you are in ron/the server

`clear`: clears out the command line, moves you down below it

`man`: manual, will give you the manual for whatever command you do next. some of this is confusing. you can also google it. 

`q`: quit something in command line (e.g. less)

`head file`:  spits out 10 lines of the file.
- `head -# file`: spits out that # of lines

`tail`: shows last lines of a file
- `tail -# file`: will show that number of lines

`grep 'thing' file`: searches a file and returns only lines that have what you're looking for
- `grep '@' SRR097977.fastq` searches for @ in the file. gives you the lines that contains @ (which is usually header, since fastq headers start with @)
- `^thing`: only looks for thing at the beginning of the line
- `-B#`: returns the line with the search term along with #lines before it
- `-A#`: returns the line with the search term along with #lines after it
- `-v`: removes what you are searching for in the output
 - `grep -B1 -A2 NNNNNNNNNN SRR098026.fastq | grep -v '^--'` greps everything that doesn't have ^-- in it
- if put two files after search term it will grep in both of them. or can use a wildcard (start or end with what is before/after *)

`>`: redirect, redirects output from a command into a file
- `grep '@SRR097977' SRR097977.fastq > headerlines.txt`: this says search for this stuff in this file, then put it into a file. That makes a file in whatever directory you're in

`>>`: appends, adds something to a file rather than rewrites what's in it like > does

`|`: pipe, pipes the output of one command to the next command. `ls /bin/c* | wc -l` does the ls then puts that into wc -l that counts it (word count, gives lines, words, characters)
- `ls /bin/ | grep '^c' | wc -l` does the same thing, lists the things in bin, pulls up the ones that start with c, counts them, > file would put that into a file. 

`wc`: word count
- `-l`: line count
- `-w`: word count
- `-c`: character count

`history`: returns your history of commands
- you can grep in history to search for a command
- `history | grep 'wc'`: this would search your history for wc and return all the lines that have wc

`!#`: will rerun that line # from your history

`cp`: copy
- `cp file_1 cp_file_1`: makes a copy of the first file that is named the second name

`mv`: move
- `mv file directory`: moves file to directory
- `mv *backup.fastq backup/`: moves everything that ends with backup.fastq into the backup folder (new destination)

`rm`: remove, deletes files/directories 
- `rm -Rf backup/`: remove backup and everything in it

`less`: opens up a file and lets you look at it. q to escape
- `less -S`: puts everything on one line, easier to read

`cat`: view file somehow, but idk 

`mkdir`: makes a new directory named whatever you put at end of command

`which program`: tells you where a program is stored

## For Loops
lets you do the same thing a bunch of time but a little differently each time

ex:\
`for name in *fastq`\
`do`\
`name=$(basename ${name} .fastq)`\
`echo ${name}`\
`done`

or....

`for name in *.fastq`\
`do`\
`echo ${name}`\
`done`

this for loop would print the name of the first fastq file, then the second, etc. 

all for loops needs: for, do, and done. third line is what gets done over and over again. in this case, it puts a diffrent fastq name into {name} then echos it. 

`for filename in *.fastq do "name=$(basename echo -e ${filename} .fastq)" echo -e "mv${filename} S{name}_2026.txt done"`

idk what this would do. 
- `basename` gets rid of repetitive parts of names.

# Using Github
`cd $HOME
git clone https://github.com/<YOURGITHUBUSERNAME>/Bioinformatics-Notes.git`
- This is how you clone a repo from Github to your Ron (whatever directory you're in then)


# Lab 7
curl url: go get this file that's at this place

1. How many different generations exist in the data?
- 50,000, the largest generation is 50,000
cut -f2 -d',' Ecoli_metadata_composite.csv | sort | uniq, should show the uniq values for column 2 in order
cut -f2 -d',' Ecoli_metadata_composite.csv | sort | uniq -c | grep -v 'gen'
i don't remember what cut does



## File permissions
The first part of the output for the `-l` flag gives you information about the file's current permissions. There are ten slots in the
permissions list. The first character in this list is related to file type, not permissions, so we'll ignore it for now. The next three
characters relate to the permissions that the file owner has, the next three relate to the permissions for group members, and the final
three characters specify what other users outside of your group can do with the file. We're going to concentrate on the three positions
that deal with your permissions (as the file owner).
Here the three positions that relate to the file owner are `rw-`. The `r` means that you have permission to read the file, the `w`
indicates that you have permission to write to (i.e. make changes to) the file, and the third position is a `-`, indicating that you
don't have permission to carry out the ability encoded by that space
- permissions says who can read/write/execute files
    drwxrwxrwx | d = file type, 1st rwx = permissions for user, 2nd is permissions for group, 3rd is permission for others
- new files you only get read and write permissions, but not execute. we want to remove overwrite permission
    chmod -w SRR097977_backup.fastq, change mode, remove write for the user for that file

## Conda
conda: anaconda, python program that helps other programs work will in bash. when you log in the conda environment is clean so nothing is loaded. need to load environments with tools like r. conda helps with collaborations/reproducubility, since everyone has all the same tools
    conda activate genomies: activates genomics environment, which has tools we will use a lot. if a program isn't working make sure you're in genomices (it will say '(genomics)' before your username)

## General stuff
N in sequence data is an unknown nucleotide (sequencer isn't sure what the nucleotide is)
