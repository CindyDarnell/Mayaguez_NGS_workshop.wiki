# ****Creating and navigating directories****

###

Open Terminal
(Launch > Other > Terminal)

Type pwd and hit enter

`$ pwd`

This prints the file path to our working directory

<img src="https://drive.google.com/uc?id=1yWIMz620u7_jw3GsmVLtlFuYG_NVZMML" width="750">

To create a directory

`$ mkdir new_directory`

To navigate into new directory (change directory)

`$ cd new_directory` <br />
`$ pwd`

<img src="https://drive.google.com/uc?id=1fGjLzXZr3CKUKX65U5IpLXaswixOT2NZ" width="750">

Notice the that my command line also says my working directory (Computer:working_directory User$)

To go up one directory

`$ cd ..`

Why does this work? We use "." to mean the working directory and ".." to mean the parent of our working directory. This will come in handy later!

To get to my home directory from anywhere

`$ cd`

You can also move to any directory by typing the entire file path. This will let you move up, down, around and sideways without having to worry about the directory structure.

`$ cd /Users/CDarnell/new_directory`

Cool. Now we move around directories, but how do we know what is in them? It'd be great if we had some way to list them

`$ ls`

<img src="https://drive.google.com/uc?id=1dJXqt2HW-Uq9uzVjAOrWwVOyFObDgRAn" width="750">

This is the same list we get from Finder

<img src="https://drive.google.com/uc?id=12PuKwwtIN2Ul85skD6tyYVfC-lCdLGm0" width="750">

There is a lot more you can do with the "ls" command. To access the manual (or the manual for any default shell command)

`$ man ls`

<img src="https://drive.google.com/uc?id=1X2piReRXZmv8uzZKiGzJLylOzagIDwTW" width="750">

Scroll up and down with arrow keys to see all the options. We can call these options with a flag. Flags tell the command to add this option to the default settings (or overwrite the default). Let's try one. To quit the manual view, press 'q' for quit.

My screen is getting pretty messy though. What if I want to clear it?

`$ clear`

My history is not gone though. I can access all my previous commands by using the arrow keys! This is very helpful when debugging or repeating tasks.

Back to "ls". Looking through the manual, the -l option seemed pretty interesting (note: capitalization is important! -L is a different option!)

<img src="https://drive.google.com/uc?id=1oOjWjNtRhSKeKRrVfzTA5cR5EhDpax35" width="750">  <br />
<img src="https://drive.google.com/uc?id=1W_yYEQQ2Qgw1mPK3_8Nkr5WurrU6KaQP" width="750">

`$ ls -l`

<img src="https://drive.google.com/uc?id=13UXqWkvcfNOOAkusK0I1dScI0JJQhTpe" width="750">

**drwxr-xr-x@**  <br />
d = directory  <br />
_Owner permissions_  <br />
r = readable  <br />
w = writable  <br />
x = executable (file) or searchable (directory)  <br />
_Group permissions_  <br />
r = readable  <br />
\- = NOT writable  <br />
x = executable or searchable  <br />
_Other permissions_  <br />
r = readable  <br />
\- = NOT writable  <br />
x = executable or searchable  <br />
@ = extended file attributes for extra description  <br />  <br />

We don't need all this information now, but if we want to write protect something in the future, now we know how to read the file mode. We can also see which of my directories are hogging up my memory!

## Activity

Using the "mkdir" command and navigation commands, create directories with the following structure:

<img src="https://drive.google.com/uc?id=1sLnefAxuqHEDlKNLB3Gk48WHWsEhoR5R" width="300">


**Copy and paste this code to check your work**

`$ pwd;find . -type d -print 2>/dev/null|awk '!/\.$/ {for (i=1;i<NF-1;i++){printf("│   ")}print "├── "$NF}'  FS='/'`

### Tips and other commands

Tab: the tab key will automatically fill in file or directory names in your working directory once you start typing. If there are more than one file that begin with the same letter, you need to keep typing until they differentiate and then use tab.

\*: the asterisk is a wildcard indictor. More on this later. <br />

**Moving a file** <br />
`$ mv <path/to/filename> <newpath/to/filename>` <br />
Your file will be gone from the original directory <br />

We can also use this command to rename a file <br />
`$ mv <filename1> <filename2>` <br />

**Copying and pasting a file** <br />
`$ cp <path/to/filename1> <newpath/to/filename>` <br />
Your file will be in both the original and new directories <br />

**Removing a file** <br />
`$ rm <filename>`<br />
This only works for files, not directories. However, we can add a flag to remove directories as well. How do we figure this out? <br />

**Uncompressing files** <br />
`$ unzip <filename.zip>` <br />
`$ gunzip <filename.gz>` <br />

**Looking at gzipped file without uncompressing it** <br />
`$ gzcat <filename.gz>` <br />
