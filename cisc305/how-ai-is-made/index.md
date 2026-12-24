---
layout: cisc305
title: "Module 6: How AI systems are made"
---

## About this module

- Prerequisites: [Module 3](../staying-safe/index.md) (your digital footprint) and [Module 4](../searching-and-judging/index.md) (how a search engine ranks pages, and bias)
- After this module, you will be able to:
  - say what people mean by "AI", and give examples
  - tell a program that follows written rules from one that learned from examples
  - explain how a model is trained, and why its examples matter
  - say what a neural network is, in your own words

There is no math to do here, and nothing to install. In the activities, you will teach a small model yourself.

## What counts as AI

**Artificial intelligence (AI)** is a loose name for computer systems that do things we usually think of as needing human judgment, such as recognizing a face, recommending a song or answering a question.

You probably use several every day:

- the filter that keeps junk out of your email
- the search engine that ranks your results
- the captions on a video
- a chatbot, such as Gemini

There is no sharp line between AI and other software, and the name also sells products. When someone says that a product "uses AI", a better question is: **how does it decide?**

> **Check yourself.** A calculator is faster than any person. Most people do not call it AI. Why not?

## Two ways to make a computer decide

Suppose that you want a computer to spot junk email.

**Write the rules.** A person thinks of rules, such as "if the message says *you won a prize*, it is junk". The computer follows them exactly. You can read the rules and see why it decided something. But the people who send junk soon write "you w0n", and someone has to write another rule.

**Learn from examples.** A person collects thousands of messages, and marks each one as junk or not junk. A program looks for patterns that separate the two groups. Nobody writes the rules, and often nobody can fully say what the patterns are.

The second way is called **machine learning**. It works well when people know the answer when they see it, but cannot write down how they know. Try to write rules for telling a cat from a small dog in a photo!

| | Written rules | Learned patterns |
|---|---|---|
| Comes from | People who write down each step | Examples that people chose |
| Good for | Taxes, prices, passwords | Photos, speech, language |
| When it is wrong | Find the rule and fix it | Give it better examples, and let it learn again |

Most of what is called AI today is the second kind. Many products mix both.

> **Check yourself.** A website refuses a password with fewer than 12 characters. Is that a written rule or a learned pattern?

## Training data: what it learns from

The examples are called **training data**. A small project may use a few hundred. A chatbot learns from a huge amount of text. Google says that the models behind Gemini learned from [publicly available sources](https://gemini.google/overview/), and also from people who rated its answers.

That may include things that people like you put online. It is one more place where a digital footprint can end up.

A model knows only its examples. Two questions tell you a lot about it:

- **What is missing?** In 2021, researchers looked at [free collections of skin photos](https://www.sciencedaily.com/releases/2021/11/211109193256.htm) that can be used to teach AI to spot skin cancer. Of the 2,436 photos that gave a skin color, only 11 showed brown or black skin. A model taught with those photos could miss cancer in people who are not in them.
- **Who decided?** People chose the examples, and people marked the right answers. If they lean to one side, so does the model. This is the bias that you met in Module 4, copied into a machine.

More data does not fix this by itself. A million photos of the same kind still show only one kind.

> **Check yourself.** A model learned to understand speech from radio announcers. Who might it understand badly?

## Training: practice with corrections

The thing that learns is called a **model**. Inside it are numbers that decide how much each clue counts. At first the numbers mean nothing, so the model only guesses. Then it practices:

1. **Guess** the answer for an example.
2. **Compare** the guess with the right answer.
3. **Adjust** the numbers a little, so that the next guess is closer.

Repeat this many, many times. That is **training**. Nobody tells the model what the clues mean. It only gets closer to the answers it was given.

It is a bit like learning to throw a ball into a basket. You throw, see where it landed, and change your next throw. You get better without ever writing down a rule.

### Good at practice, wrong in the world

A model can get every practice example right and still be wrong about something new. So people test it with examples that it has **not** seen.

Here is a real result from the small model that you will use in the activities. It learned from five trick messages and five real ones, and got all ten right. Then it was asked about a new one:

> "Thanks! Your refund is on the way"

It said **real, 94% sure**. You learned in Module 3 to be careful with a message like this. The model was not careful. In its few examples, "thanks", "the" and "way" appeared only in real messages, so those words counted for more than "refund".

Notice two things. The model did not understand the message. And **"94% sure" does not mean that it is right 94% of the time.** It only means that the message looks a lot like one group of its examples.

> **Check yourself.** What examples would you add, to teach it better?

## Neural networks: many small parts

A **neural network** is a kind of model, made of many small units that are connected. Each unit does something simple: it takes in some numbers, counts some more than others, and passes a result on. The units are arranged in layers, and each layer works with what the layer before it found.

In a network that looks at photos, the first layers may react to edges. Later ones may react to shapes such as an ear or a wheel. Nobody planned that. It came out of the training.

The idea was loosely inspired by the brain, but a neural network is not a brain. It is a very large number of simple calculations.

The small model in the activities is like **one** unit. A chatbot is a neural network with billions of numbers to adjust. That is why training one takes so many computers, and why even the people who made it cannot point to the number that caused a wrong answer.

## How we got here

| When | What happened |
|---|---|
| 1955 | A group of scientists used the name "artificial intelligence" when they planned a summer meeting at Dartmouth College. |
| 1950s | At IBM, Arthur Samuel made a [checkers program](https://www.ibm.com/history/early-games) that got better by learning from its own games. He called this "machine learning". |
| 2012 | A neural network called [AlexNet](https://computerhistory.org/blog/chm-releases-alexnet-source-code/) was far better than its rivals at naming what was in photos. The idea was old. What was new was the huge number of examples from the web, and faster computer chips. |
| 2022 | ChatGPT opened to the public, and many people talked with an AI system for the first time. |

You do not need to remember the dates. Notice that the main ideas are about 70 years old, and that people did the choosing, marking and planning at every step.

## Summary

- "AI" is a loose name. Ask how the system decides.
- Some programs follow rules that people wrote. Others learn patterns from examples.
- Training is guess, compare, adjust, repeated many times.
- A model is only as good as its examples. Ask what is missing, and who decided.
- A model can be very sure and wrong.
- A neural network is a model made of many simple connected units.

Next, do the [activities](activity.md). Module 7 looks at AI that writes, such as chatbots, and how to check what it says.

## Going deeper: one step of training (optional)

Here is one adjustment, with small numbers. A model decides whether a message is junk. Each word has a number, called a **weight**. Above zero points to junk, and below zero points to not junk.

| Word | Weight before |
|---|---|
| prize | 0.2 |
| dinner | -0.5 |

The model sees the message "prize dinner", and adds the weights: 0.2 - 0.5 = -0.3. Below zero, so it guesses "not junk". But the message was marked as junk. The total was too low, so the model raises both weights a little, by 0.2:

| Word | Weight after |
|---|---|
| prize | 0.4 |
| dinner | -0.3 |

Now the total is 0.1, which is above zero, and the guess is right. But "dinner" moved too, and that may cause a mistake on another message. This is why training needs many examples and many small steps.
