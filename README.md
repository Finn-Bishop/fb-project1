# Project 1 - Finn Bishop - COMP 484

A simple project with a few basic pages about my favorite animes! Please see below for unique attributes and elements. 

## 🚀 Live Demo

You can view the published website here:
Live website on github pages: https://finn-bishop.github.io/fb-project1/index.html

## Unique Attributes and Elements
I've listed each of my 3 unique attributes and elements with their corresponding line numbers. None of these are particularly insightful. They are 'unique' but not espeecially functional. 

### ```<code>```
Found on line `31-45` in `abyss.html`. The [code](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/code) element creates a basic wrapper for HTML code. Each element had to be wrapped in its own `token-property` class for the syntax highlighting. 
```html
<pre><code>
    <span class="token-comment">/* Cards flow left to right and wrap onto a new row when they run out of space */</span>
    <span class="token-selector">.card-container</span> {
    <span class="token-property">display</span>: <span class="token-value">flex</span>;
    <span class="token-property">flex-wrap</span>: <span class="token-value">wrap</span>;
    <span class="token-property">flex-direction</span>: <span class="token-value">row</span>;
    <span class="token-property">justify-content</span>: <span class="token-value">center</span>; <span class="token-comment">/* change to flex-start to line the cards up on the left */</span>
    <span class="token-property">gap</span>: <span class="token-value">1.5rem</span>;
    /* takes up all the spare space above, pushing the cards to the bottom *
    <span class="token-property">margin-top</span>: <span class="token-value">auto</span>; <span class="token-comment"></span>
</code></pre>
```
### ```<iframe>```
The [iframe](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe) Found on line `30` in `frieren.html` just creates a 'browser' within a browser. 
```html
<iframe class="card-container" src="https://frieren.fandom.com/wiki/Frieren_Wiki" title="Fandom"></iframe>
```

### ```<summary>```
The [summary](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/summary) element (found on lines `29-32` of `titan.html`) gives what looks like an annotated summary of your text. In this case, a basic (and also funny) summary of the basic plot for AoT. 
```html
<details class="summary-box" open>
    <summary>Attack on Titan using the &lt;summary&gt; element</summary>
    <p>A bunch of giant people called "titans" are wandering around eating people! How the hell are the main characters supposed to fight them? Tldr: they strapped a bunch of giant knives and cables on themselves to hit them and hopefully not get eaten :D</p>
</details>
```

## Unique Attributes

### ```content```
Found on line `7` in `index.html`. The [content](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta#content) attribute holds the value for a `<meta>` tag. Here it gives a short description of the site.
```html
<meta content="Some really cool ass anime!">
```

### ```autofocus```
Found on line `14` in `index.html` and line `11` in `titan.html`. The [autofocus](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/autofocus) attribute tells the browser to focus that element as soon as the page loads. In this case it's on the logo.
```html
<div class="logo" autofocus>BASED ANIME</div>
```

### ```robots```
Found on line `8` in `index.html`. The [robots](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/robots) value for a `<meta>` tag's `name` attribute gives instructions to search engine crawlers about how to index the page.
```html
<meta name="robots">
```

