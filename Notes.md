### Activating highlight package for syntax highlighting

```
use_highlight <- function(){
  opts_knit$set(use.highlight = TRUE)
  opts_knit$set(out.format = 'html')
  opts_chunk$set(highlight = TRUE)
  render_html()
}
```
