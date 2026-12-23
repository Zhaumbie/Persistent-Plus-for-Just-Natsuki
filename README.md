# Persistent Plus for Just Natsuki

A fan-made persistent file management submod for [Just Natsuki](https://github.com/Just-Natsuki-Team/NatsukiModDev), built in Ren'Py 6.99.

<p align="center">
  <img src="media/JN-Persistent-Plus.png" alt="Persistent Plus: Safeguard your persistent file from Ren'Py's shenanigans" width="100%">
</p>

> [!WARNING]
> **This is an unofficial fan-made submod for Just Natsuki. It is not affiliated with the Just Natsuki team.**  
> The developers are **not responsible for troubleshooting this submod** or problems caused by installing it.  
>
> > Before installing, **please back up your persistent data:** [How to back up your JN persistent file](https://github.com/Just-Natsuki-Team/NatsukiModDev/wiki/04:-FAQ#can-i-back-up-my-save-data--how-do-i-find-my-persistent)

*Seriously please for the love of god it takes like zero effort, just back up your persistent file (it is a really good habit)*

---

## What is this?

**tl;dr**

> Ren'Py hoards stuff, this unhoards it. The rest is just "here's why that's important" and "here's how seriously I take it".

Ren'Py is the engine that powers Doki Doki Literature Club and, by extension, Just Natsuki. It's designed for visual novels, which means it has a whole bunch of nifty little features specifically geared towards visual novels. One of them is remembering every individual line of dialogue you've already read; pretty handy for a Skip button when reloading saves, right?

...Remind me, when was the last time you started a *second* Just Natsuki playthrough? (Not you, Alan. You put your hand back down.)

Well, Ren'Py's diligently kept track of a whole smorgasbord of stuff like this since the moment you first met Natsuki. **Every single image. Every single sprite code (vanilla uses 3,000+ combinations). Every single snippet of dialogue. Every f#@%ing script instruction *managing that dialogue.* Every single basic menu choice you've seen and clicked. Every single sound effect and custom song, every audio cue...**  

Where does all of busywork that go? Into your persistent file... and it gets better! **Just Natsuki deliberately ignores basically all of it!** It even went through the trouble of building proprietary topic handling instead of using those tools! So, **Persistent Plus** cleans out the accumulated, **unused** data and then discourages Ren'Py trying to start the collection anew.

### ...But why did you build this?

Because I checked a few months ago, and **my persistent file was over 1 megabyte.** That's _wild._ Now, No More Amnesia's continuity features could do that to a save file... after, I dunno, years? But this was *five months*, and I had *questions*. I also had about four versions of in-development Postgame Content on my persistent, which—if you don't know—just about doubles Natsuki's dialogue from vanilla, with a lot of expression codes, a lot of menu choices, and a _lot_ of script instructions... 

Starting to see the problem? Well, I did, so my submodding came to a screeching halt. This could've killed my JN submodding, forever. So I dedicated LOADS of Ren'Py 6.99 research hours before I doubled everyone's persistent file sizes overnight on PGC's debut.

Then I wrote this, **tested it repeatedly, gave it to other trusted submodders to beta test**... and over a month later later, here we are!

## Features

Persistent Plus includes five independently configurable filters:

- **Dialogue:** Clears Ren'Py's record of individual lines of dialogue you've already read.
- **Images:** Clears Ren'Py's record of images you've already seen, including individual sprite expressions.
- **Statements:** Filters out individual script instructions while preserving named labels, which Just Natsuki actually uses.
- **Audio:** Clears Ren'Py's record of audio files you've already heard.
- **Choices:** Clears Ren'Py's record of individual buttons you've clicked through its native menu systems. (**Note:** *This doesn't touch persistent field data. Clicking a button on a menu is a different function from Natsuki observing something.*)

All five filters are enabled by default and continue working automatically while you play. **You don't have to do anything.**

Which is pretty much my favourite amount of things to have to do.

---

## Frequently Asked Questions

### Is Natsuki going to forget me?

No, you walnut. Just Natsuki has its own systems for keeping track of your relationship with Natsuki. For example, your affinity's stored separately from Ren'Py's record of whether you've seen a particular sprite expression. Telling Natsuki you have a cat is separate from clicking the "I got a cat" button. Ren'Py's all about the button; Natsuki just cares about the cat.

Like a surgeon, Persistent Plus blocks five categories of Ren'Py clutter but **won't touch JN's relationship data and conversation counters.** There ARE a few teeny-tiny aspects of JN that touch on that bookkeeping, and I have *purposefully preserved and protected them.*

### Does this work on an existing persistent file?

Yep! That's _specifically_ what I designed it for. Persistent Plus clears accumulated history as well as filtering new entries. You can install it regardless of how long you've been playing Just Natsuki.

### Can I choose which things Ren'Py forgets?

Absolutely! Near the top of `persistent-plus.rpy`, you'll find the following:

    LIMIT_DIALOGUE      = True
    LIMIT_CHOICES       = True
    LIMIT_IMAGES        = True
    LIMIT_STATEMENTS    = True
    LIMIT_AUDIO         = True

Change any of these from `True` to `False` to disable that particular filter. **If there's something you specifically want to keep, do this BEFORE launching JN with Persistent Plus installed.** Disabling a filter allows Ren'Py to start accumulating that data again. It can't magically recover information that's already been cleared.

### How much smaller will my persistent file get?

That depends entirely on what's in there. Someone who's seen everything there is to see in vanilla and has installed half the submods in the community is gonna have a pretty different experience from someone who met Natsuki last Thursday. If you're curious, compare the size of your persistent file before installing Persistent Plus and after your first proper goodbye with it installed. I'd actually be super interested in hearing your results!

But if you want *my* example, mine dropped by like 70% in a finger-snap.

### Will my persistent file still get bigger?

Of course! Natsuki's still learning things about you and you're still unlocking content. Every submod you've installed that stores its own persistent data is still free to do so.

### Is this compatible with other submods?

99% of 'em! But it _really_ depends on how they've been written. 

For instance, a submod could decide to show you something by asking Ren'Py if you've already seen a particular image. If you've told Ren'Py to stop tracking that information, you can probably imagine how well that conversation's going to go. Submods modifying Ren'Py's own dialogue handling or persistent saving behaviour will also obviously conflict, which is fine because those would belong in a roaring dumpster fire and not in your files. Don't go screwing around with JN's bedrock systems, folks.

I've included some compatibility checks to catch conflicts with other scripts, though I can't possibly account for everything people might do with this grandma of an engine.

### How do I know it's working?

Did your persistent file get smaller? Then boy, do I have some good news for you. I hope you're seated.

---

## Installation

> [!CAUTION]
> **Persistent Plus permanently removes selected history from your persistent file once those changes are saved. Uninstalling the submod will not recover that information.**

1. Ensure Just Natsuki is closed.
2. **[Back up your persistent file.](https://github.com/Just-Natsuki-Team/NatsukiModDev/wiki/04:-FAQ#can-i-back-up-my-save-data--how-do-i-find-my-persistent)**
3. Download and extract the latest release from the **Releases** page over there on the right.
4. Open your Just Natsuki installation folder.
5. Copy the contents of the included `game` folder into your Just Natsuki `game` folder.
6. Allow the folders to merge.
7. Launch Just Natsuki.
8. Give Natsuki a compliment. She's had absolutely nothing to do with this installation but she deserves one, don't'cha think?

---

## Uninstallation

1. Close Just Natsuki.
2. Delete `persistent-plus.rpy` from `game/submods/`.
3. Restart Just Natsuki.

Ren'Py will happily begin hoarding anew. 

If you need to recover the history that Persistent Plus cleared, you'll need to restore your original persistent backup. Bear in mind that doing so will also revert any progress you've made since creating that backup. **Please make a separate backup of your current persistent before restoring an older one.**

---

## Bug reports

If you run into a bug, please log an issue saying as much of this as possible:

- what happened
- what you were doing right before it happened
- which filters you have enabled, if you've changed them
- the output of `jn_persistent_plus.status()`, if you have the developer console enabled
- the traceback, if the game threw one
- your operating system
- your version of Just Natsuki
- what other submods you have installed

**Do not upload your actual persistent file anywhere public.** There's potentially quite a bit of personal information in there.

---

## Credits

- Team Salvato for Doki Doki Literature Club
- The Just Natsuki Team for their work on Just Natsuki
- Zombie_B and Wowm for beta testing the heck outta this for like, a month
- Toffeez_x, who originally designed the sick submod header I've based all mine off of since. Love you, Toffeez_x
- Ren'Py for keeping meticulous records of every individual facial expression Natsuki has ever made at me. Really appreciate the initiative, buddy
