Previous:  [[00 Intro]]

Estimated completion time:  35 minutes.

The first chapter in creating this thing from scratch is the boring matter of setting up the repository and getting ready to use it.  

# GitHub
## Repository creation
The project begins by creating the repository on GitHub.  Here I created a mostly empty `readme.md`, which appears nicely formatted when visiting the repo on GitHub's website.

Here I also populated the repo with a `.gitignore`, choosing the C++ template.  More stuff will need to be added later but for now it is fine.

## GitHub and Git
With the repo created, it is almost time to clone it onto my own computer so that I can start committing.  To make this easier, though, I set up SSH keys for my PC so that I don't have to enter in a username and password every time I push changes to GitHub. GitHub's ["Connecting to GitHub with SSH"](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh) article walks through the steps.  SSH is not necessary, but it's nice.  Doing this again fresh, it took me about 25 minutes.

Secondly, I checked my Git configuration to make sure my name, email address, and preferred editor for writing commit messages were all acceptable with the command `git config --list`. For more info see [Git's setup page on the matter](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup).

# Cloning the repo
The repo is cloned using `git clone` and then the SSH or HTTPS location. ([how-to](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository))

Personally I prefer the master branch to be called `master` and not the more politically-correct `main`, so I rename it like so:
```
git branch -m main master
git push -u origin master
git remote set-head origin master
# Now go to github in a browser, 
# open the repo, click settings, branch and change the default branch to master 
git push origin --delete main
```
Courtesy to Haaroon for supplying [this snippet](https://gist.github.com/Haaroon/a81956fc1d40f3f9df5a4203f05f3494).

As far as a branch workflow goes for a project like this, I prefer a `master` branch for important milestones where I can tag things with version numbers, a permanent `dev` branch where new features are merged into and where work is occasionally merged into `master`, and short-lived feature branches that are merged into `dev`.  This in my view is lightweight enough for a personal project but still makes it easier to avoid confusion after rolling back potential code screw-ups.

Next:  [[02 Zero-Feature Release]]