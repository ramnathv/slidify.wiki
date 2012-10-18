NOTE. This hack works only with version 0.3.0 and above. These have not been pushed to the github repo as yet.

A simple way to hack `RStudio` to get a one-click interface to Slidify using the `Knit HTML` button, is to add these lines to the `.Rprofile` file in your slide directory. 

```R
options(rstudio.markdownToHTML = 
  function(inputFile, outputFile) {
    require(slidify)
    slidify(inputFile, outputFile, knit_deck = F) 
  }
)
```

This tells RStudio to use Slidify as the rendering function for your Rmd file. We set `knit_deck` to FALSE, since the `Knit HTML` button first **knits** the file before passing it on to the rendering function. For more details, please refer to this RStudio article on [custom rendering]
(http://rstudio.org/docs/authoring/markdown_custom_rendering)

**Warning:** This alters the behavior of the `Knit HTML` button as a result of which, you will not be able to convert regular Rmd files in the slide directory to HTML using the button.

Note. The slide deck does not preview in RStudio's HTML preview. The solution is to open the html file in your browser and refresh it after slidifying it. There is an alternate solution that automates the entire process using `make` and `watch`. I will document it later.