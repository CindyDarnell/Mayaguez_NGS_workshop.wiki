## Creating and Navigating Directories

Open Terminal
(Launch > Other > Terminal) <br />
Type **pwd** and hit enter. <br />

`$ pwd` <br />

This prints the file path to our working directory: <br />

[[https://github.com/CindyDarnell/Mayaguez_NGS_workshop/blob/master/screenshots/Screen Shot 2018-11-20 at 10.52.39 AM.png]]

To create a directory, use the **mkdir** command. <br />

`$ mkdir new_directory` <br />

To navigate into new directory (change directory), use the **cd** command. <br />

`$ cd new_directory` <br />
`$ pwd` <br />

[[https://github.com/CindyDarnell/Mayaguez_NGS_workshop/blob/master/screenshots/Screen Shot 2018-11-20 at 10.57.30 AM.png]]
Notice the that my command line also says my working directory (Computer:working_directory User$) <br />

###

To go up one directory: <br />

`$ cd ..` <br />

Why does this work? We use "**.**" to mean the working directory and "**..**" to mean the parent of our working directory. This will come in handy later! <br />

To get to my home directory from anywhere: <br />

`$ cd` <br />

You can also move to any directory by typing the entire file path. This will let you move up, down, around and sideways without having to worry about the directory structure. <br />

`$ cd /Users/CDarnell/new_directory` <br />

Cool. Now we move around directories, but how do we know what is in them? It'd be great if we had some way to _list_ them...

`$ ls` <br />

[[https://github.com/CindyDarnell/Mayaguez_NGS_workshop/blob/master/screenshots/Screen Shot 2018-11-20 at 11.09.34 AM.png]]
This is the same list we get from Finder. <br />

[[https://github.com/CindyDarnell/Mayaguez_NGS_workshop/blob/master/screenshots/Screen Shot 2018-11-20 at 11.09.42 AM.png]]
There is a lot more you can do with the **ls** command. To access the manual (or the manual for any default shell command), use the **man** command. <br />

`$ man ls` <br />

[[https://github.com/CindyDarnell/Mayaguez_NGS_workshop/blob/master/screenshots/Screen Shot 2018-11-20 at 11.16.42 AM.png]]
Scroll up and down with arrow keys to see all the **options**. We can call these options with a flag. Flags tell the command to add this option to the default settings (or overwrite the default). Let's try one. To quit the manual view, press **q** for quit. <br />

My screen is getting pretty messy, though. What if I want to **clear** it? <br />

`$ clear` <br />

My history is not gone. I can access all my previous commands by using the arrow keys! This is very helpful when debugging or repeating tasks. <br />

Back to **ls**. Looking through the manual, the **-l** option seemed pretty interesting (note: capitalization is important! -L is a different option!) <br />

[[https://github.com/CindyDarnell/Mayaguez_NGS_workshop/blob/master/screenshots/Screen Shot 2018-11-20 at 11.25.35 AM.png]] <br />
[[https://github.com/CindyDarnell/Mayaguez_NGS_workshop/blob/master/screenshots/Screen Shot 2018-11-20 at 11.27.28 AM.png]] <br />

`$ ls -l` <br />

[[https://github.com/CindyDarnell/Mayaguez_NGS_workshop/blob/master/screenshots/Screen Shot 2018-11-20 at 11.28.57 AM.png]] <br />

## Activity

Using the **mkdir** command and navigation commands, create directories with the following structure: <br />

[[https://github.com/CindyDarnell/Mayaguez_NGS_workshop/blob/master/screenshots/Screen Shot 2018-11-25 at 9.01.59 AM.png]] <br />




**Copy and paste this code to check your work**

`$ pwd;find . -type d -print 2>/dev/null|awk '!/\.$/ {for (i=1;i<NF-1;i++){printf("│   ")}print "├── "$NF}'  FS='/'` <br />

## Tips and other commands

**Tab**: the tab key will automatically fill in file or directory names in your working directory once you start typing. If there are more than one file that begin with the same letter, you need to keep typing until they differentiate and then use tab. <br />

**\***: the asterisk is a wildcard indictor. More on this later. <br />

### Moving a file <br />

`$ mv <path/to/filename> <newpath/to/filename>` <br />

Your file will be gone from the original directory <br />

We can also use this command to rename a file <br />

`$ mv <filename1> <filename2>` <br />

### Copying and pasting a file <br />

`$ cp <path/to/filename1> <newpath/to/filename>` <br />

Your file will be in both the original and new directories <br />

### Removing a file <br />

`$ rm <filename>`<br />

This only works for files, not directories. However, we can add a flag to remove directories as well. How do we figure this out? <br />

**BE CAREFUL WITH THIS ONE. IT WILL NOT PROMPT YOU.** <br />

### Uncompressing files <br />

`$ unzip <filename.zip>` <br />
`$ gunzip <filename.gz>` <br />

### Looking at gzipped file without uncompressing it <br />

`$ gzcat <filename.gz>` <br />

###

## We are ready to begin processing our data!
