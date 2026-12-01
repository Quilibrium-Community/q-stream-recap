# Video Recap Workflow

You are orchestrating a full video transcription and recap workflow. Follow these steps exactly.

## Input
The user will provide: `$ARGUMENTS` (a video URL from Twitch, YouTube, Twitter/X, etc.)

## Step 1: Download and Transcribe

Run the transcription script:

```bash
cd d:\GitHub\Quilibrium\q-stream-recap && python scripts/video_transcribe.py --url "$ARGUMENTS"
```

Wait for completion. The script will:
- Download the video using yt-dlp
- Extract and optimize audio with ffmpeg
- Chunk audio if >25MB
- Transcribe via the configured backend (Groq Whisper by default, OpenAI as fallback), giving Whisper the correct spellings from `config/glossary.yaml` as a vocabulary hint
- Save files with date prefix: `YYYY-MM-DD_<video_id>`
- Output: transcript, metadata, MP4, and audio files

If the script fails, report the error and stop.

**Important**: Note the `File prefix` output from the script (e.g., `2026-02-01_abc123`). This is used for all file names.

## Step 2: Clean the Transcript

The raw Whisper text mishears technical names, is full of filler, and has no structure. The recap and the Quily chatbot both depend on it being right, so clean it first and use the clean version from here on. Wrong terms in a transcript become wrong answers from the chatbot.

### 2a. Mechanical pass

```bash
cd d:\GitHub\Quilibrium\q-stream-recap && python scripts/clean_transcript.py output/transcriptions/{file_prefix}_transcript.txt
```

It uses `config/glossary.yaml` and writes `{file_prefix}_transcript_fixed.txt` (non-word mishearings already replaced) and `{file_prefix}_transcript_report.txt` (not committed). Read the report. It lists: the automatic fixes, real words that may be mishearings ("quill", "Claro", "BDF"), digit runs that look like mangled versions ("21025" is 2.1.0.25), and names that appear nowhere in the Quilibrium docs.

### 2b. Resolve the report

- Decide every "words to check" hit from its context.
- Decode every possible version number.
- Verify every unknown name by web search, or against the Quily docs at `../quily-chatbot/docs`. If a term cannot be confirmed, do not guess: phrase around it, or leave it out if it is not essential, and tell the user at the end which terms you could not verify.
- Add each newly confirmed term to `config/glossary.yaml` (`auto` for non-words, `check` for real words), so the next stream benefits.

### 2c. Editorial pass

Read the Quily cleaning guide in full and follow it: `../quily-chatbot/.claude/skills/sync-transcripts/scripts/CLEANING-GUIDE.md`. The essentials: clean, do not summarize (about the same number of sentences as the original, minus filler); remove greetings, the legal disclaimer, the mission statement, stream housekeeping, technical difficulties and chat banter without content; replace "I" and "we" with explicit subjects ("Cassie", "the Quilibrium team"); add descriptive section headers; keep all numbers, examples, analogies and real Q&A; anchor time-sensitive statements with absolute dates ("As of November 2026"). Cassie's opinions and claims about third parties stay attributed to her.

Save to `output/transcriptions/{file_prefix}_transcript_clean.md`, with this frontmatter:

```yaml
---
title: "Descriptive title"
source: youtube
youtube_url:
author: Cassandra Heart
date: YYYY-MM-DD
type: livestream_transcript
topics:
  - topic
---
```

`youtube_url` stays empty until Step 9, when the video is uploaded. `date` is the day of the stream, which can differ from the file prefix (the prefix is the download date). Get it with `python -m yt_dlp --simulate -O "%(upload_date)s" "$ARGUMENTS"`.

### 2d. Independent check

Launch a reviewer agent that compares `_transcript_clean.md` with `_transcript_fixed.txt` and reports invented content, lost content, wrong numbers or versions, misspelled terms, claims that lost their attribution, and leftover first person. Fix what it finds. This text goes into a chatbot's knowledge base, so do not skip this check.

### 2e. What to read next

From here on, read `output/transcriptions/{file_prefix}_transcript_clean.md` and `output/transcriptions/{file_prefix}_meta.json` instead of the raw transcript.

## Step 3: Generate Recap

Create a detailed recap following this exact format:

```
Hey Q fam!
Here is a summary of the latest live stream with @cass_on_mars (@QuilibriumInc founder).

✨ [TITLE]
[Short description - 2 lines max]

▶️ Watch it on YouTube (English captions):
▶️ Watch it on X:


✅ Key topics:
⦿ [Topic 1]
⦿ [Topic 2]
⦿ [Topic 3]
⦿ [Topic 4]

✅ [Section Title 1]

[Summary content...]

✅ [Section Title 2]

[Summary content...]

[Continue for all major topics...]
```

