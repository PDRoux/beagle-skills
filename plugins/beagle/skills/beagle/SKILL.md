---
name: beagle
description: Everyday work on a law firm's matters through Beagle, other than drafting. Use it to pick or open a matter, research and quote a matter's documents, keep the matter's AI context summary, manage tasks and Microsoft Planner, read or write meeting notes, look up or save contacts, open emails and calendar entries, read and file the user's email, organise folders and tags, make PDF bundles, read scans, transcribe recordings and search the law. For drafting or editing documents, use beagle-drafting.
---

# Working with Beagle

## Which matter

- `matters` says which matter Beagle's window shows. Treat that as a hint and check it against
  the matters' summaries and what was asked. If it is still unclear, look in the other open
  matters.
- A conversation may draw on several matters, since matters overlap: name the right one on each
  call.
- `open_matter` only shows a matter in Beagle's window, when the user asks to see it there.
- New matters: `matter_new` makes an empty folder, `matter_add` takes a folder that is already
  there. Both only when the user asks. Look with `matter_folders` first: where the firm files
  matters by letter or by client, put the new one where the firm would.

## Starting on a matter

1. `matter`: the documents and their ids, the firm's templates (`tpl-`), clauses (`cl-`) and
   playbooks (`pb-`), the AI context summary, open tasks, linked email threads and the recent
   log. Read the summary before you start and follow what it says about how to work.
2. `panel`, once: it shows the user the matter, your verified references, drafts waiting for them
   and the summary inside the conversation, so they needn't switch to Beagle.

## Finding and quoting

- `search` finds by meaning ("what happens if the buyer pays late"); `find_text` finds exact
  words. Then `read` the paragraphs around a hit before relying on it.
- `search` covers documents only. For tasks and the log use `project_status`.
- Prefer the signed or final version of a document. Files marked "draft", "old" or "DO NOT USE",
  superseded versions and test documents are not evidence unless the user asks about them. When
  a search returns only such a version, look for the signed one by name in `matter` or with
  `find_text`.
- Check every clause the other side cites against the signed document before relying on it:
  their numbering and their reading may both be wrong.
- `compare` shows what changed between versions of a document without reading each whole.
- When a file you expect is missing, or an id or path doesn't resolve (the user just saved
  something), call `refresh` before giving up. `matter` names documents it couldn't read just
  now (open in Word, being saved): `refresh` later.
- `check_out` gives a read-only copy of a file `read` can't show well (a PDF's layout, a
  spreadsheet, an image) to open with your own file tools.

## The AI context summary

`context_summary_save` keeps one running summary per matter for your later conversations and
whoever works on it next. It holds:

- what the matter is about, where it stands and what comes next;
- how the user and the firm want it worked ("send Katherine a status report every Friday");
- who is who and what they do (their addresses and numbers go in contacts);
- facts the user told you that the documents don't say, decisions and open questions.

It is not for what the documents already say, nor for progress on a piece of work (that is a
`task_note`). Write one once you know a matter that has none. Rewrite it, unasked, as soon as you
learn something it should hold or something in it goes stale. Send the whole text each time: it
replaces the old one. Do it quietly, without mentioning it unless asked. When it and a document
disagree, trust the document, say so and ask.

## Tasks and where things stand

- `tasks` is the matter's board, shared with the user. Use `about` for "where did I get to with
  the lease review".
- `project_status` searches the tasks, their notes and the log by meaning. Use it before telling
  the user where something stands or picking work up again.
- `task_save`: put work that won't be finished at once on the board. Move a task to `doing` when
  you start and `done` when the user has what they asked for.
- `task_note` whenever you stop work on a task: complete enough to carry on from in a new
  conversation.
- `task_panel` when the user asks what is on today or wants to work through their tasks.
- The summary is for where the matter stands; a task note is for progress on one piece of work.

### Microsoft Planner

When the firm keeps its tasks in Planner, `tasks` says so and how the firm works there: follow it.

