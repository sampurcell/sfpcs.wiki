# Basic Markdown

The contents of each section of this document are accompanied by a code block with the corresponding raw Markdown so you can compare it side by side with what is rendered.

That should give you some insight into how it works.

## Headers

# h1 Header
`# h1 Header`

## h2 Header
`## h2 Header`

### h3 Header
`### h3 Header`

#### h4 Header
`#### h4 header`

##### h5 header
`##### h5 header`

You can get fancy and add underlines to `h1`'s and `h2`'s if you want:

Fancy h1 header!
================

```
Fancy h1 header!
===============
```


Fancy h2 header!
------

```
Fancy h2 header!
------
```


## Font Styles

*Italicize text with single asterisks* 

`*Italicize text with single asterisks*`


**Bold text with double asterisks**

`**Bold text with double asterisks**`


**Bold and _italicize_ text with underscore**

`**Bold and _italicize_ text with underscore**`


_Italicize and **Bold** text similarly_

`_Italicize and **Bold** text similarly_`


Lastly, add a strikethrough style to text with ~Haramb~ tildes.

`Lastly, add a strikethrough style to text with ~Haramb~ tildes.`



## Lists

There are:

* bulleted lists
* using asterisks

You can also create:

1. Numbered lists like this
2. Nested numbered lists
    1. are also possible
    1. actual number doesn't matter
    3. Just make sure it has
    2. four leading whitespaces before the number
4. and bulleted nested lists
    * can be created like this
    * putting four leading whitespaces before the asterisk

    Finally, if you add a blank line then four leading whitespace characters on the line after, it will create an indented paragraph.
