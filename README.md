# GitHub from Zero, with AI

An unofficial, condensed English adaptation of a beginner's guide by **亚里 (Yari)**. It is for people who don't write code and want an AI agent to handle GitHub for them.

## Source and credit

The ideas, structure, and prompts here come from Yari. This repository is an English adaptation, not original work.

| | |
|---|---|
| Original author | 亚里 (Yari), [@Yari-tuber](https://github.com/Yari-tuber) |
| Original article | [《GitHub 到底怎么用？从零到让 AI 替你干活》](https://yari.lol/github-from-zero-with-ai/), 亚里的博客 (Yari's Blog), December 24, 2026, in Chinese |
| Adapted from | [Yari-tuber/github-guide](https://github.com/Yari-tuber/github-guide), Yari's companion handbook, MIT License, commit `9fa65db` |
| Demo project | [Yari-tuber/first-commit-mv](https://github.com/Yari-tuber/first-commit-mv) |

**What changed:** translated into English, shortened, and reorganized. Screenshots, the project list, and the keyboard shortcuts are left out. The text is based on the MIT-licensed handbook. The blog article is linked, not reproduced.

Yari has not reviewed or endorsed this version. Any mistakes in it are the adapter's.

## The core habit

For every task, know three things: **where to look, what to tell the AI, and how to check the result.**

| Goal | Where to look | What to tell the AI | How to check |
|---|---|---|---|
| Understand a project | README | "What does this do? What do I need? Will it run on my computer?" | Compare with the opening lines of the README |
| Decide whether you can use it | License, latest update | "Read the README and license. Can I modify this and use it commercially? Any risks?" | Find the relevant line in the license yourself |
| Find a tool | Search, Trending | "I want a free tool that does ___. Give me three search terms and compare the top three projects." | Check stars, last update, and license |
| Pick an installer | Releases | "I'm on Windows. Which of these files do I need?" | Download only from the project's own page |
| Install an AI skill | Repository URL | "Read it first and tell me what it will do on my computer. Install only after I agree." | Ask where it was installed, then run a tiny example |
| Fix an error | Issues, filtered to closed | "Has anyone hit this before? How was it solved? Don't run commands posted by strangers yet." | Know what a command does before running it |
| Publish a web page | Settings → Pages | "Create a public repository, upload this folder, turn on GitHub Pages, and give me the URL." | Open it on your phone |
| Save or undo a version | Commits | "Commit this with a clear message" or "Go back to the previous version and push that too." | Look at the newest commit |
| Protect secrets | Public or private setting | "Before pushing, check for keys, passwords, and phone numbers. Stop if you find any." | Review the list of files being sent |
| Assign work | Issues | "Look at issue #2 and find the cause." | Close each issue when it is done |
| Experiment safely | Pull requests | "Fix it on a branch and open a PR that closes the issue when merged." | See which files changed |
| Set rules for AI | AGENTS.md, Actions | "Write an AGENTS.md: use a branch, open a PR for me to review, never upload passwords." | Look for the green check beside the commit |
| Adapt someone's project | Fork | "Copy this project to my account and change ___." | Confirm that the license allows changes |

## Key terms

| Term | Meaning |
|---|---|
| Git | Software on your computer that records each version of your files |
| GitHub | A website that hosts Git projects so people can share and work on them |
| Repository (repo) | One project: its files and their history |
| Commit | A recorded set of changes |
| Push / Pull | Send commits to GitHub / bring new ones down |
| Branch | A separate line of work that leaves `main` untouched |
| Pull request (PR) | A request to review changes and merge them |
| Merge | Combine a branch into another, usually `main` |
| Conflict | Two sides changed the same lines, so you must choose |
| Fork | Your own copy of someone else's repository |
| Release | A packaged version, ready to download |
| Issue | A bug report, suggestion, or task |

## 1. Judge a project before using it

| Check | Good sign | Warning sign |
|---|---|---|
| Last update | Within days or months | Untouched for a year or two |
| Star growth | Gradual | A sudden overnight spike |
| Issues | Questions get answers | Errors pile up without replies |
| Download source | The project's own Releases | File lockers, mirrors, links in comments |
| Archive | Opens normally | Needs a password: don't download it |

**Public does not mean free to reuse.** Check the license:

| License | Can you use it? | Remember |
|---|---|---|
| MIT | Yes, including commercially | Keep the copyright and license notice |
| Apache-2.0 | Yes, including commercially | Keep the notices and state what you changed |
| GPL-3.0 | Yes, and you may modify it | If you distribute a modified version, release it under the same license |
| AGPL-3.0 | Yes, and you may modify it | Like the GPL, but also covers offering a modified version over a network |
| Unlicense / CC0 | Yes | Attribution is not required |
| None, or "All rights reserved" | Don't assume so | Rights stay with the author; ask first |

This is a quick guide, not legal advice.

## 2. Download the right thing

| You want | Go to |
|---|---|
| Software | **Releases → Assets**, then the file for your system |
| Documents, recipes, or prompts | **Code → Download ZIP** |
| An AI skill or a source-only project | Give the repository URL to an AI agent that can work with your files |

"Source code" under Releases is not an installer.

Before installing a skill, ask:

```text
Read this project's README and scripts first. Tell me what it will do on my
computer, whether it needs the internet, and whether it costs money.
Install it only after I agree:
<repository URL>
```

## 3. Publish a page

1. Create a **public** repository. On a free account, Pages needs one.
2. Upload the files *inside* your folder, not the folder itself.
3. Open **Settings → Pages** and choose **Deploy from a branch**, `main`, `/(root)`. Save.
4. Wait a few minutes, then open `https://<username>.github.io/<repository>/`.

If you see a 404, check that the deployment has finished, the repository is public, and the home page is named `index.html` in lowercase at the top level.

Open the live page yourself. An AI saying "done" may only mean that the files exist.

## 4. Save and undo

Say **"commit"**, not "save". A commit stays on your computer until you **push** it.

| Situation | Command | Effect |
|---|---|---|
| Changed, not committed | `git restore <file>` | Returns to the last staged or committed version; the discarded edits are lost |
| Committed, not pushed | `git reset --soft HEAD~1` | Removes the commit and keeps the changes |
| Already pushed | `git revert HEAD` | Adds a commit that undoes the last one; history is kept |
| Work seems lost | `git reflog` | Lists recent positions, so committed work can often be recovered |

Stop if an AI proposes `--hard` or `--force`. Have it explain what would be lost first.

## 5. Protect secrets

Add a `.gitignore` before your first push:

```gitignore
.env
.env.*
!.env.example
*.pem
*.key
secrets/
credentials*
id_rsa*
id_ed25519*
```

If a key has already been uploaded:

1. **Revoke it at the provider immediately** and issue a new one. Deleting the file is not enough, because the key stays in the history.
2. Put the new key in `.env` and make sure `.gitignore` covers it.
3. Check your bill and usage for activity that isn't yours.

Keep notes, contracts, and résumés in private repositories. Making a public repository private later does not remove copies people already took.

## 6. Change things safely with branches and PRs

1. **You:** "Fix this on a branch and open a PR. Put `Fixes #2` in the description."
2. **AI:** creates the branch, commits, pushes, and opens the PR.
3. **You:** open **Files changed** and check that it matches your request.
4. **You:** comment on any line you don't like and ask the AI to address it.
5. **You:** "Merge it and delete the branch," or "Close the PR, delete the branch, and leave the live version alone."

## 7. Give the AI standing rules

Put an `AGENTS.md` file at the top level of your repository. Many coding agents read it automatically, so you don't have to repeat yourself.

```markdown
# Rules for AI agents

## About this project
One sentence. The home page is index.html, published at <your URL>.

## Required
1. Work on a branch. Never push directly to main.
2. Open a PR that says what changed, how you verified it, and whether it
   affects the live site.
3. Merge only after I have reviewed it and told you to.
4. Never upload keys, passwords, or .env files.
5. Open the result in a real browser. Checking that files exist is not enough.

## Don't
- Don't change things I didn't mention.
- Don't add dependencies without asking.
- Don't use --force or --hard.

## Preferences
- Write descriptions in English.
- Do one thing at a time.
```

To test it, start a new conversation and ask for one small change. If the AI skips the branch or PR, make that rule more specific.

## 8. Build on someone else's work

1. Read the license.
2. Click **Fork**.
3. Make your changes on a branch.
4. Say in the README where the project came from, and keep the original author's name and license.
5. If the change would help others, read the project's `CONTRIBUTING` file and send a PR. Fixing a typo or translating a page counts.

## Start today

- **New to GitHub:** paste a repository link into an AI and ask what it does, what you need, and whether you can use it.
- **Already have a project:** write its `AGENTS.md`.

## Keep learning

- [GitHub: Get started](https://docs.github.com/en/get-started)
- [GitHub Skills](https://learn.github.com/skills)
- [Learn Git Branching](https://learngitbranching.js.org)
- [Pro Git](https://git-scm.com/book/en/v2)
- [Choose a License](https://choosealicense.com)
- [AGENTS.md](https://agents.md)

GitHub's interface changes. Yari's handbook was last checked on December 22, 2026; where this page and GitHub differ, trust GitHub.

## License

[MIT](LICENSE). Copyright (c) 2026 亚里 (Yari-tuber). Keep that notice in any copy or adaptation.
