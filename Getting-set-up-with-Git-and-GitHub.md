## Introduction to Git and GitHub
This guide will get you set up using both Git and GitHub (these are different things!), and show how to use them to work on fehmtk.

**Git:** an open source version control software that runs on your computer, usually accessed via the command line.
**Github:** online hosting for git repositories, allowing code to be shared. Includes support for pull requests and code review.

## Cloning fehmtk
This will pull down the most recent copy of the code for you to start using. This is a one-time operation; pulling down future changes will be simpler.
1. Get the repository's URL from GitHub <img align="right" src="https://user-images.githubusercontent.com/13643861/197744624-6e6ff9eb-c67a-44d2-8741-227e5c7e28d7.png" alt="Clone URL">
    1. Go to the [fehmToolkit homepage](https://github.com/UCSC-Hydrogeology/fehmToolkit)
    1. Click the green "Code" button on the top right
    1. Click SSH (clicking this once makes this your default, so you only need this the first time)
    1. Copy the URL there (should look like `git@github.com:...`)
1. Run `git clone` locally
    1. Open a command line window (`Terminal` on Mac)
    1. Navigate to where you want your copy of the repository to be (e.g. `cd ~/code`)
    1. Run the command with the pasted URL at the end, like this: `git clone git@github.com:...`

## Setting up access to make changes
This project is open-source, so you can `clone` and `pull` changes without any special permission. But you'll need to be a collaborator on the project to be able to `push` your own changes, and be involved in code reviews.

1. Get invited to the repository or project
    1. Ask one of the project owners to add you to the [UCSC-Hydrogeology](https://github.com/UCSC-Hydrogeology) organisation
        * Can get access to the [fehmToolkit](https://github.com/UCSC-Hydrogeology/fehmToolkit) repository alone, if more appropriate
    1. Accept the invite (should come via email)
1. Add SSH keys to GitHub (do this once per computer!)
    1. Open a command line window (`Terminal` on Mac)
    1. Generate a new SSH key (keep the default location `~/.ssh/id_ed25519`)
        ```zsh
        ssh-keygen -t ed25519 -C "your_email@example.com"
        ssh-add -K ~/.ssh/id_ed25519
        ```
        * If you get an error like `Could not open a connection to your authentication agent`, this is because the software we're trying to use to manage your ssh key hasn't been started. Run ``eval `ssh-agent -s` `` to start it.
    1. Add `ssh-add -K ~/.ssh/id_ed25519 &> /dev/null` to your `~/.bash_profile` or `~/.zprofile`
        * If you don't know which shell you're using, `echo $SHELL` should tell you
    1. Upload your public key to the [GitHub settings page](https://github.com/settings/keys)
        * Public key: `~/.ssh/id_ed25519.pub`
        * Never share your private key anywhere!
    1. Test with `ssh -T git@github.com`

## Getting started with Git
### CLI or GUI?
* Git is usually accessed via the Terminal in a command line interface (CLI). Many prefer using a graphical user interface (GUI) instead, and there are many available.
* [Fork](https://fork.dev/) is the GUI recommended in the UCSC-Hydrogeology group. It is lightweight and operates via your SSH key, so doesn't require any additional setup. There is a free version, but lifetime licenses are also affordable.

### Tutorials and slides
* [HubSpot's Git/GitHub tutorial](https://product.hubspot.com/blog/git-and-github-tutorial-for-beginners) is very good and comes highly recommended. This has you create your own new repository to experiment and learn with, and exposes you to all of the core concepts of collaboration via Git and GitHub.
    * You can work through the tutorial using the command line or Fork, depending on which you want to learn
* [Git's official tutorial](https://git-scm.com/docs/gittutorial) is quite good, and exposes you to a broad range of commands on the CLI that can help better how Git works.
    * This is better using the CLI, many of the topics covered don't translate well to GUI use
    * Note, this tutorial doesn't interact with GitHub at all
* [Really Friendly Git Intro](https://hellowebbooks.com/learn-git/) is a free Zine that provides a good overview. It also assumes a CLI approach, though you can follow along with Fork if you prefer.
* [Git basics slides](https://docs.google.com/presentation/d/1CDegV4cGEJnz6JwGzoCN26UOs8XsWByL-SkAx9VTy0Q/edit?usp=sharing), put together as an introduction and has slides on most important concepts