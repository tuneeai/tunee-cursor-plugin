---
name: tunee
description: Create songs, images, videos, speech and sound effects with the Tunee connector. Use it when the user asks to make or change music, images, video, voice-over or sound effects, or asks about their Tunee projects or credits. Generations are billed to the user's Tunee account.
version: 0.1.0
author: Tunee
---

# Tunee

Each Tunee tool's description carries its own rules (names, limits, required fields).
Read them and follow them; this file only adds what the descriptions do not cover.

## Order of work

1. `get_account` when the user first connects or asks about credits.
2. `list_music_models` / `list_image_models` / `list_video_models` / `list_audio_models`
   for the model keys and their parameters. Never guess a model key.
3. `list_projects`, then `create_project` only if nothing matches and the user agrees.
4. Local files: `request_upload` (see below).
5. `get_guide` before writing any prompt or lyrics, and `get_guide(name="mv-workflow")` or
   `get_guide(name="video-workflow")` before a multi-shot video. `capability_describe` explains
   the capabilities that only run through `capability_run`.
6. `capability_run`: a `*_create` call drafts for free and returns the credit price.
7. `canvas_query` to follow progress, then `show_cards` once to show the results.

## Credits

- Before any `*_gen` call, show the user what will be generated and the credit price from
  `*_create`, and wait for a clear yes. Never call `*_gen` without it.
- Never resend a `*_gen` call to "retry". Check `canvas_query` first: the first call may
  already be running and a second one is charged again.

## Results

- Generation runs in the background. Poll with `canvas_query(view=status)`; do not call
  `show_cards` to poll.
- Call `show_cards` once per generation, at the point its description gives. If the cards are not displayed in
  this client, give the user each card's `workspace_url` instead.

## Local files

`request_upload` needs the file's size and md5 computed from the bytes on disk, then a PUT of the
file to the returned URL (its `curl` field is a template). If you cannot read the file or run
commands here, ask the user to upload it in Tunee instead of inventing values.

## Errors

- The connection fails as unauthorized (HTTP 401): the API key is wrong or was deleted. Ask the
  user to generate a new key at https://www.tunee.ai/home/mcp and update it in this connector's settings.
- "Too many calls with this API key": wait the number of seconds the message gives, then retry once.
- "The request was not sent": safe to try again later.
- "may still have been processed": do not resend; check the result with `canvas_query` first.
- Every error ends with a `request_id`. Give it to the user when they report a problem.
