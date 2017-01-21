# Getting Started

Book files are XML documents. At the root is the 'book' tag. This tag has two optional attributes: 'title', for the name shown in the item tooltip, and 'cover', for the resource location of a cover texture.

```xml
<book title="Demo">
  ...
</book>
```

## Chapters and Pages

Books are split into chapters. At least one chapter must be present. Chapters have an optional 'id' attribute for use in links.

Chapters are split into pages. Pages can also have an 'id' attribute.

```xml
<chapter id="ch1">
  <page>
    ...
  </page>
  ...
</chapter>
```

## Paragraphs and titles

Inside pages there can be text, alongside other page elements. The primary way of adding text is through paragraph elements 'p'.

```xml
<p>Text</p>
```

(TODO: Insert image showing result of example)

There's many reasons to want different colors and alignments. This can be accomplished with the 'color' and 'align' attributes.

```xml
<p color="#606060" align="center">Centered Gray Text</p>
```

(TODO: Insert image showing result of example)

You can also customize the text appearance, using the 'bold', 'italics', and 'underline' attributes

```xml
<p bold="true" italics="true">Formatted Text</p>
```

(TODO: Insert image showing result of example)

Sometimes, you need indented text, or you want to change the separation between successive paragraphs, for this, you have 'indent' and 'space', respectively.

```xml
<p indent="20" space="20">Indented spaced text</p>
<p>Text After</p>
```

(TODO: Insert image showing result of example)

Finally, to avoid writing so many formatting codes. Section titles can be shortened with the 'title' tag, which has different default formattings.

```xml
<title>Title Here</title>
```

(TODO: Insert image showing result of example)

## Images and Links

Image tags let you draw a piece of an image. The 'x', 'y', 'w', 'h' attributes define the location and size to draw.

The location to draw from the texture is taken from the 'tx' and 'ty' attributes, if not zero. If the image size is not exactly 256x256, you will have to specify the total size of the texture in 'tw' and 'th' attributes.

Image tags are relative to the current vertical offset, but they do not increment the vertical offset.

```xml
<image src="minecraft:items/coal" tw="16" th="16" />
```

(TODO: Insert image showing result of example)

## Item Stacks

Stack tags let you show an item stack in the book. The stack will show the icon and count, and if hovered, the tooltip.

Like images, stack tags are relative to the current vertical offset, but they do not increment the vertical offset.

```xml
<stack item="minecraft:coal" meta="0" count="2" />
```

(TODO: Insert image showing result of example)
