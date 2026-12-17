# Songcode for Claude

Songcode lets Claude make music for you. Ask for a loop, a full song with sections or a soundtrack cue, or for a change to something you made, and it plays right in the chat and is saved to your Songcode account.

Every song is written as code. A song is plain text in ode, Songcode's music language: a stem for each instrument, an arrangement and a mix. Songcode's own audio engine plays that text with synthesizers and recorded instruments, the way a program runs.

That makes it AI music made the ethical way. There is no audio model anywhere in it: nothing generates, clones or imitates recordings, nothing is trained on anyone's music, and every recorded instrument is one we have the rights to use. You own what you make, commercial rights included.

It also keeps the music malleable. Every note, sound, section and level is a line you can read and change. Ask Claude for a slower tempo, a new key or the bass 3 dB down, and only those lines change. Open the same song in the Songcode Studio to edit it by hand, in stems or in code, and the two stay in sync both ways.

Your songs also get a home. Every account has a public profile at songco.de/@yourname: pick a handle, add a name, bio and links, choose which songs it shows, and share it so anyone can listen. A Songcode plan unlocks more looks for the page.

With Songcode, Claude can:

- Have Songcode write a loop or a full song in any of its genres, or rewrite a single part, on a Songcode plan from Starter up.
- Write a song in ode itself, check it line by line and save it, free on any account.
- Make exact edits in words: tempo, key, levels, pan, mutes, renaming or removing a part.
- Publish a song to a public link, or export it as .ode, a .songcode project or MIDI for your DAW.

## Install

In Claude, add Songcode from the plugin directory. In Claude Code:

```
/plugin marketplace add Songcode-Dev/songcode-plugin
/plugin install songcode@songcode
```

## What's in the plugin

- The Songcode connector (`https://studio.songco.de/mcp`). You sign in with your Songcode account the first time Claude uses it.
- A `songcode` skill that tells Claude when to have Songcode write a song, when to write the ode itself, and how to make exact edits.

## What you can ask

- "Make a warm late night house loop with organ stabs."
- "Take that song, drop the tempo to 72 and turn the bass down 3 dB."
- "Write an eight bar lo-fi loop in ode yourself, then have Songcode polish it."
- "Publish it and give me the MIDI."

Every song plays in the chat in Songcode's player and is saved as a private draft with a link to the Studio, where you hear its stems and download audio.

## Accounts

You need a Songcode account (https://studio.songco.de). Claude can write songs in ode and save them on any account; Songcode's own writing and polish come with a Songcode plan.

## Privacy and support

- Privacy: https://songco.de/privacy#connections
- Terms: https://songco.de/terms
- Docs: https://docs.songco.de/developers/mcp/
- Support: hello@songco.de
