Below is an example of typical YAML content at the head of your Rmd document. 

    ---
    title       : Your Title
    subtitle    : Your Sub Title
    author      : You / Your Company
    job         : 
    framework   : io2012        # {io2012, html5slides, shower, dzslides, ...}
    highlighter : highlight.js  # {highlight.js, prettify, highlight}
    hitheme     : tomorrow      # 
    widgets     : []            # {mathjax, quiz, bootstrap}
    mode        : selfcontained # {standalone, draft}
    ---

* **title**: The title of your presentation, this appears on the first slide and, depending on the framework  chosen, in the title bar of your browser.
* **subtitle**: The subtitle, this appears directly below the title on your first slide
* **author**: Your or your company's name
* **job**: DESCRIPTION_NEEDED
* **framework**: The HTML5 slide framework to use.
* **highlighter**: The highlighter to be used for your syntax
* **hitheme**: The highlighter theme
* **widgets**: Include widgets as necessary, see [[widgets]] for more information
* **mode**: How the document should be prepared. Note, *standalone* uses CDN, so you will require an internet connection to present this as a single file. *selfcontained*, everything in one folder (usually author()), draft DESCRIPTION_NEEDED

### R Code/Message/Warning Suppression
It's not uncommon to suppress code, warnings and messages that R generates for the purpose of presentation. To do so throughout your document, you can set global chunk options for your presentation just after YAML content, as follows: 

    `r opts_chunk$set(echo=FALSE,message=FALSE,comment="")`
