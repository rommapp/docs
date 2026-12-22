---
title: Notes
description: Write private or public notes on a game
---

# Notes

You can keep notes on any game: a password, a boss strategy, the settings that made it run. Notes are written in Markdown, and a game can have as many as you want.

## Private and public

A note is private until you make it public. Public notes show up for everyone who can open the game, with your name on them. Only you can edit or delete your notes, whether they're private or public.

## Titles

Each note has a title of up to 400 characters, and two of your notes on the same game can't share one. In the web UI, a title is also refused when another user's public note on that game already has it.

## Linking to a note

Add `?note=<id>` to a game's URL to link straight to one of its notes. Other people can only open the link if the note is public.

## When notes are deleted

Notes belong to both the game and their author, so deleting either one deletes them. Public notes are no exception.

## API

| Method   | Path                           | Scope             | Description                                 |
| -------- | ------------------------------ | ----------------- | ------------------------------------------- |
| `GET`    | `/roms/{id}/notes`             | `roms.read`       | Your notes and everyone else's public notes |
| `GET`    | `/roms/{id}/notes/identifiers` | `roms.read`       | The ids of those same notes                 |
| `POST`   | `/roms/{id}/notes`             | `roms.user.write` | Create a note                               |
| `PUT`    | `/roms/{id}/notes/{note_id}`   | `roms.user.write` | Update one of your notes                    |
| `DELETE` | `/roms/{id}/notes/{note_id}`   | `roms.user.write` | Delete one of your notes                    |

A note takes a `title`, `content`, `is_public` and `tags`. Tags are a list of strings that only the API can set. When listing notes, `search` matches titles and content, `tags` keeps the notes that have every tag you name, and `public_only` leaves out private notes.

## Related

- [Walkthroughs](walkthroughs.md): attach whole guides to a game and track your progress through them
- [Account & Profile](account-and-profile.md#deleting-your-account): what happens to your data when your account is deleted
