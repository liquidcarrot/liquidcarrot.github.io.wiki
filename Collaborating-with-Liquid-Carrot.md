Hello prospective carrot! 👋 

Thanks for considering collaborating with us in making [Carrot](https://github.com/liquidcarrot/carrot) the best JavaScript library for AI in the world 🌍

To help you get started we've curated a list of guides and steps to follow. Please take some time to read them and feel free to reach out with any questions you might have: people@liquidcarrot.io 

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

# 🛠 Tools 

### JavaScript Sandbox Environments
> A software sandbox is no different than a sandbox built for a child to play. We simulate a real environment but with restrictions on what can happen. [source (adapted)](https://stackoverflow.com/questions/2126174/what-is-sandboxing)

#### ⛏️ Codepen
> Online code editor and front-end web developer community

https://codepen.io/

***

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

# 👩‍💻 Getting familiar with JavaScript

#### ▶️ Introduction to JavaScript
https://scrimba.com/g/gintrotojavascript

#### ▶️ "Advanced" JavaScript Features
https://scrimba.com/g/gintrotoes6

#### ▶️ Modern JavaScript (ES6+)
https://scrimba.com/g/ges6

# 🧠 Getting familiar with Neural Networks

#### 📜 Absolute Basic Explanation of Neural Networks
https://becominghuman.ai/making-a-simple-neural-network-2ea1de81ec20

#### 🎥 Intro to mechanics of Neural Networks (playlist)
https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi

# 💯 Best practices 

#### 📜 Test Driven Development by Eric Elliot
https://medium.com/javascript-scene/tdd-changed-my-life-5af0ce099f80

#### 📜 Unit Testing with Mocha and Chai
https://codeburst.io/javascript-unit-testing-using-mocha-and-chai-1d97d9f18e71

#### 📜 Composing Software by Eric Elliot (Comprehensive Series)
https://medium.com/javascript-scene/composing-software-an-introduction-27b72500d6ea

#### 📜 Writing Good Commit Messages
https://chris.beams.io/posts/git-commit/