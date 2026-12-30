---
layout: cisc305
title: "Module 2: How the web works"
---

## About this module

- Prerequisites: [Module 1](../working-online/index.md) (your journal and cloud documents)
- After this module, you will be able to:
  - explain what happens when you open a web page
  - find the part of a web address that says whose site it is
  - say what HTTPS does and does not promise
  - check what your browser and its extensions are allowed to do

A page asks you to sign in. It has the right name, logo and colors. How could you find out that it is a fake? Think about it for a minute before you continue.

Anyone can copy a logo. The address in your browser is much harder to fake, if you know how to read it. This module shows you how.

## The Internet and the web

People often use the two words for the same thing, but they are different.

The **Internet** is a worldwide network that connects computers, phones and other devices. It is like a system of roads.

The **web** is one of the services that use those roads: pages and sites that you open in a browser. Email, video calls and online games travel on the same roads, and they do not have to be part of the web.

## What happens when you open a page

One site will not open, but others do. Where is the problem: your device, your connection or the site? Decide before you continue.

It helps to know what happens when you open a page. Your browser is a **client**, which means that it asks for things. A **server** is a computer whose job is to answer. When you tap a link:

1. Your browser sends a request to a server: "Please send me this page."
2. The server sends the page back.
3. Your browser draws it on your screen.

The pages you see are not sitting inside your browser. They come from somebody else's computer, each time you ask. (Your browser may keep a copy for a while, to save time.)

So if other sites open, your device and your connection are working, and the trouble is probably with that one site. If nothing opens, the trouble is probably with your own connection.

> **Check yourself.** Your cloud document opens on two devices. Where is the copy that both of them show?

## Whose site is it?

A message sends you to this address. Is it your college's site? Decide before you continue.

`https://losrios.edu.student-login.example/arc`

To find out, you need to read the address, which is also called a **URL**. Here is a real one:

`https://arc.losrios.edu/admissions/academic-calendar-and-deadlines`

- `https` says how the browser and server will talk. HTTP is the set of rules they follow, and HTTPS is the protected version.
- `arc.losrios.edu` says which site. This is the **domain name**.
- The rest says which page on that site.

The domain name is the part to check. Here is how to read it:

1. Find the first `/`, `?` or `#` after `https://`. Ignore it and everything after it.
2. Look at the **end** of what is left. Dots separate the parts. The last two parts usually tell you who owns the site.

So `arc.losrios.edu` belongs to `losrios.edu`. What comes before that, such as `arc`, is chosen by the owner.

Now look at the address in the message again. It starts with a familiar name, but the last two parts are `student-login.example`. (`.example` is an ending, like `.com`, that is kept for made-up addresses.) It is not your college's site. Anyone who owns that name can put whatever they like in front of it.

(In some countries, the ending itself has two parts, as in `bbc.co.uk`. Then look at the last three.)

> **Check yourself.** Who owns `https://docs.google.com/document/create`? Decide before you continue.

Google does. But anyone can make a document or a form there, as you did in Module 1. On a site like that, the address tells you who runs the site, not who made the page.

## What HTTPS promises

You sign in to a site on the free Wi-Fi in a cafe. Could someone nearby read your password? Decide before you continue.

Not by listening in, if the address starts with `https`. The connection between your browser and that site is then **encrypted**. That means it is scrambled, so that others along the way cannot read what you send or change what comes back. Browsers usually warn you with words like "Not secure" when `https` is missing. If everything is normal, your browser may hide `https://`. Click or tap the address to see all of it.

HTTPS does **not** promise that the site is honest. A thief can have a private phone line too. HTTPS protects your conversation with the site at that domain. It is still up to you to check whose domain it is.

## Your browser works for you

Your browser remembers things, such as the pages you visited and the sites where you are signed in. It can also let a site use your location, camera or microphone, if you say yes. You can look at these choices, and change them, in the browser's settings.

An **extension** is a small program that you add to a browser, for example to block ads or check spelling. To check your spelling on every page, what must an extension be able to see? Decide before you continue.

Everything you type there. Some extensions can read every page you open. Install only the ones you need, from makers you have a reason to trust, and remove those you no longer use.

## Summary

- The web is one service that runs on the Internet.
- A client, such as your browser, asks. A server answers.
- Read the end of the domain name to see whose site it is.
- HTTPS protects the connection. It does not vouch for the site.
- You decide what your browser and its extensions may do.

Next, do the [activities](activity.md).

## Going deeper: how a name finds a server (optional)

Computers on the Internet find each other by number, not by name. These numbers are called IP addresses. The **Domain Name System**, or DNS, works like a contact list: your device asks it for the number that goes with a name, then uses that number to reach the server. This usually takes a small fraction of a second, so you never notice it.