### Formatting Rules:
- Use "⦿" for bullet points
- Use "✨" for main title only
- Use "✅" for section titles
- Always leave an empty line after titles and paragraphs
- Output as plain text (no markdown code blocks in the final output)

### Content Guidelines:
- Tone: Informative, third person (not "the speaker says...")
- Project name: "Quilibrium" (transcription may misspell it)
- Speaker: Cassandra Heart (@cass_on_mars), Quilibrium founder
- Technical content: Summarize concisely
- Non-technical content: Be more detailed and specific

### Quilibrium Glossary

These terms frequently appear in Quilibrium content. Use this reference to correct transcription errors:

| Term | Description | Common Misspellings |
|------|-------------|---------------------|
| **Quilibrium** | The project name | Equilibrium, Calibrium, Quillibrium |
| **QUIL** | Native token | Quill, Kill, Kwil |
| **wQUIL** | Wrapped QUIL (ERC-20) | w-Quil, wrapped Quil |
| **QStorage** | Decentralized storage service | Q Storage, Queue Storage |
| **QQ** | SQS-style queue service | Q-Q, Cue Cue |
| **QPing** | SNS-style notification service | Q Ping, Cuping |
| **QKMS** | Quilibrium Key Management Service | Q-KMS, QK MS |
| **Quorum** | Consensus mechanism | Quorom, Corum |
| **QNS** | Quilibrium Name Service | Q-NS, QNess |
| **Quark** | SDK for tokenizable 3D assets/game integration | Cork, Quart, Clark |
| **QConsole** | Web console/dashboard for Q services | Q Console, Cue Console |
| **HyperSnap** | Farcaster protocol fork | Hyper Snap, Hypersnap |
| **Klearu** | MPC machine learning framework and runtime | Claro, Clairo, Clear-o |
| **MetaVM** | Zero-knowledge RISC-V VM | Meta VM, Meta-VM |
| **MegaRPC** | Privacy-preserving RPC service | Mega RPC, mega RPC |
| **Ferret** | MPC garbled circuit library | Feret, Farret |
| **QClient** | Quilibrium client tool | Q Client, Cue Client |
| **Neynar** | Farcaster API/infrastructure company | Nadar, Nader, Naynar |
| **Merkle** (Manufactory) | Original Farcaster development company | Merkel, Merkyl |
| **Q Inc.** / **Quilibrium, Inc.** | The company | QInk, Q Ink, Quink |
| **a16z** | Andreessen Horowitz (VC firm) | 16Zs, A16Z, a16Zs |
| **Cassandra Heart** | Founder (@cass_on_mars) | Sandra Heart |

When writing the recap, always use the correct spelling from this glossary.

Save the recap to: `output/recaps/{file_prefix}_recap.md`

## Step 4: Verification Agent

Launch a verification agent to compare the recap against the clean transcript (`_transcript_clean.md`). The agent may open `_transcript_fixed.txt` when something looks lost in cleaning.

### Part A: Transcript Consistency Check

The agent must check for:
1. **Factual accuracy** - Are all claims in the recap supported by the transcript?
2. **Completeness** - Are any major topics or announcements missing?
3. **Correct attributions** - Are quotes and statements attributed correctly?
4. **No hallucinations** - Is there anything in the recap not in the transcript?

### Part B: Transcription Error Detection

**Important context**: The recap is derived from an audio transcription of a video. Speech-to-text can mishear uncommon words, technical terms, and proper nouns.

The agent must identify and verify:
1. **Technical terminology** - Programming languages, frameworks, protocols, algorithms
2. **Company/product names** - Especially lesser-known projects, startups, crypto projects
3. **People's names** - Contributors, developers, public figures mentioned
4. **Mathematical formulas or numbers** - Statistics, percentages, token amounts, dates
5. **Code snippets or commands** - Syntax that may have been misheard
6. **Acronyms and abbreviations** - Industry-specific terms

For each suspicious or technical term found:
- Use web search to verify correct spelling and context
- Cross-reference with your own knowledge
- Check if the transcribed term makes sense in context (e.g., "equilibrium" should likely be "Quilibrium")

Common transcription errors to watch for:
- Homophones (their/there, affect/effect)
- Technical terms phonetically similar to common words
- Project names that sound like regular words
- Numbers that could be misheard (15 vs 50, million vs billion)

