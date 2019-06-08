# Setting up your Development Environment

### 💻 OS: Ubuntu Linux

#### 📜 Installing Node.js + NPM on Ubuntu
_Make sure to use "Install Node.js from the NodeSource repository"_

https://linuxize.com/post/how-to-install-node-js-on-ubuntu-18.04/

#### 📜 Installing VisualStudio Code on Ubuntu
https://linuxize.com/post/how-to-install-visual-studio-code-on-ubuntu-18-04/

> Notes:
> 1. Comes with Git installed
> 2. We love this IDE, but you can use whatever you want!

#### 📜 Installing Git 

_Use: "Installing Git with Default Packages"_

https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-18-04

> Notes:
> 1. If you're already using VSCode you don't need this

***

### 💻 OS: All 

#### 🎥 Quick intro to VSCode IDE
https://www.youtube.com/watch?v=Sdg0ef2PpBw

#### 📜 Configuring Git after it's Downloaded
_Use: "Setting your git username for every repository"_

https://help.github.com/en/articles/setting-your-username-in-git#setting-your-git-username-for-every-repository-on-your-computer

### Terminals

#### 📜 Generating SSH Keys | 💻 OS: Linux & Mac

https://medium.com/risan/upgrade-your-ssh-key-to-ed25519-c6e8d60d3c54

> Notes:
> 1. SSH Keys are like passwords, don't share them!
> 2. SSH Keys are a good way to connect to things through your terminal

#### 🎥 Beginner's Guide to the Bash Terminal | 💻 OS: Linux

https://www.youtube.com/watch?v=oxuRxtrO2Ag

***
### Version Control Systems

> Version control systems are a category of software tools that help a software team manage changes to source code over time. Version control software keeps track of every modification to the code in a special kind of database. [source](https://www.atlassian.com/git/tutorials/what-is-version-control)

#### ▶️ How to Use Git: Interactive Git Tutorials
_You can go straight to lesson one [here](https://www.katacoda.com/courses/git/1)_

https://www.katacoda.com/courses/git/

#### 📜 Git & Github: How to fork & clone a repo
_Try doing this with https://github.com/liquidcarrot/carrot_

https://help.github.com/en/articles/fork-a-repo

Immediately after successfully cloning your fork

Go into the new folder `carrot` using `cd carrot/`

And then, set 🥕 Carrot as your upstream

`git remote add upstream git@github.com:liquidcarrot/carrot.git`

_To check if it was successful:_

`git remote -v`

> Notes:
> 1. This well help keep your local copy of `carrot` synced with the latest changes
> 2. If this was successful you should see upstream when you run `git remote -v`

#### ✨ Custom Git Configuration
_We use this configuration as our default_

```
[user]
    email = your.email@gmail.com
    name = Your Name
[push]
    default = simple
[core]
    autocrlf = input
[alias]
    s = status -s
    lg = log --oneline --decorate --graph
    g = grep --break --heading --line-number
[pull]
    rebase = true
```

To edit your git configuration file type this into your terminal
`git config --edit --global`

_For some crazy git config settings, check this out!_
📜 https://gist.github.com/scottnonnenberg/fefa3f65fdb3715d25882f3023b31c29
