# Setup the ROS environment

## 1. Get started with shell
[Shell](https://www.wikiwand.com/en/Shell_(computing)) is a user interface for access to an operating system's services. In general, operating system shells use either a command-line interface (CLI) or graphical user interface (GUI), depending on a computer's role and particular operation. It is named a shell because it is the outermost layer around the operating system.

### First trial of Bash - the shell used by default in terminals on Ubuntu
#### How to open a terminal?
You can either press `CTRL + ALT + T` or search `terminal` in the application panel.
![image](images/how_to_open_terminal.png)

#### Bash command
Now, type the command below and press `Enter`, you will see the return of the command shown in the terminal.
```
echo "Hello world"
```
Congratulation! You are getting into the world of bash. But you still have a long way to go. Be sure to get familiar with the commands listed below before moving to the next step. There are also some good tutorials available online. You can check the [basic version](https://linuxconfig.org/bash-scripting-tutorial-for-beginners) and the [advanced version](https://tldp.org/LDP/Bash-Beginners-Guide/html/index.html).
- cd
- ls
- git
    - clone
    - branch
- cat
## 2. Install Singularity
Please look through the tips below first and then follow the [official guide](https://sylabs.io/guides/3.6/user-guide/quick_start.html) to install Singularity container.

> Tips: 
> 1. Don't be scared. The only thing you have to do is to copy and paste the code inside each green code block to your terminal and press `Enter`. 
> 2. Don't include **$** when copying the code.
> 3. Every command starting with `sudo` will require you to enter the password. Remember, the character won't show up when you are typing the password. Just enter the whole password and press `Enter`.