# Templates ##

Sometimes it takes more than CSS to achieve a certain layout and style for your slide. For example, suppose you want a two column layout and a red horizontal rule after the title. Here is how you can do it using templates.

### Define Template ###

A template is just a mustache partial that can use any elements returned by the slidify parser. The template for this particular layout would be

```html
{{{ header }}}
<hr noshade size = 4 color = 'red'>
    
{{{ content }}}
    
<div class='left' style='float:left;width:48%>
 {{{ left }}}
</div
    
<div class='right' style='float:right;width:48%>
 {{{ right }}}
</div>
```    

### Write Slide ###

The `header` and `content` elements in the template are automatically included in the results of the parser. However, the elements `left` and `right` are blocks that need to be specified explicitly in your slide. Here is how you would do it.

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
    
You can define any portion of your slide as a named block by using `***` followed by the block name.

## More Uses 

Templates can be used to simplify slide design considerably by recognizing standard layouts. For example, it is easy to provide templates for the size slide types that Google Docs provides.

* title-only
* title-plus-body
* caption