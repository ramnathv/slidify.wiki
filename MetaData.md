I need to come up with a more consistent set of names for slide and deck level metadata

**Slide**

```
title    title without markup
header   title with markup
level    title header level
content  body 
html     content + header
num      number
id       id
class    class
rendered rendered slide
```

**Deck**

```
file      file name with extension .Rmd
filename  file name without extension
link      file name with extension .html
raw       file contents in Rmd
date
```

***Notes***

1. I should think of changing the variable `url` since it prevents me from defining `post.url` which is naturally expected to resolve to the url of the post. Potential replacement candidates are `urls` or `paths`.