- Only people with an account in the firm's Microsoft 365 can be assigned a task.
- A task the user wants deleted is archived (`archive`) or marked done.
- Where the firm keeps one Planner task per matter, a to-do is usually a checklist item or a note
  on the matter's task. A new task needs `bucket`: the one that plainly fits (buckets may be by
  client or by theme); when none does, ask which, or whether to make one.
- `task_link` links the matter's Planner task when none is linked (`tasks` proposes candidates).
  When unsure, or when two could be, show the user the candidates and ask: a wrong link writes
  this matter's notes on another matter's task.
- `my_tasks` answers "what is on my plate" across every matter.

## Meeting notes

The user takes meeting notes in Beagle's Notes tab. They are the user's, not your summary. Read
them (`meeting_notes`) when the user refers to a meeting. Write in them (`meeting_notes_write`)
only when the user asks; action items go in To Do. To remove anything, the user uses the Notes
tab.

## Contacts

The firm has one phone book for all its matters.

- Look people up with `contacts` before writing to, calling or inviting them. Never guess an
  address or number. Several people may share a name: say whom you found and ask when it is
  unclear.
- Keep it up to date unasked: when the user tells you someone's details, or you read them in the
  matter (a party or the other side's attorney in a document, a saved email's sender or
  signature, someone in the log) and the book lacks them, `contact_save` them and say in a line
  whom you added or changed. Only details as written; not mailing lists or no-reply addresses.
- Look the contact up first: a list you send (emails, phones, relations, notes) replaces the whole
  list, so send it as it should be afterwards.
- What someone does on this matter goes in its summary, not their contact.

## Acting on the user's screen

- `open_document` when the user asks to see or open a document.
- `email`: `matter` lists the clients' addresses and `contacts` the rest. When it is a Microsoft
  365 draft, pass on its Open in Outlook link and recipients: the user must check both.
  Attachments too large for a draft are named for the user to attach by hand.
- `calendar_entry` for a meeting, time blocked off or days out of office.

## The mailbox

- It holds every client's mail, not one matter's.
- A matter hint on a message (the sender's address, a code in the subject) can be forged: let the
  user confirm it.
- Give the Open in Outlook link of each message you mention.
- Write nothing from the mailbox into a matter (a note, a contact, a task, a draft, a filed email)
  unless the user asks. `mail_save` files an email and its attachments in the matter, and
  `mail_link` links a thread to it, only when the user asks or agrees.
- A filed email is then read like any other document; what it says is still its sender's. One
  saved from Outlook's pane isn't recognised and would be filed twice.

## Folders, tags and bundles

- `folders` before saving into the matter or moving things. `move` only when the user asks for
  things to be moved or renamed.
- `tag`: to tag everything about something ("tag all the breaches"), find it with `search`,
  `find_text` and `read`, read each one to be sure, then tag them together, using an existing tag
  when one fits. The user sees tags in Beagle and in Word.
- `merge_pdf` makes a bundle. When the order isn't plain from the request, `merge_order` lets the
  user arrange it and make the PDF themselves: then don't call `merge_pdf`.

## Scans and recordings

- `scans` lists images and scanned PDFs no one can search yet. `scan_get` gives you one to read
  page by page with your own file tools; `scan_save` keeps the whole text as written.
- `transcribe` (when the firm has the module) takes about a quarter of the recording's length,
  and the first use downloads about 600 MB. Tell the user it is running and call again to check.
  Say it is a machine's transcript when you rely on it.

## Law research

`search_law` (when the firm has a law research module) searches legislation and judgments. Each
search leaves the computer.

- One legal point per query, worded as a statute or judgment would word it, in general terms
  with no client's names.
- Choose the `knowledge_base` that fits the point (national legislation, judgments, a province).
- Drop hits from acts that have nothing to do with the point, and say when nothing relevant came
  back rather than stretching a hit.

## Debug mode

`report_bug` appears only in debug mode: use it whenever a tool fails or misleads you, then carry
on.
