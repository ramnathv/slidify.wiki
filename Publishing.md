Slidify makes it easy to publish your slide decks online.

### Github Pages

**Initialize Git Repo as gh-pages Branch**

```sh
git init
git commit --allow-empty -m 'Initial Commit'
git checkout -b gh-pages
touch index.Rmd
git add .
git commit -a -m 'create slide directory'
```

**Publish to Github Pages**

```
git remote add github https://github.com/username/repo.git
git add .
git commit -a -m 'push to gh-pages'
git push github gh-pages
```

## Alternate Approach

An alternate approach is to initialize the slide directory as the master branch, generate the slide deck in a different directory, and initializing it as a gh-pages branch.

```
USER := ramnathv
REPO := mydeck

init:
  git init
  git add .
  git commit -a -m 'initial commit'

deck:
  mkdir static 
  cp . static
  
  

deploy:
  cd $(REPO) && \
  git init . && \
  git add . && \
  git commit -m 'update blog'; \
  git push git@github.com:$(USER)/$(REPO) master:gh-pages --force && \
  rm -rf .git && \
  cd ../..
```


