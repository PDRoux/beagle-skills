# Beagle for Claude

Skills that teach Claude how to work with Beagle, a law
firm's matters on the user's own computer, through Beagle's tools for Claude Desktop:

- **beagle**: choosing a matter, researching and citing its documents, the matter's AI context
  summary, tasks and Microsoft Planner, meeting notes, contacts, email, folders, tags, bundles,
  scans and law research.
- **beagle-drafting**: drafting and editing Word documents with tracked changes, and the firm's
  templates, clauses and playbooks.

## Add it to Claude

1. In Claude (Claude Desktop or claude.ai), open **Customize → Plugins**.
2. Click **Add → Add marketplace**, choose **Add from a repository** and enter
   `PDRoux/beagle-skills`.
3. Add the **beagle** plugin.

In Claude Code: `/plugin install beagle --marketplace PDRoux/beagle-skills`.

The skills need Beagle running and connected to Claude Desktop (Beagle's **Settings → Advanced
settings → Claude Desktop → Connect Claude Desktop**).

This repository is published from Beagle's own release: don't edit it by hand.