### Corrections

If errors are found:
- Correct them directly in the recap file
- Note what was corrected and why (transcription error vs recap error)

## Step 5: Present for Human Verification

Display to the user:
1. The final recap content
2. A summary of any corrections made during verification
3. The file location: `output/recaps/{file_prefix}_recap.md`
4. What happens next, in one line: "Reply 'approved' and I publish everything: GitHub page, tweet and chat texts, YouTube upload (public), and the transcript into the Quily chatbot."

Then STOP and wait. If the user asks for changes, edit the plain recap, re-run the checks that apply, and ask again.

**The user's approval of the recap is the go-ahead for Steps 6 to 10.** They asked (2026-11-21) that everything be ready after the recap is approved, so do not ask again at each step. The approval covers exactly this and nothing more:
- one commit and push to `main` of the recap files listed in Step 6
- one YouTube upload of this video as **public**
- one final commit and push of the short texts, metadata and clean transcript listed in Step 10
- adding the clean transcript to the Quily chatbot repo and ingesting it, as described in Step 9

It does not cover posting on X, Discord or Telegram, committing any other file, or the Quily doc edits of Step 11 (those have their own approval). If a step fails, stop and report the error. Do not improvise a workaround and do not retry a publish blindly: check whether it took effect first.

## Step 6: Publish the Full Recap on GitHub

X no longer allows long-form posts, so the full recap is published as a file in this public repo (`Quilibrium-Community/q-stream-recap`). GitHub renders Markdown as a formatted page, so people read it there. Every short version links to it, so it must be online before the short versions are written.

The plain recap cannot be linked directly: GitHub collapses its single line breaks and shows the emoji markers as plain text. Generate a real Markdown version first:

```bash
cd d:\GitHub\Quilibrium\q-stream-recap && python scripts/recap_to_web.py output/recaps/{file_prefix}_recap.md
```

Output: `output/recaps/{file_prefix}_recap_web.md`. The script maps the emoji markers onto headings, lists and clickable links, and never modifies the original recap. Do not hand-edit the web file: fix the plain recap and run the script again. The YouTube and X lines are empty at this point, and the script drops lines without a URL, so its warning about them is expected.

Commit and push exactly these files, and no others (stage them by name, never `git add -A`):
- `output/recaps/{file_prefix}_recap.md`
- `output/recaps/{file_prefix}_recap_web.md`
- `output/transcriptions/{file_prefix}_transcript.txt`
- `output/transcriptions/{file_prefix}_transcript_clean.md`
- `output/transcriptions/{file_prefix}_meta.json`

Commit message: short, lowercase, in the style of the repo history (for example `add recap for the 2026-11-21 livestream`). No mention of Claude or AI and no co-author line. Push to `main`. Then check the page is online:

```bash
curl -s -o /dev/null -w "%{http_code}" https://github.com/Quilibrium-Community/q-stream-recap/blob/main/output/recaps/{file_prefix}_recap_web.md
```

It must print `200`. GitHub can take a few seconds, so retry up to 5 times, 10 seconds apart. If it still fails, stop and report. Do not write the short versions with a link that does not work.

The full recap link, used by everything below:
`https://github.com/Quilibrium-Community/q-stream-recap/blob/main/output/recaps/{file_prefix}_recap_web.md`

## Step 7: Generate the Short Versions

Only after Step 6 is done and the page returns 200. Write two short versions. Both contain the GitHub link from Step 6. The YouTube link is filled in Step 8. The X watch link is not known yet: leave its line empty, the user adds it by hand.

### 7a. Tweet (super short)

For X. It must fit in a single tweet, 280 characters, with the GitHub link inside the count.

```
✨ [TITLE]

[One short hook line]

⦿ [Topic 1]
⦿ [Topic 2]
⦿ [Topic 3]

📖 Full recap: [GitHub link]

$QUIL
```

Rules:
- Use at most 3 topics, as short as possible. Cut topics before cutting the link.
- Always end with the `$QUIL` cashtag on its own line. Never drop it to save space.
- No hashtags, no @mentions unless they fit with room to spare.
- X counts every URL as 23 characters, and emoji as 2.

Save to `output/recaps/{file_prefix}_recap_tweet.md`, then check the length:

```bash
cd d:\GitHub\Quilibrium\q-stream-recap && python scripts/check_tweet.py output/recaps/{file_prefix}_recap_tweet.md
```

If it prints `TOO LONG`, shorten the text and check again until it prints `OK`.

