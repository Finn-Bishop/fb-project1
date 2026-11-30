# Project 1 - Finn Bishop - COMP 484

A simple project with a few basic pages about my favorite animes! Please see below for unique attributes and elements. 

## 🚀 Live Demo

You can view the published website here:
Live website on github pages: https://finn-bishop.github.io/fb-project1/index.html

## Unique Attributes and Elements
Below are my 3 unique elements and 3 unique attributes with the files and line numbers where they're used. Each one also has a comment right above it in the HTML explaining what it is, where it is, and how I'm using it.

## Unique Elements

### ```<code>```
Found on lines `45-53` in `abyss.html` (comment on lines `36-43`). The [code](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/code) element marks its text as computer code and shows it in a monospace font. It's wrapped in `<pre>` so the spacing and line breaks stay exactly as typed. Here it shows the real CSS rule that lays out the character cards on the page. Each part of the rule is wrapped in its own `token-*` span (`token-selector`, `token-property`, `token-value`, `token-comment`) so `cards.css` can colour it like a code editor.
```html
<pre><code><span class="token-comment">/* Cards flow left to right and wrap onto a new row when they run out of space */</span>
<span class="token-selector">.card-container</span> {
<span class="token-property">display</span>: <span class="token-value">flex</span>;
<span class="token-property">flex-wrap</span>: <span class="token-value">wrap</span>;
<span class="token-property">flex-direction</span>: <span class="token-value">row</span>;
<span class="token-property">justify-content</span>: <span class="token-value">center</span>; <span class="token-comment">/* change to flex-start to line the cards up on the left */</span>
<span class="token-property">gap</span>: <span class="token-value">1.5rem</span>;
<span class="token-property">margin-top</span>: <span class="token-value">auto</span>; <span class="token-comment">/* takes up all the spare space above, pushing the cards to the bottom */</span>
}</code></pre>
```

### ```<iframe>```
Found on line `38` in `frieren.html` (comment on lines `30-37`). The [iframe](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe) element embeds a separate web page inside the current one, like a browser within a browser. Here it shows the Frieren Fandom wiki so visitors can browse it without leaving the site.
```html
<iframe class="card-container" src="https://frieren.fandom.com/wiki/Frieren_Wiki" title="Fandom"></iframe>
```

### ```<summary>```
Found on lines `44-47` in `titan.html` (comment on lines `29-43`). The [summary](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/summary) element is the always-visible heading of a `<details>` box. Clicking it opens or closes the rest of the box, and the `open` attribute makes it start expanded. In this case it holds a basic (and also funny) summary of the plot of AoT.
```html
<details class="summary-box" open>
    <summary autofocus>Attack on Titan using the &lt;summary&gt; element</summary>
    <p>A bunch of giant people called "titans" are wandering around eating people! How the hell are the main characters supposed to fight them? Tldr: they strapped a bunch of giant knives and cables on themselves to hit them and hopefully not get eaten :D</p>
</details>
```

## Unique Attributes

### ```content```
Found on line `14` in `index.html` (comment on lines `6-13`). The [content](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta#content) attribute holds the value of a `<meta>` tag. It only does something when it's paired with a `name` (or `http-equiv`) attribute that says what kind of metadata it is. Here it's paired with `name="description"` to give the site a short description, which search engines show under the page title in their results.
```html
<meta name="description" content="Some really cool ass anime!">
```

### ```autofocus```
Found on line `45` in `titan.html` (comment on lines `36-42`). The [autofocus](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/autofocus) attribute tells the browser to move keyboard focus to an element as soon as the page loads. It only works on elements that can take focus, like links, buttons and `<summary>`. Here it's on the `<summary>` of the plot box, so keyboard users can press Enter or Space right away to collapse or expand the summary without tabbing to it first.
```html
<summary autofocus>Attack on Titan using the &lt;summary&gt; element</summary>
```

### ```referrerpolicy```
Found on lines `57` and `64` in `frieren.html` (comment on lines `47-54`). The [referrerpolicy](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img#referrerpolicy) attribute controls how much of the current page's address the browser sends (in the `Referer` header) when it loads a resource from another website. The Fern and Stark images are loaded from Google's servers, and `no-referrer` stops the browser from telling Google which page is showing them.
```html
<img class="card-image" src="https://encrypted-tbn0.gstatic.com/images?q=..." alt="Fern" referrerpolicy="no-referrer">
```
