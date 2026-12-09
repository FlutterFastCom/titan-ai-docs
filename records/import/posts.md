---
id: import/posts
kind: workflow
title: "Import posts (photos / videos with their texts)"
summary: "Read for: import posts, upload photos, upload videos, media, carousel, prepare post"
tools: ["get_media_library", "select_media_folder", "rescan_media", "list_resource_types", "get_resource_type", "write_resources", "wait_seconds"]
links: ["import/import-a-file"]
---
# Import posts (photos / videos with their texts)

Media files never go to the cloud. They stay on the user's PC; Titan's PC Agent indexes a chosen folder and a post
points at a file by its machine and content hash.

## 1. Get the files into the PC Agent's media library
1. Always start with `get_media_library` — note what is already there (the baseline), grouped by `machineFingerprint`.
   The baseline identifies a machine so you can verify results; `select_media_folder` and `rescan_media` go to the
   user's paired agent and take no machine selector, so check that the agent behind both the read and the write is the
   intended one. If the files the user names are already there on the right machine (same file name or hash), use them
   and do not ask anything.
2. All working files live in one folder: **Titan Media** on the user's Desktop (Windows
   `C:\Users\<name>\Desktop\Titan Media`, macOS `/Users/<name>/Desktop/Titan Media`, Linux
   `/home/<name>/Desktop/Titan Media`). If it is not already the chosen folder, create it (when you run on that PC) and
   choose it once: `select_media_folder({body:{fallbackPath:"<full path of Titan Media>"}})`. Never switch the folder to
   wherever the files happen to be: the PC Agent indexes one folder, so switching it breaks posts that point at files
   from the old one.
3. Files somewhere else: when you run on that PC, copy them (never move them) into Titan Media yourself. When you
   cannot reach the disk (for example in a web chat), tell the user: "Please copy the photos into the Titan Media folder
   on your Desktop and tell me when it is done." Then `rescan_media` to index them.
4. Poll `get_media_library` with `wait_seconds` until new files appear ON THAT SAME MACHINE, compared with a baseline
   read taken just before the rescan, and the library reports them as usable (at most 12 reads / 2 minutes). Files on
   another machine do not count. Nothing new →
   tell the user it is not confirmed and stop; do not repeat the command blindly. A changed folder root can confirm
   `select_media_folder` without a new hash; a `rescan_media` needs a new supported hash that was absent from the baseline
   you read immediately before that rescan. Limits: supported media only, up to
   256 files, 100 MiB each.

## 2. Build the post
Type `post` (exact schema from `get_resource_type`):
- `data.name` (required), `data.items` = ordered list, 1–9 items to be postable (a post with 10–20 items can be saved, but native posting only admits 1–9). Each item: `file`, `text` (overlay
  text or null), `stickers` ([] if none), `filter` (null if none).
- `file` = the item's `fileReference` from `get_media_library`, copied exactly as returned. It is always
  `{"kind":"hostFile","machineFingerprint":"…","contentHash":"…"}` — three members, nothing else. Never send the whole
  library item, and never add `name`, `path`, `mediaType` or any other library field: an extra or missing member is
  refused (the error names the exact shape). `mediaType` ("video"/"image") is NOT `kind`.
- Optional: `description` (caption), `music`, `location`, `privacy`, `coverIndex`, `allowComments`, `saveToDevice`,
  `aigcLabel`.
- One post = one carousel. Ask how files group: "One post with all 3 photos, or 3 separate posts?"

## 3. Write it
`write_resources` as in `import/import-a-file`. Report: "Saved the post 'Summer' with 3 photos and its caption."