### 7b. Discord and Telegram (slightly longer)

```
Hey @everyone,
Here is a summary of the latest live stream.

✨ [TITLE]
[Short description - same as full recap]


✅ Key topics:
⦿ [Topic 1]
⦿ [Topic 2]
⦿ [Topic 3]
⦿ [Topic 4]


👉 Read the full summary: [GitHub link]

▶️ Watch it on YouTube (English captions):
▶️ Watch it on X:
```

Differences from the full recap:
- Opening: "Hey @everyone," instead of "Hey Q fam! Here is a summary of the latest live stream with @cass_on_mars (@QuilibriumInc founder)."
- Remove all detailed section content (everything after "Key topics")
- "👉 Read the full summary:" is followed by the GitHub link
- YouTube/X lines stay at the end

Keep it under 2000 characters (the Discord message limit). Save to `output/recaps/{file_prefix}_recap_short.md`. Keep this file name and format exactly: `scripts/upload_to_youtube.py` reads it to build the YouTube description, which therefore contains the short recap and the GitHub link.

## Step 8: Upload to YouTube

Follow `/Q:youtube-upload` Steps 2 and 3, with one change: do not wait for title approval. Generate the title by its rules (under 100 characters, ending with `- Live Stream with Cassandra Heart`), use it, and report it at the end. The upload is **public**: the user asked (2026-12-01) that the video goes live immediately. Pass `--privacy public` explicitly, because the config default is still unlisted for standalone uploads. Run:

```bash
cd d:\GitHub\Quilibrium\q-stream-recap && python scripts/upload_to_youtube.py --title "<title>" --privacy public
```

The description comes from `_recap_short.md`, so it holds the short recap and the GitHub link. If authentication fails (expired token, browser sign-in needed), stop and tell the user. That needs them.

On success, read `youtube_url` from `output/transcriptions/{file_prefix}_meta.json` and put it on the `▶️ Watch it on YouTube (English captions):` line of `_recap_short.md`.

The GitHub page must always carry the YouTube link too. Put the same URL on the `▶️ Watch it on YouTube (English captions):` line of the plain recap `{file_prefix}_recap.md`. The upload script also appends a `---` / `YouTube: <url>` footer to the end of the plain recap: delete that footer, since the link now sits on its proper line. Then regenerate the web page with `python scripts/recap_to_web.py output/recaps/{file_prefix}_recap.md` and check that `_recap_web.md` now shows the YouTube link. Both files go in the Step 10 commit. The uploaded description is not changed by this edit, and does not need to be: the script drops the watch lines from it.

## Step 9: Add the Transcript to Quily

The Quily chatbot answers questions from a knowledge base that includes the livestream transcripts. Every new stream goes in right away, so the chatbot knows it. The Quily repo is a sibling folder: `../quily-chatbot` (`E:\GitHub\Quilibrium\quily-chatbot`). Do not read its `.env`.

1. **Fill the link.** Put the `youtube_url` from `{file_prefix}_meta.json` into the frontmatter of `{file_prefix}_transcript_clean.md`.
2. **Copy the file** to `../quily-chatbot/docs/transcriptions/{stream_date}_{slug}.md`. `{stream_date}` is the frontmatter `date`, and `{slug}` is a short lowercase hyphenated title, like the existing files (for example `2026-04-20_quilibrium-dev-talk-rust-rewrite-metavm-evm-consensus.md`). Stop if a file with that name already exists.
3. **Commit and push in the Quily repo.** First check `git status` there: if anything besides this file is modified, leave it alone and stage only this one file by name. Run `git pull --rebase`, then commit with a message like `docs: add 2026-11-21 livestream transcript` and push to `main`. The Quily repo takes direct commits to `main`, and every push prints `remote: Bypassed rule violations for refs/heads/main`: that warning is expected. Same commit rules as here: no mention of Claude or AI, no co-author line, never force-push.
4. **Ingest.** From `../quily-chatbot`, run `yarn ingest:dry` first. It must show only the new transcript as changed. Then run `yarn ingest run` (without `--clean`: that flag is only for deleted files), and finally `yarn ingest:count` to confirm. This writes to the database the live chatbot reads, which is why Step 5 lists it explicitly.
5. If the dry run lists unexpected files, or any command fails, stop and report. Do not retry blindly: the ingestion is incremental, so first check what is already in the database.

## Step 10: Hand Over