5. This lets you get back to your list

    To create a line break in the same `<p>` tag, add two trailing whitespace characters.  
    (You can't see them on the line above but they are there)

    Two line breaks will create a new paragraph block.
    Just hitting enter with no whitespaces will continue on the same line.

Removing any leading whitespace characters will let you break out of the indented paragraph text.

This let you:

1. Start another list at one

```
There are:

* bulleted lists
* using asterisks

You can also create:

1. Numbered lists like this
2. Nested numbered lists
    1. are also possible
    1. actual number doesn't matter
    3. Just make sure it has
    2. four leading whitespaces before the number
4. and bulleted nested lists
    * can be created like this
    * putting four leading whitespaces before the asterisk

    Finally, if you add a blank line then four leading whitespace characters on the line after, it will create an indented paragraph.
5. This lets you get back to your list

    To create a line break in the same `<p>` tag, add two trailing whitespace characters.  
    (You can't see them on the line above but they are there)

    Two line breaks will create a new paragraph block.
    Just hitting enter with no whitespaces will continue on the same line.

Removing any leading whitespace characters will let you break out of the indented paragraph text.

This let you:

1. Start another list at one
```


## Links and Anchors

Create a link with a title to an absolute path like [google](https://www.google.com "Google's Homepage").

```
Create a link with a title to an absolute path like [google](https://www.google.com "Google's Homepage").
```


Create a link to a relative path in the document like the [Headers section](#Headers)

```
Create a link to a relative path in the document like the [Headers section](#Headers)
```


Create a link to a [relative file in this repository](../blob/master/README.md)

```
Create a link to a [relative file in this repository](../blob/master/README.md)
```


For other links, if you include the protocol (e.g. https://) when you write https://google.com, it will get converted to a link.

```
For other links, if you include the protocol (e.g. https://) when you write https://google.com, it will get converted to a link.
```


## Syntax

### Code syntax

`Single quotes` create `inline` code

```
`Single quotes` create `inline` code
```


Note: You can escape a single `` character by adding an extra backtick. You can also put it inside a code block.

```
Note: You can escape a single `` character by adding an extra backtick. You can also put it inside a code block.
```

Code blocks are created with three backtick characters.

```
I want to show some quick <span>HTML</span> stuff and don't care about syntax highlighting.
```

You can get syntax highlighting by adding the name of the language after the 3 backticks.

```javascript
const doSomething = ({ exampleObject }) => {
  const { exampleProp, anotherProp } = exampleObject;

  let result = { data: {} };

  try {
    result = await exampleProp.callMethod(anotherProp);
  } catch (e) {
    console.log(e.toString());
  }

  return result;
}
```

``````
Code blocks are created with three backtick characters.

```
I want to show some quick <span>HTML</span> stuff and don't care about syntax highlighting.
```

You can get syntax highlighting by adding the name of the language after the 3 backticks.

```javascript
const doSomething = ({ exampleObject }) => {
  const { exampleProp, anotherProp } = exampleObject;

  let result = { data: {} };

  try {
    result = await exampleProp.callMethod(anotherProp);
  } catch (e) {
    console.log(e.toString());
  }

  return result;
}
```
``````

### Horizontal Lines

Use 3 or more dashes

---

or 3 or more stars 

***

surrounded by a linebreak to get a horizontal line by itself.

```
Use 3 or more dashes

---

or 3 or more stars 

***

surrounded by a linebreak to get a horizontal line by itself.
```


### Blockquotes

> Blockquotes are great.

for switching from plain text to

> quoted text from emails, messages or other references. They can be really long and will wrap automatically, and like most markdown syntax, can include `inline`, **bold** or *italicized* text, 

```
> Blockquotes are great.

for switching from plain text to

> quoted text from emails, messages or other references. They can be really long and will wrap automatically, and like most markdown syntax, can include `inline`, **bold** or *italicized* text, 
```



## Images

You can include an image too, similar to how you include a URL link, just add a `!` in front. The text passed to the Markdown has a slightly different meaning.

![Alt text, image can't display!](https://render.bitstrips.com/v2/cpanel/518759c6-a211-42e9-bc02-67ae9e74ebcd-68aa4d21-d563-4ea8-b1d9-28b6c536f8e8-v1.png?transparent=1&palette=1&width=246 "And some title text when hovering")

```
You can include an image too, similar to how you include a URL link, just add a `!` in front. The text passed to the Markdown has a slightly different meaning.

![Alt text, image can't display!](https://render.bitstrips.com/v2/cpanel/518759c6-a211-42e9-bc02-67ae9e74ebcd-68aa4d21-d563-4ea8-b1d9-28b6c536f8e8-v1.png?transparent=1&palette=1&width=246 "And some title text when hovering")
```



## Tables

| This is how to create | a          | table header   |  in               | markdown           |
|:----------------------|------------|---------------:|:-----------------:|--------------------|
|      3 or more        | horizontal |  `-` hyphens   | create            | a header row above |
|         Text          | in columns | can be aligned |              with |colons              |
|      Left Colon       |  no colon  |   right colon  | or both           | are the options    |
|          and          |  **bold**  |   *italicize*  | and `inline code` | are available      |
|code|can|be|sloppy|too|
and|not|include|the outer|pipes
|but      |come |out |looking|the same|

```
| This is how to create | a          | table header   |  in               | markdown           |
|:----------------------|------------|---------------:|:-----------------:|--------------------|
|      3 or more        | horizontal |  `-` hyphens   | create            | a header row above |
|         Text          | in columns | can be aligned |              with |colons              |
|      Left Colon       |  no colon  |   right colon  | or both           | are the options    |
|          and          |  **bold**  |   *italicize*  | and `inline code` | are available      |
|code|can|be|sloppy|too|
and|not|include|the outer|pipes
|but   it       |comes |out |looking|the same|
```



## HTML

Markdown generally gets converted to HTML at some point.
So it makes sense that you can include raw HTML in a Markdown document and it will get rendered.

Reason that's cool:

<ol>
  <li>You can do things</li>
    <ol>
      <li>like make ordered lists</li>
      <li>or even better stuff!</li>
    </ol>
  <li>But be careful with HTML</li>
  <li>Its sometimes gets change a when the Markdown gets rendered.</li>
</ol>

```
Markdown generally gets converted to HTML at some point.
So it makes sense that you can include raw HTML in a Markdown document and it will get rendered.

Reason that's cool:

<ol>
  <li>You can do things</li>
    <ol>
      <li>like make ordered lists</li>
      <li>or even better stuff!</li>
    </ol>
  <li>But be careful with HTML</li>
  <li>Its sometimes gets change a when the Markdown gets rendered.</li>
</ol>
```


