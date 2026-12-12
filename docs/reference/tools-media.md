---
id: reference/tools-media
generated: true
audience: both
---

# Tools — media (4)

> Generated from the Titan code — do not edit by hand. For the assistant only: never show tool names, arguments or codes to the user.

> A capitalised type name in an input (for example `QueueArgRequest`) is spelled out in request-shapes.md.


## get_media_library
- does: Read your agent-observed media metadata and saved pins, grouped by machineFingerprint. No file bytes. Copy each item's fileReference unchanged into a resource File member; do not submit the whole library item. connected, snapshotState and reachability describe current evidence; unknown is not missing. Read a baseline before a folder select or rescan; unchanged cached root/items cannot confirm either action. Seek a changed root or newly observed supported contentHash absent from baseline with waits between readbacks, at most 12 readbacks/120 seconds, then report unconfirmed and stop polling.
- input: none
- returns: MediaLibraryResponse
- flags: read-only

## select_media_folder
- does: For unattended AI use always supply body.fallbackPath as an absolute folder on the paired agent PC; verify local existence and read permission first. Omission/null opens a native picker and can time out. This changes the selected folder, not file bytes. A 202 accepts the command only: a nonexistent/unreadable path can persist. Read the media library before the command, then wait between readbacks and seek the requested changed root or a newly observed supported contentHash absent from baseline on that machine. Stop after 12 readbacks or 120 seconds with an unconfirmed outcome if evidence is absent; do not blindly repeat the command.
- input: body SelectFolderRequest { fallbackPath?: string|null }
- returns: MediaCommandAcceptedResponse
- flags: changes data

## rescan_media
- does: Request a rescan of the paired agent's selected local folder. Omit body or send {}. A 202 is command acceptance, not completed indexing. Record a media library baseline first; confirmation needs a newly observed supported contentHash absent from it, not old items. Poll with waits for at most 12 readbacks/120 seconds, then stop and report unconfirmed if no new evidence appears. Supported media only, at most 256 observed items and 100 MiB per file in the default agent; OS permission and inventory publication are required. No cloud file content or keyed replay.
- input: body RescanRequest {  }
- returns: MediaCommandAcceptedResponse
- flags: changes data

## transfer_media_to_device
- does: Destructive: push one of your owned media files, named by its content hash, to your phone through Apple's sync channel (ATC); WebDriverAgent is not needed. Body {contentHash}; device_id is the exact UDID, not numeric rowId. A 202 means the push is queued, not done: its outcome arrives asynchronously. A push the phone blocks shows the phone's media_push facet as blocked. Never repeat the push automatically; read the phone's media_push facet and the media library before deciding.
- input: path { device_id: string } · body TransferRequest { contentHash: string }
- returns: MediaCommandAcceptedResponse
- flags: changes data · destructive: confirm with the user first
