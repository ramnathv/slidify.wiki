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



