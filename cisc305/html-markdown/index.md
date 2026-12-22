---
layout: cisc305
title: "Module 5: One document, two formats (HTML and Markdown)"
---

## About this module

- Prerequisites: Module 1 (Your journal and working online) and Module 2 (How the web works)
- You should already be able to create and share a Google Doc, and know that a browser asks a server for a page.
- After this module, you will be able to:
  - explain why a document's structure matters, and show it with heading styles and lists
  - tell what a piece of text is apart from how it looks
  - explain what markup is
  - recognize headings and lists in HTML and in Markdown
  - say when each format is useful

## Structure comes first

Suppose you are explaining to a friend how to grow tomatoes. You could say everything you know in the order it comes to mind. Or you could first decide on the main parts: choosing a spot, planting, watering. Then you decide what belongs under each part.

That second approach gives your document a **structure**. An outline is simply that structure written down:

- Growing tomatoes
  - Choosing a spot
  - Watering
    - In hot weather

Structure helps you as the writer. It shows what is missing, what is repeated, and what is in the wrong place. It also helps your readers, who can see the whole and go straight to the part they need.

You do not need a perfect outline before you write. Many people write first and organize later. What matters is that the finished document has parts, and that a reader can tell what they are.

> **Check yourself.** Where in this outline would you put "How often to water"? What about "Common pests"?

## Telling software about the structure

When you look at a printed page, a bigger, darker line tells you that a new part is starting. Software does not draw that conclusion reliably. If you make a line large and bold, a program knows only that it is large and bold.

To make the line a **heading**, you have to say so. In Google Docs, you choose a style, such as Heading 1 or Heading 2. The number is the heading's **level**, and it matches the levels of your outline:

| Outline | Style |
|---|---|
| Growing tomatoes | Heading 1 |
| Watering | Heading 2 |
| In hot weather | Heading 3 |

Lists work the same way. Use the list button, and software knows that the items belong together.

Now software can use your outline too. Google Docs can show it beside your document, so you can jump to any part. A **screen reader**, which reads the screen aloud for people who cannot see it, can move from heading to heading.

## What it is, not how it looks

When you choose Heading 2, you are saying what the line **is**. You are not saying how it should **look**. Its size, color and font are decided separately.

Keeping these two apart is called separating **content from presentation**, and it saves work. Suppose a document has twenty section headings, and you want them all to be blue. If you colored each one by hand, you have twenty changes to make, and you may miss one. If they are all Heading 2, you change the style once.

The same content can also be presented in different ways: large on a phone, in columns on a wide screen, or read aloud. The words and structure stay the same.

> **Check yourself.** A classmate made every section title bold and size 20, but used no heading styles. Name one thing that will be harder for the classmate, and one that will be harder for a reader.

## Markup: writing the structure down

A plain text file holds only characters. It has no buttons or styles. So how can it record that a line is a heading?

The answer is to add more characters that describe the text. These added marks are called **markup**.

There are many kinds of markup. This module looks at two.

## HTML: the markup of web pages

When a browser asks a server for a web page, what comes back is usually text marked up in **HTML**, which stands for HyperText Markup Language.

HTML puts a **tag** before and after a piece of text:

```html
<h2>Watering</h2>
```

- `<h2>` is the opening tag. It says "a level 2 heading starts here."
- `</h2>` is the closing tag. The slash means "it ends here."
- The two tags and the text between them make one **element**.

The browser uses the tags to decide how to show the text. It does not show the tags themselves.

One element can hold others. In a bulleted list, `ul` is the whole list, and each `li` is one item:

```html
<ul>
  <li>Water in the morning.</li>
  <li>Keep the leaves dry.</li>
</ul>
```

You do not need to memorize these. For now, it is enough to recognize an opening tag, a closing tag and what lies between them.

## Markdown: a lighter markup

**Markdown** records the same kind of structure with fewer marks. It was designed so that people could read and type it easily.

```markdown
## Watering

* Water in the morning.
* Keep the leaves dry.
```

- One `#` marks a level 1 heading, two mark level 2, and so on.
- A `*` or `-` at the start of a line marks a list item.
- Two asterisks on each side make text bold: `**important**`.

## Two formats, two jobs

Here is the same heading both ways:

| | HTML | Markdown |
|---|---|---|
| Level 2 heading | `<h2>Watering</h2>` | `## Watering` |
| List item | `<li>Keep the leaves dry.</li>` | `* Keep the leaves dry.` |

Neither format is simply better.

- **HTML is what web browsers display.** It can also describe many things that basic Markdown cannot, such as forms and detailed page layout.
- **Markdown is quicker to read and type.** It suits notes, simple documents and messages.

Markdown is also the one you are more likely to meet when you use AI chat tools. Many of them write their answers in Markdown, and the app then turns the marks into headings and lists on your screen. If you ever see stray `#` or `**` in an AI answer, you are looking at Markdown that was not converted. You can type Markdown in your own requests too, which helps keep a long request organized.

> **Check yourself.** You copy an answer from an AI chat into an email, and it arrives full of `**` marks. What happened?

## Summary

- An outline is the structure of a document. It helps the writer, the reader and software.
- Structure says what each part is. How it looks is a separate decision.
- Markup records structure in plain text.
- HTML uses opening and closing tags, and browsers display it.
- Markdown uses a few symbols, and is common in AI chats.

Next, do the [activities](activity.md), where you will see your own document in both formats.

## Going deeper: the long block at the top (optional)

A web page downloaded from Google Docs starts with a long block between `<style>` and `</style>`. It is written in another language, **CSS** (Cascading Style Sheets), which describes appearance: fonts, colors, sizes and spacing.

A short example:

```css
.c0 { font-weight: 700 }
```

This says that anything labeled `c0` is shown in bold. Later in the file, a piece of text can carry that label: `<span class="c0">important</span>`. The browser puts the two together.

This is the separation of content from presentation again. The page says which text carries the label `c0`, and the CSS says what `c0` looks like. Change that one line of CSS, and every piece of text with the label changes at once.