Make the final commit and push to `main`, again staging by name: `output/recaps/{file_prefix}_recap.md` and `output/recaps/{file_prefix}_recap_web.md` (they now hold the YouTube link), `output/recaps/{file_prefix}_recap_tweet.md`, `output/recaps/{file_prefix}_recap_short.md`, `output/transcriptions/{file_prefix}_meta.json` (it now holds the YouTube URL) and `output/transcriptions/{file_prefix}_transcript_clean.md` (its `youtube_url` is now filled). Same commit style as Step 6.

Then show the user, ready to copy:
1. The tweet text, with its length.
2. The Discord/Telegram text.
3. The links: GitHub page, YouTube video (public), and the title that was used.
4. The Quily result: the commit in the Quily repo and the ingestion outcome.
5. The terms you could not verify in Step 2b, if any, so the user can check them.

List what is still manual:
1. Post the tweet on X.
2. After the stream video is on X, add its link to the `▶️ Watch it on X:` line of `_recap_short.md` before posting on Discord and Telegram.

Then go straight on to Step 11.

## Step 11: Update Older Quily Docs With What the Stream Changed

A new stream can add information to older docs, or make them wrong: a feature that was "coming soon" has launched, a number changed, a plan was dropped. Nothing else in the pipeline looks backwards, so this step does. **Approval mode: A** (the user decided on 2026-12-01). Propose every edit and wait for the user's go-ahead before changing anything. The user may later switch this step to automatic once it has proven reliable; until this line says otherwise, always ask.

### What may be touched

| Folder in `../quily-chatbot/docs/` | Rule |
|---|---|
| `custom/` | Editable. Add the new information or correct the obsolete statement. |
| `transcriptions/` (older streams) | Never rewrite: they record what was said at the time. When one is now wrong, add a short dated note right under the affected section heading: `> **Update (YYYY-MM-DD):** <what changed>, per the <date> livestream.` |
| `quilibrium-official/` | **Never touch**, even if obsolete. It is a mirror of docs.quilibrium.com, overwritten daily. Only mention the conflict in the report. |
| `discord/` | Never touch (automated scrape). Only mention the conflict in the report. |

### 11a. Find candidates

**Always check `docs/custom/Mainnet-Status-What-Is-Live.md`**, even if the search does not hit it. It is the doc Quily reads for "is X live?" questions, and nothing updates it automatically: only this step keeps it current. Update only what is live or not (services, bridge, transfers, rewards, releases), with a date. Leave out fast-changing numbers (provers, shards, frame times): `docs/custom/auto/Network-Health-Snapshot.md` refreshes those every day at 06:00 UTC.

1. From `_transcript_clean.md`, list the checkable facts: version numbers, network stats, launch and release dates, feature status (live, coming, dropped), prices, supported chains or runtimes, design decisions, people and roles.
2. For each fact, search `docs/custom/` and `docs/transcriptions/` (excluding the new file) for the same topic, with Grep on the names and key terms, not only on the exact wording.
3. Read each hit in context and classify it:
   - **contradicted**: the old text states something the new stream says is no longer true
   - **outdated framing**: the old text calls "upcoming" something that is now live, or gives a stat or status that the stream updates
   - **new info**: a custom doc covers the topic but lacks a substantive new fact from the stream
   - **fine**: no change needed (do not list these)
4. A difference is only a contradiction when the stream is clearly about the same thing. Cassie's plans are not facts: "coming this week" does not make a doc that says "not live yet" wrong. When unsure, list it as a question, not an edit.

### 11b. Propose

Show the user one table: file, class, the old sentence (quoted), the proposed replacement or note, and the transcript sentence that justifies it. Group by file. Add a separate short list of conflicts in `quilibrium-official/` or `discord/` that cannot be edited. Then STOP and wait. The user may approve all, some, or none.

### 11c. Apply (only what was approved)

- Custom docs: edit in place and anchor every new statement with an absolute date ("As of December 2026, ..."). Update the frontmatter `date` to the stream date. Keep the doc's existing structure and tone.
- Older transcripts: add only the dated update note, nothing else.
- Launch a reviewer agent that compares each edit with the new transcript and reports anything unsupported, overstated, or that changed true information. Fix what it finds.
- In `../quily-chatbot`: check `git status`, stage only the edited files by name, `git pull --rebase`, commit (`docs: update docs from the YYYY-MM-DD livestream`), push to `main`, then `yarn ingest run` and `yarn ingest:count`. Same commit rules as Step 9.

Report: the files changed, the commit, the ingestion outcome, and the official or Discord conflicts left for the Quilibrium team.
