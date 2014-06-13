I will now show you how you can install Slidify, use it to write a three page slide deck and publish it on Github, all in less than 5 minutes!

#### Step 0: Install Slidify ###

Slidify is not on CRAN as yet and needs to be installed from `github`. You can use Hadley's `devtools` package to accomplish this easily. You will also need to install `slidifyLibraries` which contains external libraries used by Slidify.

```S
library(devtools)
install_github('slidify', 'ramnathv')
install_github('slidifyLibraries', 'ramnathv')
```

#### Step 1: Create Github Repo ###

I am assuming you have `git` installed on your computer and are familiar with how to create a new repo on `github`. Login with your Github account and create an empty new repository. Note that Github will prompt you to add a README file, but just use the defaults so that you have an empty repo.

#### Step 2: Create Deck ###

This step will create a new directory `myrepo`, add the necessary scaffolding, initialize it as a `git` repo, checkout its `gh-pages` branch, add and commit everything, and open `index.Rmd` for you to edit.

```S
author('myrepo')
```

#### Step 3: Edit Deck ###

The first thing to do is to edit the YAML front matter (if you don't know what it is, just replace everything to the right of the `:` in the lines between the `---` right at the top). Edit the deck, making sure to separate your slides by a blank line followed by three dashes `---`. 

### Step 4: Generate Deck ###

This step generates a html slide deck from `index.Rmd`. It is a static file, which means that you can open it in your browser locally and it should display fine.

```S
slidify('index.Rmd')
```

#### Step 5: Publish Deck ###

Now is the magical step of publishing your deck to `github`. I am assuming that your username is USER and the repo you create is REPO. For `publish_deck` to work you need to be able to access `github` using `SSH`. If you are not sure what I am talking about, please refer to this [page](https://help.github.com/articles/generating-ssh-keys) which provides detailed instructions on how to enable `SSH` access.

```S
publish(user = "USER", repo = "REPO")
```