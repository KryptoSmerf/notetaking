Note Taking
=====

## Overview 
I recently decided I needed a new note taking system. I've never been a particularly good note taker which is probably why I have given the process itself serious thought for some time. I'm sure I've tried everything under the sun so there's a good chance that this is not my last system. It is, however, my most bespoke system to date and I'm hoping that's a good thing that leads to positive outcomes.

To that end, it would be important to define some success criteria.

### I write more
I don't necessarily want to become obsessed with scribing every detail but I feel the desire to write more. I yearn to write more of everything ranging between publishable posts, journal entries, successes and failures in projects, book notes, and todos and shopping lists. The ideal system would make this process *joyful*.

One important detail is that something I write can evolve. Some scratch notes can become an idea which can turn into high level specifications. I want a system that can take me through that evolution with little friction.

### I review and recall more
What's the point of a note if there is no follow up action? Reviewing my notes on a regular basis could have several benefits. Foremost is that I could recall items that I feel should be important enough to recall. However, the benefit could be as simple as triaging things I've written down that may belong somewhere else. For example, I might have listed 5 books I want to read and that would be better served on my goodreads profile.


### I reduce number of "notes" tools
As of right now, I use:

- notepad.exe as a scratch buffer
- onenote for my work notes
- todo notes everywhere (emails, google keep, hand-written)
- google keep for random lists (e.g. places to visit, potential blog posts)
- trello for side projects
- google drive for book notes

It's clearly my own fault that I've tried it all, but I think there's hope for me to consolidate. 

## Tools
My newest requirement I have for a system such as this one is that I'm not tightly tied to any ecosystem. I'm fairly tired of features being cut, shrinking storage sizes and rising subscription prices. Being a developer makes my fatigue that much more pronounced because I know there's some potential for me to develop my own "ecosystem", even if just for myself. Here are the tools I chose for the job.

For what it's worth, I found a lot of flows out there similar to this one, but I found this [video](https://youtu.be/wh_WGWii7UE) of a doctor using Vim and Markdown to take notes to be especially eye opening.

### Markdown
I wanted something that could be represented as plain text yet be flexible enough for print. Markdown can be exported to various formats but is still incredibly easy to read and write. 

An additional but crucial advantage of being plaintext is that it's easy to search with built-in tools like UNIX's grep or even Windows Search.

### Source control 
I quibbled quite a bit on whether or not to use source control. A plain text format allows me to easily diff but I wasn't sure if there was a real need to do so. That is, until I remembered I wanted to do a weekly review. With source control (git in my case), I could easily look at all the notes I've taken and modified in the last X days. 

### Cloud service
This was a no brainer for me. I want to be able to update notes on any device I have by me and using a cloud service is just the best way to accomplish this. I'm opting for Dropbox here but any of the big cloud services should work here.

### Desktop editor
Most of the time I take notes will be at a computer. I want something that has the niceties I come to expect from editors (split pane, distraction free mode, easy go-to navigation) but also something that loads fast enough to be fricitonless.

I chose Sublime Text 3 which is fast compared Electron-based editors like Atom, VS Code and Brackets. It's not as fast as say notepad.exe or Vim but those were out of the question for me personally. 

I did add a couple packages to enhance the experience:

- [Markdown Preview](https://youtu.be/wh_WGWii7UE)
- [Solarized Color Scheme](https://github.com/braver/Solarized) with syntax highlighting

### Android editor app
The only must haves here are that I can edit Markdown and it will sync with my cloud service. There were a lot of choices here but I'm going with JotterPad. It has a nice Material interface and works exactly as I'd expect. iA Writer is another top contender with the minimalist interface and easy preview view.
