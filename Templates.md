# Templates ##

Sometimes it takes more than CSS to achieve a certain layout and style for your slide. For example, suppose you want a two column layout and a red horizontal rule after the title. Here is how you can do it using templates.

### Define Template ###

A template is just a mustache partial that can use any elements returned by the slidify parser. The template for this particular layout would be

```
<article class="{{ classes }}" id="{{ id }}">
  {{{ header }}}
  <hr noshade size=4 color='red'>  
  {{{ content }}}  
  <div class='left' style='float:left;width:48%'>
   {{{ left }}}
  </div>    
  <div class='right' style='float:right;width:48%'>
   {{{ right }}}
  </div>
</article>
```
 

### Write Slide ###

The `header` and `content` elements in the template are automatically included in the results of the parser. However, the elements `left` and `right` are blocks that need to be specified explicitly in your slide. You can define any portion of your slide as a named block by using `***` followed by the block name as shown below.

```
### Two Column Layout   
This slide has two columns
    
*** left
    
- point 1
- point 2
- point 3
    
*** right

- point 1
- point 2
- point 3
```

## More Uses 

Templates can be used to simplify slide design considerably by recognizing standard layouts. For example, it is easy to provide templates for the six slide types that Google Docs provides.

* title-only
* title-and-body
* title-and-two-cols
* title
* caption
* blank

The possibilities are endless. For example, if you are teaching a class on statistics, you will have slides that follow a specific pattern like 

1. Start with the definition
2. Explain its meaning
2. Provide an example

It is easy to encode such design patterns within a `slidify` template, which makes it easy to write complex slides in no time.

## Template Inheritance

Slidify templates allow template inheritance. Let us take a simpler example to illustrate the idea. Suppose, you want to add a footer to all slides including a logo. You have two options.

Option 1 would be to rewrite the entire slide template, adding the footer after `{{{ content }}}`.

```
<article class = "{{classes}}" id = "{{id}}">
  {{{ header }}}
  {{{ content }}}
  <footer class = 'logo'>
    <img src = 'path/to/logo'></img>
  </footer>
</article>
```

There are two reasons this is not efficient. One, it is unnecessary repetition of code. Two, when the default template is modified, you need to manually propagate the changes to ensure templates are in sync. This is where template inheritance comes to play. 

Note that what you are doing is essentially, replacing the `{{{ content }}}` portion of the slide template by `{{{ content }}}` + footer. The modified template using inheritance is shown below. The YAML front matter indicates that this template inherits from `slide`. The body of the template is used to replace `{{{ content }}}` in the parent template, thereby achieving what we wanted.

```
---
layout: slide
---
{{{ content }}}
<footer class = 'logo'>
  <img src = 'path/to/logo'></img>
</footer>
```

## Templates with Parameters

Slidify templates can accept parameters which expands its power. Let us return to the case of two column layouts. Often times, we would like to tweak with the width parameter of the two columns. We can achieve this by rewriting our two column template using parameters, and then passing them on using slide level metadata. Here are the steps

1. Write Template

```
---
layout: slide
---
{{{ content }}}  
<div class='left' style='float:left;width:{{{ w1 }}}'>
 {{{ left }}}
</div>    
<div class='right' style='float:right;width:{{{ w2 }}}'>
 {{{ right }}}
</div>
```

2. Write Slide

```
--- &twocol w1:40% w2:60%
### Two Column Layout   
This slide has two columns
    
*** left
    
- point 1
- point 2
- point 3
    
*** right

- point 1
- point 2
- point 3
```