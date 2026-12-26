---
id: goals/share-a-strategy
kind: workflow
title: "Share a strategy"
summary: "Read for: share strategy, give access, make public, publish, run-only, hide the steps, stop sharing, who can use my strategy"
tools: ["list_shares", "add_shares", "remove_shares", "publish_strategy", "unpublish_strategy", "get_release_read_scan", "list_user_strategies"]
codes: ["invalid_share_recipients", "share_recipient_not_found", "strategy_read_scan_unacknowledged"]
links: ["goals/run-a-strategy"]
---
# Share a strategy

- Sharing lets named people RUN every live release of the strategy. The share itself does not show them its steps or AI instructions (a current granted administrator has separate, owner-equivalent access to the source).
- Public lets everyone on Titan run it. By default they can also read its steps; the user may choose run-only, and then
  its steps stay hidden from them.
- Sharing needs each person's Titan user ID (a long ID they can find in **Settings → User**, card
  **Account**, with a copy button). Ask: "Send me the User ID shown in their Settings → User." If the user only knows the person's Titan
  nickname, `list_shares({path:{strategy_id}, query:{lookup:"<nickname>"}})` finds matching people; say the
  nickname you found, confirm it is the right person, then share by that person's `userId`. An email address is not accepted.

Do: `list_shares` (who already has it) → confirm "Share '<strategy>' with these 2 people?" → `add_shares` (up to 100).
Stop sharing: `remove_shares` (on a public strategy it removes only that named share: the public route stays open, so use `unpublish_strategy` as well when the user wants to remove that access too).

## Make it public
1. Unless the user already said run-only, first read `get_release_read_scan` of the newest live release (`list_releases`):
   it lists text in the steps that may be a password, a key or another secret. Read each flagged text now, so that you can
   tell the user whether it is real.
2. Call `publish_strategy({path:{strategy_id}, body:{readable:true}})`; with findings you judge harmless add
   `acknowledgeFindingsOf` = that release; `readable:false` when the user said run-only. Never leave `readable` out. This
   first call publishes nothing: Titan answers `confirmation_required` and names the kind.
3. **Then stop and ask, for run-only too: end your reply with the question.** Being asked to publish is not the yes. Never
   send a `confirmCode` in the same reply that got it. Readable: "Everyone on Titan will be able to run it and read its
   steps. That is the default. Go ahead, or should they only run it, with the steps hidden?" Run-only: "Everyone on Titan
   will be able to run it, but not read its steps. Go ahead?" With findings, first say what kind was found and in which
   step, by its name, and whether it is real; never repeat the value. A real secret: offer to remove it and make the new
   steps live, or run-only.
4. After their yes, send the same call again with its `confirmCode`. Their yes covers only what you told them: another
   kind, a finding you had not told them about (`strategy_read_scan_unacknowledged`), or one you now judge differently is
   a new question. Say it and wait for a yes again.
5. Say what is true now: "Public. Others can run it and read its steps", or "Public, steps hidden".

The user can also do it in the app: **Strategies** → the **⋯** menu of their strategy → **Publish** (**Опубликовать**).
The box **Let others read the steps** (**Разрешить читать шаги**) is ticked; unticked = run-only. Possible secrets in
the steps are listed there and need **Publish them anyway** (**Всё равно открыть**). When the steps may be
read, other people open them there with **⋯** → **View steps** (**Посмотреть шаги**); only the author sees the diagram.
For a run-only strategy they see its name, owner and description, and "The author hid the steps".

Undo: `unpublish_strategy`. Already public: to change only whether others read the steps, send `publish_strategy` with
the other choice.

Using someone else's strategy: it appears automatically in `list_user_strategies` once shared or public — go to
`goals/run-a-strategy`.
