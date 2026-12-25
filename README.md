<img src="showcase/icon.png" width="96" alt="The Jarvix icon">

# Jarvix

A personal assistant that learns from corrections, and keeps improving how it learns.

![An animation of one lesson. Shop offers are hidden on Monday, Tuesday and Wednesday. Jarvix asks: from now on, leave shop offers off the list? The answer is Yes. On Thursday the list comes without them. Then it gets better at learning. It tries asking one meeting sooner about a name it misheard, the answer is Yes each time, and the shorter wait stays](showcase/learning.gif)

Every morning, Jarvix turns meetings, mail and chat into one short ranked list. It also drafts replies, sums up meetings, and watches how its user works on the Mac so it can suggest shorter ways of working. It learns when any of that is corrected.

It runs on a Mac, for one person, and uses Claude to read and write. This repo holds only its iPhone web app; the rest is private.

## Learning, in three layers

![Three layers. How it learns sits on top and changes with the Yes and No answers. What it learned is in the middle and changes with corrections. What it does is at the bottom: the morning list, drafts and meeting summaries](showcase/layers.png)

Most lessons change a rule. Some change the learning itself. For example, it used to wait until a name it misheard had come up in several meetings before it asked. Then it tried asking sooner a few times. The answer was Yes each time, so it suggested making the shorter wait permanent, and that got a Yes too.

This is a small version of an idea called recursive self improvement (RSI): a system that also improves the way it improves. Only its rules and the way it learns can change, never a model or its own code.

## It watches how the Mac is used

![Repeated steps. From Monday to Thursday, something is copied from Slack to Notion. Jarvix notices, and asks whether to make it one step. After a Yes, a small command does it all](showcase/steps.png)

Jarvix notices steps that are repeated between apps and suggests a shorter way. After a Yes, Claude sets it up, for example as a small command.

The record it keeps for this says which apps were used and when something was copied or pasted, never what is on the screen.

## It looks for what was meant

If a line is hidden by mistake and brought back, Jarvix learns nothing from it. When a document it wrote gets a comment, it first works out whether the comment is about only that document or all of them.

## Does it work?

A new rule for the list is first tried on last week's list. After a Yes, Jarvix watches whether the same correction still comes up, and suggests a fix if it does. It watches changes to its own learning too. One did not help, so it offered to undo it, and that got a Yes.

![Two charts. The share of the list that gets corrected fell from October to December. After a new rule, the same correction came less often for many rules, no less for a few, and for the rest it is not clear yet](showcase/learned.png)

Less of the list gets corrected than in October. The app was also changed by hand in that time, so the learning is not the only reason. For many rules it is too early to say. The second chart leaves out rules it cannot check and ones that were changed later.

About 30% of the mail its user has sent since October began as one of its drafts, with most of the wording kept.

## On the phone

![Three phones: the morning list, a row just ticked with Undo, and a row from a meeting](showcase/hero.png)

This is the part in this repo: the same list, as an iPhone web app.

To try it, open the website linked at the top of this repo and press **See a sample**. The list in it is made up.
