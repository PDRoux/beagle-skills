---
name: beagle-drafting
description: Drafting and editing Word documents through Beagle. Use it to draft a letter, notice, contract or pleading in a matter; redline, edit or amend a contract or other document; add tracked changes or comments to a document; fix a document's tables, headers, footers or formatting; and write or change the firm's templates, clauses and playbooks.
---

# Drafting with Beagle

`draft_new` and `draft_edit` return a guide to working on the draft: its line format, Markdown,
styles, cross-references, fields and submitting. Follow it. This skill covers what to do around
it.

## Starting a draft

- `draft_edit` for an existing document, template, clause or playbook, by its id.
- `draft_new` for a new document. Look for the firm's template for that kind of document first
  and start from it, keeping its structure, styles and standard wording. `folder` puts it in a
  subfolder (`folders` lists them).
- `word_open` when the user speaks of "the document I have open", or of one in no matter: edit
  that with `draft_edit` and the `word:<file name>` id it gives.

## Precedents and facts

- With no template for the kind of document, start from the closest document in the matter
  (`draft_new` with its id as `template`) rather than blank. Then fix everything that belonged to
  that document: the recipient, the delivery lines ("BY SHERIFF", "BY EMAIL"), demands, amounts
  and bank details that don't fit this one. Look for literal placeholders such as "[date field]"
  and replace them with the real field (`[field: date d MMMM yyyy]`) or the real text.
- Refer to another document's clauses by naming it: "clause 13.5 of the lease". A bare "clause X"
  in new text becomes a cross-reference to the draft's own clause X.
- A fact the matter's documents don't hold (a date, an amount, who did what) doesn't go into the
  text as if known. Leave a blank or a neutral wording and put the question in an `add_comment`
  for the lawyer.

## Changing it

- A new document: `write_document` once, top to bottom, then the paragraph tools for corrections.
- `replace_text`: `new` replaces all of `old`, including any words you added to make it unique.
  To change "his/her duties" to "his duties", `new` is "his duties", not "his". Use `all` for the
  same change throughout (a defined term, a party's name, he/she to he), and call again for each
  other spelling ("He/she").
- `replace_paragraphs` to rewrite a clause or section; `insert_paragraphs` to add, writing whole
  sections per call.
- `move_paragraphs` to move a clause or section. Never delete and retype it: moved paragraphs
  keep their ids, so cross-references follow and renumber.
- `inspect_format` when the legend doesn't explain why two paragraphs that look alike differ.
- Tables: after `insert_table_column`, resize with `format_table`'s `column_widths_pct`.
  `format_table` takes only what the request changes; for part of a table's text, `set_format` on
  those cells' paragraphs.
- `edit_header_footer`: fill blanks there as in the body. `page_numbers` is for a new document
  only; in an existing one, write `[field: page]` into a footer line with `edit_header_footer`.
- `add_signature_line` for a new signatory or witness. Never type a placeholder or a name where
  someone signs.
- `add_comment` whenever the user asks for comments or notes on a document. Never check a
  document out to add comments.
- `draft_submit` with a summary of what you changed and why, for the lawyer who reviews it, and
  go by what it answers.

The draft tools work the same whether or not the document is open in Word. Never ask the user to
close Word unless `draft_submit` says to, and never switch to `check_out` because a document is
open.

## Templates, clauses and playbooks

They are used by every matter. Keep this matter's details out of them, and keep
`{{PLACEHOLDERS}}` in templates.

- New: `draft_new` with `kind` (`"template"`, `"clause"`, `"playbook"`). A firm template
  (`firm: true`, in the shared folder for everyone) only when the user asks for one; otherwise
  it goes in the user's own templates.
- Change one: `draft_edit` by its id, only when the user asks. The user reviews and approves it;
  a firm template changes for everyone at the firm.
- `template_standardize` readies a firm template for drafting (placeholders, Word numbering,
  what the user asked for). Make each change through `template_change`, end with `"finish"`,
  then call `template_review` once to show the user its review card.

## Check-out: the exception

When the draft tools can't do what a document needs (they refuse, or its numbering, styles or
structure are broken in a way they can't mend), `check_out` gives you a working copy to change
with your own file tools, and `check_in` hands it back for the same review.

- On approval, what the copy changed in the text of the body, headers and footers becomes
  tracked changes, and so does a change to a paragraph's style, numbering, spacing, indents or
  alignment. So change only what you mean to. Fonts and style definitions are taken as they are;
  changes to notes, comments and a table's rows are taken as they are too: say so in the summary.
  The document's existing tracked changes are kept whatever the copy did with them.
- Say in the summary when the changes are to formatting only, since the review shows text.
- If the document changed after check-out, `check_in` merges and lists clashes. Settle one with
  `resolve_clash` only when the two changes plainly fit together and you can write a text that
  keeps both (`merged`), or one plainly stands (`live` or `mine`). Leave the rest to the lawyer,
  who settles them in Beagle, and say which you settled and how. Never check out because a
  document has tracked changes.
- A saved email's copy (.eml) can be changed and checked in like a Word document's.
