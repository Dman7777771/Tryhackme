TryHackMe – Linux Fundamentals
Introduction
Linux is a popular operating system used on servers and in cybersecurity. In this room, I learned how to interact with Linux using the terminal (command-line interface).
The terminal allows users to communicate with the operating system by entering commands instead of using a graphical interface.
1. Basic Linux Commands
A command is an instruction given to a computer to perform a specific task.
Command
Explanation
whoami
Displays the username of the current user.
echo
Displays text or messages in the terminal.
pwd
Shows the current working directory.
ls
Lists files and folders in the current directory.
cd
Changes the current directory.
cat
Displays the contents of a file.
Examples
whoami
echo "Hello Linux"
pwd
ls
cd Documents
cat example.txt
2. Linux Operators
Linux provides special operators that help us control how commands run and where their output goes.
Operator
Explanation
&
Runs a command in the background.
&&
Runs the second command only if the first command succeeds.
>
Redirects output into a file, replacing its existing content.
>>
Adds output to the end of a file without deleting existing content.
Examples
sleep 60 &
Runs the sleep command in the background.
echo "Hello" && echo "World"
Runs the second command after the first command succeeds.
echo "Hello Linux" > notes.txt
Writes text into a file, replacing its previous content.
echo "Learning Linux" >> notes.txt
Adds new text to the end of the file.
3. Searching for Files and Text
Linux provides commands that help users search for files and information quickly.
Command
Explanation
find
Searches for files and directories by name or other conditions.
grep
Searches for specific text inside files.
Examples
find . -name "passwords.txt"
Searches for a file named passwords.txt in the current directory and its subdirectories.
grep "password123" passwords.txt
Searches for the text "password123" inside passwords.txt.
4. What I Learned
From this section, I learned:
How to interact with Linux using the terminal.
How to identify the current user using whoami.
How to navigate directories using cd, ls, and pwd.
How to display file contents using cat.
How to display messages using echo.
How to use Linux operators to control commands and redirect output.
How to search for files using find and search inside files using grep.
5. Screenshots
Screenshots showing my practical exercises and progress will be included in the screenshots folder.
Conclusion
This section introduced me to the Linux terminal and its basic commands. I learned how to navigate the file system, search for information, and control command execution. These skills are important for working with Linux systems in cybersecurity.
