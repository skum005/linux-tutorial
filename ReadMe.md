# Linux Tutorial

## What's on the terminal 

Once you are on a linux machine, the terminal will show the details of user, machine and etc. Below is the example

**root@35eb2d8e77f8:~#**

- root - represent the user. In the above case we are logged in with root user
- 35eb2d8e77f8 - represents machine id
- Tilda(~) - represents that we are in home directory
- hash(#) - represents that we are logged as a root user. For normal users it would be shown as $

## Few basic commands:

uname - prints the name of the operating system 
whoami - prints the current user name
sleep 5 - sleeps for 5 seconds
sudo su root - to change the user to root
cd ~ - to navigate to home directory
cd / - to navigate to root directory 
cd /test/abc - to navigate to test/abc directory from root
cd test/abc - to navigate to test/abc directory from current directory

## Command arguments or options

Commands can be used along with options & arguments. A command argument is something that is additionally added to the command. 

Few examples below

- `ls -a`:  lists all files including hidden
- `ls -a -l`: list all files with a list format and the options can be combined and it will become ls -al
- `ls -al /home`: This is an example of a command with options(-a and -l) and argument. This command list all files with a list format in home directory 
- `mkdir -p files/projectA/documentation`: creates files, ProjectA and documentation directories
- `ls -al ..` : to list the files in the parent directory 
- `mkdir ~/projectB`: creates a directory called projectB in home directory(as ~ represents home directory)

## File operations

- create a file: 
  - touch myfile.txt - creates a file(with name myfile.txt) with no content
  - echo "hello there" > file_name - creates a file(with name myfile.txt) with content mentioned in the double quotes
  - cat > myfile.txt (press enter then add required content and once done press control + d)
- create directory:
  - mkdir mydir - creates a directory called mydir in the current working directory
  - mkdir ~/mydir - creates a directory called mydir in the home directory
  - mkdir /mydir - creates a directory called mydir in the root directory
  - mkdir -p myfiles/pictures - creates directory myfiles(if doesn't exist) in the current working directory and creates pictures directory in myfiles directory. the option p stands for parent
- remove files
  - rm myfile.txt - remove a file present in the current directory
  - rm myfile1.txt myfile2.txt - removes both files myfile1.txt and myfile2.txt
  - rm -r myfiles_dir - removes the directory myfiles_dir and all files inside it
  - rm -rf myfiles_dir - force removes(ignores any errors/confirmations) the directory myfiles_dir and all files inside it
  - rm -r myfiles_dir/* - removes all files from myfiles_dir but doesnt remove myfiles_dir

## validating application logs: 

command chaining & grep:

Pipe symbol can be used for command chaining. The output of first command would become input for next

Example: ```cat fileA | grep error``` - reads a file called FileA and searches for the word **error** in the output & prints all lines having the word **error**

To save the results you can use the command ```cat fileA | grep error > errors.txt```

Word Count:

Command to find lines having a word ```cat test.txt | grep line | wc -l```

FIND: 

Syntax for find command is: find <location of search> <option>

e.g. ```find . -name="*.conf.*" | grep db```