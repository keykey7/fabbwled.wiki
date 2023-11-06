## Example

Section 8:

```json
{
  "id" : {
    "bookId" : 1,
    "sectionId" : 8
  },
  "ticks" : {
    "total" : 0,
    "ticked" : 0
  },
  "body" : {
    "style" : "NONE",
    "children" : [ {
      "style" : "NONE",
      "text" : "You step through the archway. Immediately the symbols on the stone begin to glow with red-hot energy; your hair stands on end and your body tingles. A crackling nimbus 
of blue-whiteforce engulfs you, the sky darkens and thunder and lightning crash and leap across the heavens.  \nSuddenly, your vision fades, and everything goes black. When your sight 
returns, you find yourself at the gates of a large city, set on an ochre-coloured river.  \nA vile stink of brimstone permeates the air. \nYou wrinkle your face up in disgust and gag involuntarily. ‘Welcome to Yellowport!’ says a passing merchant.\n",
      "type" : "SIMPLE"
    }, {
      "clickId" : 0,
      "child" : {
        "style" : "NONE",
        "children" : [ {
          "style" : "NONE",
          "text" : "turn to ",
          "type" : "SIMPLE"
        }, {
          "style" : "SECTION",
          "text" : "10",
          "type" : "SIMPLE"
        } ],
        "type" : "CONTAINER"
      },
      "type" : "CLICKABLE"
    } ],
    "type" : "CONTAINER"
  }
}

```

A section contains a `body` property, which is the body to render. It is a bit like HTML, describing how to render the page.

It is bunch of nested objects. Every object has a `type` and properties. There are the following ones:

### SIMPLE

Simple nodes contain `text` to display and a `style`. The style makes it so that the text can be formatted specially. Styles are `NONE`, `SECTION`, `ITEM`, `ABILITY`, `TICKBOX`. `SECTION` and `ITEM` should be **bold**. They still just contain the text. The text of `ABILITY` should be written in UPPERCASE. `TICKBOX` is weird and you should just throw an exception for now.

### CLICKABLE

Clickable nodes can be clicked, they are basically like anchor tags: `<a></a>`. They can contain arbitrary more nested nodes in `child`. The integer `clickId` describes which integer should be sent to the backend when the user clicks on the value.

### CONTAINER

A container is like a `SIMPLE`, but instead of just having text it has `children`. It also has a `style` which behaves like in `SIMPLE`.

## In short

`SIMPLE` is a `<p>`

`CLICKABLE` is a `<a>`

`CONTAINER` is a `<div>`

You probably don't want to render them to exactly these tags, but think of them like this. Render them as what looks best.