<div align="center">

<img src="showcase/icon.png" width="112" alt="The Jarvix icon">

# Jarvix

**A personal assistant that learns from every correction, and learns how to learn better.**

[The question](#the-question) · [Results so far](#results-so-far) · [How it learns](#how-it-learns) · [What comes next](#what-comes-next) · [Try it](#try-the-iphone-app)

</div>

![A diagram in two parts. One lesson: the name Maple is misheard as May pull on Monday, Tuesday and Wednesday, Jarvix asks whether to write it Maple from now on, the answer is Yes, and the name comes out right. Below it, the larger part: it learns how to learn. How many repeats it waits for is not fixed. About a misheard name it learned to ask one meeting sooner, and now it fixes the name without asking. About work that is asked for again it learned to wait one day longer. Each new wait starts only after a Yes, and is watched](showcase/learning.png)

## The question

The first weeks with a new assistant are full of small corrections. *Leave those off my list. That name is spelled differently. I would never write it that way.* A great assistant needs to hear each one once. Most AI needs to hear it again tomorrow.

**Can an AI assistant learn one person's work so well that every correction is needed only once, and get better at learning along the way?**

Jarvix is a research project built to find out. It is a Mac app, first used on one person's real work in March 2026 and in daily use since September. It records and sums up meetings, and turns meetings, mail and chat into one short ranked list each morning. Pressing a line opens the message behind it, right beside the list, and when the work was finished elsewhere, Jarvix offers to close the line. It drafts replies, prepares the next meeting and takes dictation. Each time any of that is corrected, it has something to learn from.

![An animation of one morning on a computer. Three lines come onto the list in Jarvix, most urgent first: fix the login from chat, send the quote from mail, plan the launch from a meeting. The quote is clicked and a reply is ready to check. It is copied, pasted into the mail, and the line is ticked. Then a notice slides in: a question worth asking in the next meeting](showcase/day.gif)

Claude does the reading and writing, and is never trained on any of this. What improves is everything around it: the rules Jarvix works by, and the way it learns them.

This repo holds only the iPhone web app. The rest is private.

## Results so far

In early October, about 1 in 5 lines on the morning list needed a correction. In December, it was about 1 in 20.

![Two charts. The share of the list that gets corrected fell from 1 in 5 lines in October to 1 in 20 in December. After a new rule, the same correction came less often for many rules, no less for a few, and for the rest it is not clear yet](showcase/learned.png)

This is one user, and the app was also changed by hand in that time, so the learning is not the only reason. For many rules it is too early to say. The second chart leaves out rules that cannot be checked and ones that were changed later.

About 30% of the mail its user has sent since October began as one of its drafts.

Along the way, as of December 2026, Jarvix has done this much real work:

![Six figures. 540 meetings transcribed, 310 hours of them. 16,000 messages and notes weighed for the list, 1 in 7 shown. 80 mornings that began with its list. 660 suggestions answered, 3 in 4 with a Yes. 250 of its drafts sent, almost 90% of the words kept. 90,000 words typed by voice](showcase/numbers.png)

## How it learns

One lesson, from the first correction to a rule that holds:

![An animation of one lesson inside the app, in five steps. Corrected: status mail is hidden from the list on Monday, Tuesday and Wednesday. Noticed: Jarvix suggests leaving it off from now on. Tried out: it tries the rule on last week's list, and nothing else would go. Agreed: a press on Yes makes it a rule, with Undo beside it. Watched: Jarvix checks that status mail stays off the list in the days after](showcase/lesson.gif)

A new rule for the list is first tried on last week's list, and starts only after a Yes. Then Jarvix watches whether the same correction still comes up, and suggests a fix if it does. Three mornings is what the list waits for today. That number can move too, as the next part shows.

Most lessons change a rule. What a correction teaches depends on what was meant by it:

| The correction | What Jarvix makes of it |
| --- | --- |
| The same kind of line is hidden again and again | It asks whether to leave that kind off the list |
| A draft is rewritten before it is sent | It suggests a writing rule for the next one |
| A misheard name is fixed | It spells it that way from now on, and that can be put back |
| A document gets a comment | It works out whether that means this document or all of them |
| A line is hidden by mistake and brought back | It learns nothing |

### How it learns how to learn

Ask too soon, and the questions are a bother. Ask too late, and the same mistake keeps coming back. The right number of repeats is different for each kind of lesson, so Jarvix keeps a wait for each one, and learns that too:

![An animation of the learning itself changing, in five steps. Waits: a misheard name comes up in several meetings before Jarvix asks about it. Tries sooner: for the next name it asks one meeting earlier, and the answer is Yes. Suggests: it offers to ask one meeting sooner from now on, after trying that on past answers. Agreed: a press on Yes, with Undo beside it. Asks sooner: the next name needs one meeting less, and if that stops helping, Jarvix offers to go back](showcase/wait.gif)

What came of asking has moved these waits both ways:

| What it waits for | What it learned about waiting |
| --- | --- |
| A misheard name | Ask sooner: every early question got a Yes. It now fixes most without asking, and each fix can be put back |
| The same work asked for again and again | Wait longer before suggesting a shortcut |
| A note in its memory that nobody confirmed | Keep it longer: some that were dropped came back |

A new wait is treated like any other lesson: tried on past answers, agreed, then watched. One change to its own learning did not help, so Jarvix offered to undo it. It cannot change how it is judged, so it cannot make itself look better than it is.

![Three layers. How it learns sits on top and changes with the Yes and No answers. What it learned is in the middle and changes with corrections. What it does is at the bottom: the morning list, drafts and meeting summaries](showcase/layers.png)

This is a small version of an idea called recursive self improvement (RSI): a system that also improves the way it improves. It never changes its own code.

## What comes next

Jarvix is still being built. This is where it is going:

### It will read and write more like its user

Today, Jarvix learns about writing from the drafts that are rewritten before they are sent, and from longer messages its user writes alone. Next, it will learn from everyday reading and short replies too: which messages are opened first, which part of a long one matters, how short an answer is, and how the tone changes from a teammate to a customer. Step by step, it will read and write closer to the way its user does. The aim is a list that points at the right line, and a draft that needs no editing.

![An animation on a computer screen. In Slack, a message of three lines is opened, and the pointer marks the one that says the login broke. A stiff answer is typed, taken back, and typed again: fixed, please try again. The next day Jarvix reads another message, marks the line that asks for the quote, and has a short reply ready to check](showcase/alike.gif)

### It will learn from what is never said

Some of the best lessons never come up as a correction. Jarvix will notice steps that are repeated between apps and suggest a shorter way. After a Yes, Claude will set it up, for example as a small command. The record kept for these steps will say which apps were used and when something was copied or pasted, never what is on the screen.

![An animation of repeated steps on a computer screen. From Monday to Thursday, a line is copied in Slack and pasted into a page in Notion. Jarvix asks: the same steps every day, make them one? The answer is Yes, and on Friday one press adds the new line](showcase/steps.gif)

### Also on the way

- Better one on ones: the topics to raise with each person will be fewer and better chosen.
- Fewer questions: suggestions that fit together will be combined, and each one checked, before anyone is asked.
- One sky everywhere: the sky over the phone's list, which follows the time of day, will come to the Mac too.
- Easier to mend: when something breaks, Jarvix will write down what Claude needs to fix it.
- Quicker to improve: its code will be split into smaller parts, so each change can be checked sooner.

The long goal is an assistant that reads and writes the way its user would, hardly ever has to be corrected, and can show how it got there.

## Try the iPhone app

![Three phones: the morning list, a row just ticked with Undo, and a row from a meeting](showcase/hero.png)

The same morning list, on an iPhone. To try it, open the website linked at the top of this repo and press **See a sample**. The list in it is made up.

Jarvix is built with Rust, React and TypeScript, and speech is turned into words on the Mac itself.
