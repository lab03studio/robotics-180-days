# Setup learning history

## 2026-12-09 — course organization and first terminal operations

This record covers setup discussions, not completion of Day 001. Evidence comes from the learner's answers, reported actions, shared terminal output, and files inspected locally. Following a supplied command is recorded as guided practice, not independent mastery.

### Python output
- Attempt: predict `print("Hello, robotics!")`.
- Result: correctly said it would print the string `Hello, robotics!` before the assistant explained it.
- Follow-up: writing, running, and explaining a Python program independently remain untested.

### Commands and folders
- Initial difficulty: described the current directory as `cd` and expected that command to show the current location. Correctly expected a newly created relative-path folder to appear within the current directory.
- Guidance: distinguished `pwd` (show location) from `cd` (change location), then explained absolute paths, `mkdir -p`, `touch`, and `ls`.
- Demonstration: restated the expected directory tree after `mkdir -p materials days/day-001 student` and the addition of a file after `touch AGENTS.md`. Explained that spaces separate the items for `file` to inspect.
- Guided practice: navigation, folder/file creation, listing, reading with `cat`, identifying types with `file`, and copying documents with `cp -i`. The materials copies were subsequently visible in the project.
- Questions: what `ls` shows; whether `cat` works on directories or arbitrary file types; why pre-existing README/assets appeared; what directory permissions mean.
- Guidance: concrete command examples with each argument explained; distinguished existing contents from newly created items, and text display from file-type inspection. Permission meanings were explained but not tested.
- Follow-up: ask for a small objective requiring command selection, rather than assuming successful guided execution proves independent recall. Recheck `pwd`/`cd` and permissions when relevant.

### Filenames and file types
- Attempt: `file materials AGENTS.md`; terminal reported the directory and a missing file.
- Result: learner identified a different actual filename as the cause. The learner described a colon in the filename; later terminal evidence showed a case-changing rename. The precise original typo is uncertain, but the mismatch was correctly identified.
- Guidance: explained source/destination arguments to `mv -i`; learner reported completing the rename.
- Difficulty: expected an empty `.md` file to be reported as ASCII text.
- Guidance: distinguished the Markdown filename convention from the contents inspected by `file`; explained that a zero-byte file is reported as empty.
- Follow-up: independently identify a filename mismatch and explain extension versus content type. Do not mark the latter as resolved solely because an explanation was provided.

### Editing and saving
- Guided practice: opening files through `code`, pasting agreed text, and saving with Ctrl+S.
- Difficulty: asked whether closing the editor was sufficient. On an earlier inspection, AGENTS.md was still empty on disk despite drafting in the editor.
- Guidance: explained saving and the unsaved-change indicator. After the learner saved, reading the file confirmed the content.
- Result: subsequent saved AGENTS.md and COURSE.md edits were inspected successfully.
- Follow-up: verify independent creation/editing/saving when naturally needed; no need to repeat the instructions automatically after every edit.

### Git and publishing
- Learner reported creating a GitHub account and provided username `lab03studio` and repository name `robotics-180-days`.
- Discussed public publishing, repository description and attribution, local exclusions, and the difference between GitHub publishing and intended T3 cross-machine work.
- No independent staging, committing, remote configuration, or pushing was demonstrated in this setup session. Account creation is not evidence of those skills.
- Follow-up: introduce Git operations through actual work when the course needs them.

### Teaching preferences
- Learner repeatedly clarified that terminal work, writing code, and creating files are learning activities they want to perform themselves.
- Learner requested concise instructions, exact resource assignments, and adherence to the daily guide's existing phases; rejected invented lesson phases and unsolicited tasks during organization.
- Learner wants questions and hints before solutions, while unfamiliar terminology is explained rather than used as a guessing exercise.
- Learner prefers a high-level folder overview and separate current understanding/history records, so later revision can revisit earlier difficulties without loading every record.
- For skills recorded as independently demonstrated, give the desired outcome without the command unless asked.
- Learner writes X posts personally; discussion and technical fact-checking are welcome, generated post text is not.
- These preferences are directly stated. Their effectiveness should be assessed through subsequent learning results.

### Follow-up checks
- Course status: setup only; Day 001 not marked complete.
- No electronics wiring, powered hardware experiment, or independent program execution has been demonstrated here.
- Add dated follow-up findings below as skills are revisited; preserve this setup evidence.

## 2026-12-10 — file copying and Git preparation

- Independent construction: learner supplied a correct `cp` command with absolute source and destination paths, then reported confirming the copied document and checking its file type. No terminal output was supplied for that final check. This supports independent command construction and learner-reported execution.
- Difficulty: created `.gitignore` as a directory using `mkdir`, then initially saved rules in `gitignore` without the dot. Guided corrections led to a real `.gitignore`; its three exclusions were verified with Git.
- Learner reported another spelling correction by renaming; independent command choice was not established.
- Discussed options/flags and how `-i` behaves differently with copying, moving, and deletion. Understanding has not yet been independently tested.
- Guided Git operations: removed the icon from the index while retaining it locally, configured a project-local public author identity using a noreply email, and staged selected text files. These results were verified locally.
- No commit or push completed at this observation point. The initial branch commit still requires replacement before publication; materials remain unstaged.
