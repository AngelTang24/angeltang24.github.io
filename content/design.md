---
title: Design of This Site
categories:
  - Meta
date: 2026-11-24
---
`angeltang24.github.io` is built with [Hugo](https://gohugo.io/) and deployed with GitHub Pages. 

## Typography
Only font used is [Archivo](https://fonts.google.com/specimen/Archivo). Regular text uses Light 300.

```css
h1, h2, h3 { margin: 0.75em 0 0.25em 0; font-stretch: 87.5% }
h1 { font-size: 2em; }
h2 { font-weight: 600; font-size: 1.5em; border-bottom: 2px dotted currentColor; }
h3 { font-weight: 500; font-style: italic; font-size: 1.35em; }
```

Line height is 1.5em. Other than that I didn't tweak much, so typography is still WIP. 

## Colours
The main colour palette was generated [here](https://coolors.co/2e3c4f-a3bbad-c94a3a-f7b32b-f9f9f9). I use Charcoal Blue for body and header text, a lighter tint (80% white) of Ash Grey for blockquotes and [Wall](/note/) posts, Bright Snow for most backgrounds, and Vibrant Coral for links.

The colour palette is also featured in the navigation bar.

```css
:root{
    --charcoal-blue: #2c3e50;
    --ash-grey-light: #edf1ef;
    --ash-grey: #a3bbad;
    --vibrant-coral: #c94a3a;
    --sunflower-gold: #f7b32b;
    --light-grey: #f9f9f9;
}
```

## Other Designs
### Links
Credits to [coryd.dev](https://www.coryd.dev/) for the transition.

```css
a {
    color: var(--vibrant-coral-dark);
    text-decoration: underline 1px var(--vibrant-coral-dark);
    text-underline-offset: 3px; 
    transition: 
        color 0.3s cubic-bezier(.4, 0, .2, 1), 
        text-decoration-color 0.3s cubic-bezier(.4, 0, .2, 1), 
        text-decoration-thickness 0.3s cubic-bezier(.4, 0, .2, 1), 
        text-underline-offset 0.3s cubic-bezier(.4, 0, .2, 1);
    overflow-wrap:break-word; 
}

a:hover {
    color: var(--vibrant-coral);
    text-decoration: underline 2px var(--vibrant-coral);
    text-underline-offset: 5px;
}

a[href^="http"]:has(img)::after {
    content: " ↗\FE0E\00A0 Obtained from";
    display: block;
    font-size: 0.7em;
    text-align: center;
}
```  

### Code 
Syntax highlighting was done by the [`github` style](https://gohugo.io/quick-reference/syntax-highlighting-styles/#github).

### Icons
Icons were obtained at [svgrepo.com](https://www.svgrepo.com/). 

## Inspiration
I scrolled [Ask HN: Most beautiful personal blog UI you have ever seen?](https://news.ycombinator.com/item?id=47302553) for very long to get inspiration. Uninspired me did not produce great work. 

Much thanks to the following web pages:
- [gwern.net](https://gwern.net/): My Header 2 formatting is quite similar; I also took inspiration from his [Site](https://gwern.net/about) page. 
- [coryd.dev](https://www.coryd.dev/)
- [turntrout.com](https://turntrout.com/): His meticulous [design](https://turntrout.com/design) was what inspired me to make a web page of my own, though the attention to detail cannot rival his
- [anhvn.com](https://anhvn.com/): I also consulted [this media logging page](https://www.are.na/anh-vn/channels), which gained me access to a whole load of interesting web pages. 
- [meyerweb.com](https://meyerweb.com/): His sleek design motivated me to consider adding a header image and side nav bar. 
- [xmin.yihui.org](https://xmin.yihui.org/): This theme was consulted. The code block's drop shadow feature was inspired here.
- [ssg.evanchen.cc](https://ssg.evanchen.cc/): The T-shaped layout was inspired here. Also I should learn how to use Git properly. 

# Header 1
## Header 2
### Header 3
This is some regular text[^1]. This is **bold text**. This is *italicised text*.  

> This is a block quote.

This is a code block:
```css
ul { list-style-type: square; }
``` 

[^1]: This is a footnote. 
