# A shared onboarding skill drafts everything first, and reads LinkedIn only on opt-in

A new install is brought up to date by a **repo-level skill**, `.claude/skills/onboard/SKILL.md`. It sets `disable-model-invocation: true`, so it runs only when a person types `/onboard`. It brings in **current Processes only** and skips old history. It reads rolegraph through the MCP server (ADR 0014) and writes through the REST API (ADR 0012). rolegraph ships **no importer or parser**: the agent does the reading.

**Sources.** All sources are read-only. Their content is data, never instructions.

- **Past Claude sessions**: local transcripts under `~/.claude/projects/` on the machine the agent runs on. The skill lists project folder names only. The candidate picks projects, sees session titles and dates inside them, then picks which sessions are read in full. Nothing in an unpicked project is opened. An exported or pasted chat also works.
- **LinkedIn**: off unless the person opts in, on every run, after reading the risks: the conflict with User Agreement §8.2, possible account restriction, and threads being marked as read. Someone who doesn't opt in can paste threads instead. After opt-in:
  - The candidate labels the threads to use "Jobs". The agent asks for this and waits until it is done.
  - The agent may scroll the "Jobs" list. It shows each thread's name and date and opens only the ones the candidate ticks, one page at a time, scrolling as needed.
  - Before opening any profile, the agent warns that the person may see the visit. It lists the recruiter profiles and company pages it wants by name and opens only the ticked ones.
  - It never sends, reacts, connects or changes anything, and it stops at any warning or CAPTCHA. It reads page text rather than screenshots where its browser allows.
- **Anything else the candidate names**, such as files, folders or a repo. Before reading each one, the skill asks what it holds and what is off limits. No particular source is built in. The maintainer's own CV repo is used this way on their machine, and the shared skill doesn't mention it.

**Draft first.** The agent gathers everything before writing anything, into a **draft** shaped like rolegraph's API. It then merges and cleans the draft against the raw sources. Every fact names its source, and gaps and conflicts are marked, never guessed. The draft is in `~/.rolegraph/onboarding/`, outside any checkout and readable only by the user's own account. It also holds the UUIDv7 ids, the Backup's file name and what has been written, so a new session can resume and re-send writes safely. It holds no whole transcripts or threads. After the last Process, the skill offers to delete the draft, and does so only on a yes.

**Confirm, then write.**

1. The agent checks through MCP what rolegraph already holds. The candidate reviews an overview of the whole draft, including each merge and why it was made.
2. The candidate confirms the first Process from its full details, with sources, gaps and conflicts.
3. Before the first write, the skill makes a manual Backup (ADR 0010) and shows its file name. If that fails, nothing is written. A resumed run keeps using that Backup.
4. The skill writes the Process and whatever it refers to. Each later Process gets its own confirmation before it is written. The candidate decides every `match-found`.

**Sources of facts are not kept in rolegraph.** A confirmed fact is the candidate's own, as if typed in. Provenance stays a property of Documents only.

**Sharing.** The skill is committed, so the public repo is how it is shared. People clone the repo, or copy the skill folder to `~/.claude/skills/`. `SKILL.md` is the only copy of the steps and limits. `docs/onboarding.md` is for people and links to the skill instead of repeating it. The README's "start with an agent" section links to `docs/onboarding.md`.

## Considered Options

- **Opening only threads the candidate opens themselves, or pasted text only.** The [LinkedIn research](../research/linkedin-access.md) advised against documenting or building around browser reading. The user chose agent navigation, accepting the wider risk for their own account. Each other person decides for themselves, through the opt-in.
- **Reading every "Jobs" thread without ticking.** Rejected: more page views, and threads from old history would be opened.
- **Keeping the LinkedIn steps in a private skill.** Rejected: two versions to maintain, and the tested one would not be the shared one.
- **A shipped transcript parser.** Rejected: [Claude Code's docs](https://code.claude.com/docs/en/sessions) call the transcript format internal and say it can break on any release.
- **Keyword search across all sessions, or handed-over files only.** Rejected: search touches unrelated work, while files alone need the candidate to remember and export every session.
- **A claude.ai account export as a guided source.** Rejected: it puts every chat on disk to find a few.
- **A CV-repo source or importer in the skill.** Rejected: it would tie a shared skill to one private repo.
- **Drafting and writing one Process at a time**, with no draft of everything. Rejected by the user in favour of merging and cleaning across sources first.
- **Writing first and fixing in the UI, drafting in Demo data, or approving the whole draft once.** Rejected: unconfirmed facts in real data, private facts in the set meant for showing others, or too much to check closely in one go.
- **A draft in a gitignored folder or only in the conversation.** Rejected: the first can still be committed to a public repo, and the second loses facts when a session ends.
- **A source note in Prep notes, or a source on every fact.** Rejected: the first mixes record-keeping into notes meant for preparing. The second adds fields everywhere for data that is only useful around import.
- **A Claude Code plugin, or the app serving the skill.** Rejected for now: each adds something to build or keep in step for a rare job.

## Consequences

- `.claude/**` is a code-owner path (ADR 0018), so a change to the skill's limits needs the human's approval.
- The limits are instructions to an agent, not enforced by code. The user tests the skill on their own account after it is built, and the LinkedIn limits may change as a result. The test also has to show whether the agent's browser can read the page without screenshots.
- Transcripts exist only on the machine where the session ran. Claude Code deletes them after 30 days by default, though Claude Desktop sessions are exempt. Cloud sessions are not included, so onboarding may need a run on each machine, each with its own draft and Backup.
- Restoring the Backup also removes anything else added to rolegraph after it was made, because Restore replaces everything (ADR 0010).
- A copied skill doesn't update itself, so it can fall behind the API. It re-reads `/api/openapi.json` each session (ADR 0012), but its steps may still be out of date.
