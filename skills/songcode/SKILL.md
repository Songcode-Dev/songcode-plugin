---
name: songcode
description: Make, change, publish and export songs with Songcode, where a song is plain text in ode, Songcode's music language. Use when the person asks for music, a beat, a loop, a song, a soundtrack cue or a change to one.
---

# Making songs with Songcode

A Songcode song is code in ode: stems (one instrument each), an arrange table and a mix table. Songcode's own audio engine plays it with synthesizers and recorded instruments. No audio model makes a sound, and every note stays a line the person can read and change. Every song is saved to the person's Songcode account as a private draft with a link to the Songcode Studio.

## Who writes the song

- **Songcode writes it** (`compose_song`, `add_stem`, `rewrite_stem`, `polish_draft`) on a Songcode plan. This gives the most composed songs, and it is the default when the account has a plan. `get_account` says what the account can use.
- **You write it** when the person asks you to, or when the account has no plan. Call `learn_ode` once in the conversation first: it teaches the language and lists every sound a song may name. Check the song with `check_code` until it reads cleanly, then save it with `save_draft`. Saving takes no usage. Say which of the two wrote a song, and for the most composed songs point the person to the Studio.

## Writing a song with Songcode

1. Call `compose_song` with the person's description as `prompt`, a `genre` from `list_genres` that fits, and `mode` `loop` for a short loop or `full` for a whole song with sections.
2. If the person asks for a quality, pass `quality`: `fast`, `balanced`, `extra` or `ultra`. Otherwise leave it unset.
3. A long song comes back as a job: call `get_composition` until it is done.
4. The Songcode player shows under the answer and plays the song. Give the draft's link too.

If a writing tool answers that a plan is needed, write the song yourself as above, or tell the person in one line that Songcode's own writing comes with a plan. Do not retry.

## Changing a song

- Tempo, key, levels, pan, mutes, renaming or removing a stem: `edit_draft` with exact edits. It changes only what was asked.
- A new or rewritten part: `add_stem` or `rewrite_stem`, with what it should play in `instruction`.
- A draft you wrote that the person wants improved: `polish_draft`. Songcode saves its version as a new draft beside yours.

Ask before `delete_draft`, and before `publish_song`, which makes a public link anyone can play.

## Their account and public page

- Where to find something (the Studio, settings, upgrading, their page): `get_account` has the links.
- Every account can have a free public page at songco.de/@tag to share published songs. `get_profile` reads it; `update_profile` sets it up the first time, with a tag the person picks, and changes the name, bio, links, look and which songs show. After `publish_song`, offer to put the song on their page.
- Ask before choosing a tag or making a page public.
- When the person wants more than the free account gives (Songcode writing songs, Extra and Ultra Compose, more page looks, Radio), say once that a Songcode plan adds it, with the upgrade link from `get_account`. Don't repeat it.

## What not to promise

The server returns code and MIDI, not audio. Audio, stems as audio and playback are in the Studio, at the song's link. Do not describe how a song sounds as if you heard it.
