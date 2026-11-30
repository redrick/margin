# margin-gui: the desktop app

[← margin](../README.md) · [the terminal viewer](tui.md)

margin-gui is margin in a desktop window. You add your repositories once, move between them, their
worktrees and branches in a sidebar, and read the review with the agent working in a terminal at
the bottom of the same window. It needs no tmux.

It reads and writes the same review files as [margin-tui](tui.md), so you can start a review in one
and go on in the other.

**Contents:** [Install](#install) · [Finding what to review](#finding-what-to-review) ·
[Reading a review](#reading-a-review) · [The agent](#the-agent) ·
[Answers to your comments](#answers-to-your-comments) · [Settings](#settings) · [Keys](#keys) ·
[Differences from margin-tui](#differences-from-margin-tui) · [Building](#building)

## Install

You need git and an agent CLI: [Claude Code](https://docs.claude.com/en/docs/claude-code)
(`claude`, the default), Codex, Gemini CLI, OpenCode, or any other agent that takes an initial
prompt and can run shell commands.

Download `margin-gui` for your system from the
[releases](https://github.com/redrick/margin/releases), or build it with Go 1.21 or newer (Go fetches
the toolchain it needs by itself). Building needs a C compiler, and on Linux you pick the toolkit
with a build tag. A Linux build without `-tags gtk3` or `-tags gtk4` stops with
`undefined: margin_gui_on_linux_needs_tags_gtk3_or_gtk4`.

GTK 3 with WebKitGTK 4.1 is the one to use, and the one the Linux release binary is built with:

```sh
# Debian, Ubuntu:  sudo apt install build-essential libgtk-3-dev libwebkit2gtk-4.1-dev
# Fedora:          sudo dnf install gcc gtk3-devel webkit2gtk4.1-devel
# Arch:            sudo pacman -S base-devel gtk3 webkit2gtk-4.1
go install -tags gtk3 github.com/redrick/margin/cmd/margin-gui@latest
```

GTK 4 with WebKitGTK 6 builds too, but avoid it on X11:

```sh
# Debian, Ubuntu 24.04+:  sudo apt install build-essential libgtk-4-dev libwebkitgtk-6.0-dev
# Fedora:                 sudo dnf install gcc gtk4-devel webkitgtk6.0-devel
# Arch:                   sudo pacman -S base-devel gtk4 webkitgtk-6.0
go install -tags gtk4 github.com/redrick/margin/cmd/margin-gui@latest
```

Under X11 the GTK 4 build handles pointer input one event at a time. A TrackPoint sends a steady
stream of small scroll events, and probably so do touchpads and high-resolution wheels. On a busy
machine the window falls behind them: scrolling stutters, and the window can stop responding for
several seconds until it catches up. The GTK 3 build scrolls smoothly under the same load.

On macOS no tag is needed:

```sh
xcode-select --install
go install github.com/redrick/margin/cmd/margin-gui@latest
```

Then add it to your desktop's applications, so it starts from the launcher or the Dock like any
other app:

```sh
margin-gui --install      # Linux: a launcher entry and icon; macOS: ~/Applications/margin.app
margin-gui --uninstall    # takes them away again
```

The launcher starts margin-gui through your login shell, so it finds the agent and git on the same
`PATH` as your terminal. You can also run it from a terminal:

```sh
margin-gui                         # the window, with the repositories you added before
margin-gui ~/src                   # add a repository, or a folder of repositories, and open it
margin-gui ~/src/shop feature-x    # open the review of a branch or commit right away (. for uncommitted changes)
margin-gui x.review.yaml           # open a review file
```

## Finding what to review

The **sidebar** holds everything you work on:

- **Reviews in progress** lists the reviews you opened lately, with how many stops you judged, the
  drafts you have not sent and a green dot while an agent runs for them. Click one to go on.
- **Repositories** lists the folders you added with ＋. A folder can be a repository or hold several
  (found up to two levels deep). A yellow `●` counts changed files across the repository's
  worktrees. The filter box narrows the list by repository, branch or path.

Click a repository to open its picker in the main pane on the main worktree. Use the **Worktree**
selector to switch checkouts, or pick another repository in the sidebar. The picker shows:

- **Pull requests** first when the GitHub CLI `gh` is installed. A pull request whose head commit
  is missing locally offers *Fetch and review*, which runs `git fetch origin pull/N/head` and
  opens it.
- **Branches**, newest first, each with how far it is ahead and behind the main branch, the worktree
  it is checked out in, and whether a review of it is in progress. Tick *remote branches* to see
  those too.
- **Commits** on the current branch.
- **Uncommitted changes**, **Staged changes**, and **This branch** appear above the tabs when the
  selected worktree has local changes. For a clean worktree, the review cards appear below the tabs.
  Existing reviews appear below the picker.

Press **ctrl+k** anywhere to **go to** anything by typing a few letters of it: a review, a
repository or worktree, a branch of the worktree you are in, a pull request, or a command
(settings, add a repository, open a review file). What you picked lately comes first.

While a review is open, the repository's name left of its title (`shop ›`) takes you back to the
worktree page, and *Back to the review* returns. Each review keeps its own agent running, so you
can switch between reviews without stopping one.

## Reading a review

A review reads the same way as in the terminal viewer; [margin-tui](tui.md) describes it in detail,
with pictures. In short:

- **More.** As the review pane narrows, the toolbar moves controls into **More** in order of
  priority. Open it to see the controls and their selected values. Press `/` to focus Search
  wherever it appears.
- **Orient → Walk → Decide.** The overview says what the change is for and what it does, shows the
  route through the stops with their risk and size, and asks whether the change makes sense done
  this way (`y`, `n`, `?`). A stop groups related changes. **Step by step** takes you through the
  brief, background code, changes with notes, and verdict (`1` good, `2` needs changes, `3` not sure).
  **Full group** shows that group of changes on one page. Switch display with `w`.
- **Notes.** **Risky** shows note cards and badges from high-risk stops. **All** shows every card
  that matches the filter. **Hide** lets you reveal the cards for one stop with **Reveal notes**
  (`v`). Guided questions and decisions stay available. Press `n` to cycle note visibility.
- **Filter notes.** **All notes** includes every kind of agent note. **Issues, questions & decisions**
  includes reported issues, questions, and decisions for you to make. **Issues with evidence**
  includes only issues that cite evidence. Choose a focus area to see notes tagged with that topic.
  Specific filters dim files, stops and steps without matching notes. You can still open any of
  them to read the code. The filter stays selected when you switch grouping or display. Press `F`
  to cycle through the filters.
- **Your side.** Comment on a line with `c` (pick a kind: issue, suggestion, question, nitpick,
  praise, thought; `!` makes it blocking). Comments are drafts until `S` sends them all to the
  agent; until then *Edit* on a draft (or `e`) rewords it. Ask the agent about a line with `a`. Mark notes read, agree with a problem (`?`), dismiss
  one (`x`), tick the calls only you can make, and answer the agent's questions. Agreeing with a
  problem or giving a stop "needs changes" only marks it; **Ask to fix** (`P`) in the top bar or
  the recap hands them to the agent (a stop with your comments on it as the brief), and each comes
  back as a comment it resolves.
- **Seeing more.** Read the diff **Inline** or in **Split** columns (`s`). Search (`/`),
  folding (`z`), more context (`+` `-`) or the
  whole file (`f`), callers and history around a
  stop, per-test coverage with the tests that run a line (`t`), a spotlight on one test, untested
  changes (`u`), the Tests stop, copying a note or a stop (`y` `Y`), and export for posting.
- **Clickable, keys optional.** Clicking a line puts a bar under it: *Comment* (`c`), *Ask* (`a`),
  *Tests* (`t`) and *▶ Run* (`T`) when a test runs it, and *✎ Try a change* (`i`). Every key in
  `H` has a button somewhere: the toolbar, a note card, a part header or the test panel.
- **Tests.** Once the agent has measured coverage, a blue stripe at the start of a line says a test
  runs it, and selecting the line lists those tests right under it (hover the stripe for the same
  list). Click a test to spotlight it, `t` to pick among them, `T` to run them. *▶ tests* on a part
  and *▶ Tests* in the toolbar run every test that runs the part's or the stop's changed lines; the
  Tests stop runs one test or all of them. See [Running tests](#running-tests).
- **Before you approve** gathers your calls, the problems, open questions and your comments, and
  recommends approve, request changes or that the review is not finished yet.

The page reloads by itself whenever the agent changes the review, so notes appear as it writes them;
new ones are marked and `N` jumps to them.

Choose **Ask agent** in the gutter composer, or select a line with the mouse and press `a`.
Shift-click extends the selection. Margin sends the selected code to a separate session using the
connected Codex, Claude Code, Gemini CLI, or OpenCode agent. Two questions can run at once. Each
reply appears below its selection and has a **Jump to reply** notification. The **Questions**
toolbar button opens previous replies and lets you retry failed or interrupted questions. The GUI
saves them locally as JSON and ends outstanding sessions when you quit.

Choose **Reply** on a question to ask a follow-up in the same thread. Margin sends the saved code
selection and earlier exchanges as context. The full thread is available after restart and can be
continued from **Questions** even if its original lines have moved.

**Next ask** cycles through your comments and questions in the current stop. **Next reply** cycles
through agent replies, including replies to comments. New replies are marked on their threads and
stops until you open them. **Back to reading** returns to your original position after any number
of jumps.

A note that mentions another as `stop:n` (`resolve:2`: the second note of stop *resolve*, the address
`margin goto` takes) shows it as a link: click it, or press `L` on the selected note, to jump there,
and `ctrl+o` to come back. The note it points at lists it under *Referenced by*.

## Grouping changes

**Group changes by** is available for pull requests and local reviews with a comparison base.
**File by file** opens immediately so you can review each changed file. **Guided walk** shows
groups of related changes that the agent has put together. Its button shows a spinner while the
agent prepares those groups. You can switch to it when it is ready.

Margin remembers your reading position in each grouping. Agent notes with a matching line appear
in both. The **Display** switch lets you read **Step by step** or see the **Full file diff** or
**Full group** on one page. Your display choice carries across groupings.

## The agent

*Start agent* runs the agent from [Settings](#settings) in a terminal under the review, in the
repository, and asks it to start the review. Drag the line above it to give it more room; `` ` ``
puts the keyboard in it and `ctrl+esc` takes it out again.

When launched without arguments, margin-gui reopens the last review at your saved stop and guided
step. If its agent was still running when you quit, the window tries to resume the same conversation
without sending another review prompt. **Stop agent** leaves the conversation available under
**Resume agent**. Launch arguments still select a repository or review explicitly.

Margin records conversation IDs automatically for the Codex and Claude Code presets. For Gemini
CLI, OpenCode, or an older conversation, **Link saved conversation** accepts the exact conversation
ID when the saved agent uses a supported preset. When a conversation cannot be reopened,
**Continue from saved review** starts the same saved command and asks it to use the existing review
and answers as context while it waits for your next instruction.

GUI resume records are JSON in `$XDG_STATE_HOME/margin/gui/` or `~/.local/state/margin/gui/` by
default. The agent keeps its conversation history in its own storage. Notes, verdicts, drafts, and
coverage stay with the review files.

The agent talks to the window with `margin` commands: `margin note` adds a note, `margin goto` shows
you a line, `margin where` tells it what you are looking at, `margin answer` answers terminal review
questions, `margin resolve` answers comments, and `margin coverage` records which tests run which lines. These
commands are this same binary: margin-gui puts a `margin` link to itself first on the agent's
`PATH`, so you need no other margin installed. `MARGIN_CLI=1 margin-gui <command>` runs one by hand.

Untick *send messages with Enter* to have your comments and test runs only typed into
the agent's prompt, so you can add to them before pressing Enter yourself.

If the same review is also open in margin-tui, the window says so: the agent's `margin goto` and
`margin where` then reach the terminal viewer, not the window.

## Running tests

margin-gui runs tests with a command you set up once per repository; the first time you run tests in
one it asks for it. The command runs with `sh` in the review's worktree, once per package of the
picked tests, and its output shows in a panel under the review (`o` shows or hides it). Go's `-v`
output also marks each test passed or failed, in the panel, in the line hint and on the Tests stop.

| placeholder | filled in with |
|---|---|
| `{dir}` | the package's folder inside the repository, like `./internal/store` |
| `{pkg}` | the package (Go import path), or the test's group |
| `{run}` | a `go test -run` pattern matching exactly the picked tests and subtests |
| `{tests}` | the picked tests' names, separated by spaces |
| `{file}` | the file the first picked test is defined in |

Every value is shell-quoted. Some commands:

```
go test -count=1 -v {dir} -run {run}
docker compose run --rm app go test -count=1 -v {dir} -run {run}
docker compose exec -T app go test -count=1 -v {dir} -run {run}
pytest -v {tests}
```

The commands live in the settings file, under `tests`, one per repository (a folder, a glob or a
repository name; leave it out for every repository); a setting for a repository covers its other
worktrees too. Change one with *Command…* in the panel, or edit the file. A repository can never
bring its own command: margin runs only what you set up there, and only when you click.

The review's worktree is where the tests run. For a review of a branch or commit that is not
checked out there, they run against whatever is.

## Trying a change

When a note claims a line matters, or a line looks wrong to you, check whether the tests would
notice. Click the line and then *✎ Try a change* in the bar under it, or press `i` to open an editor
with the file's colours and line numbers. In Standard mode, type to edit, press `Cmd+Enter` on macOS
or `Ctrl+Enter` elsewhere to run, and press `Esc` to cancel. You can also click *Run* or *Cancel*.
Enable *Vim* in the editor's bar or in Settings to use Vim keys. In Vim mode, `i` enters insert mode,
`:w` runs, and `:q` cancels. The GUI remembers the mode you choose.

For a block, shift+click its last line (or `J` `K` from the first), or use *✎ try a change* on a
part's header to take every changed line of it. *+ above* and *+ below* take more lines in, and
*Delete* (or emptying the editor) deletes them for the run.

margin then runs the tests that run that line, or every test of the stop's changes if you pick
that, twice: first as the code is, then with your edit written into the file. When they end, it puts
the line back. The panel compares the two runs per test (`✓→✗` caught it, `✓→✓` did not notice) and
sums it up: *2 tests caught it, 3 still pass*, or *no test noticed the change*. A change that does
not build, so no test even ran, is said as such and not counted as caught.

From the panel, *Tell the agent* sends it the change and what the tests did, *Keep the change*
writes the edit into the file for good, and *Edit…* opens the line again.

While the tests run, the file really is changed: an agent working in the same worktree, or an
editor with the file open, sees the edit until margin puts the line back. margin saves the file
first, so if it dies mid-run it restores the file the next time it starts. If the file changed again
during the run, margin puts back only the line it edited, and says so when it cannot find it.
Changes are tried on the working tree only: when the line on disk is not what the review shows (a
review of a commit that is not checked out), margin refuses.

## Answers to your comments

When you send your comments, the agent answers each one in a markdown note beside the review file
(`<review>.comments.md`) and closes it with a short answer on the line. *Answers* in the toolbar,
`A`, or *Answer* on a sent comment opens that note in the window:

- Each comment's answer is shown as its own section, with whether the comment is resolved.
- **Reply** under an answer writes your reply into the note under that answer and tells the agent,
  which answers below it. Use it to push back, ask a follow-up or agree.
- **Edit** (`e`) opens the whole note as text, to correct, shorten or annotate it; `ctrl+s` saves.

The panel updates while the agent writes, unless you are editing or replying.

## Posting to GitHub

When the review belongs to a GitHub pull request, margin-gui can post your own comments to it
through `gh`, logged in as you. It finds the pull request from a `--pr` review, from the reviewed
commit, or from the branch checked out. Nothing is posted without a confirmation that shows the pull
request, the line each comment lands on and the exact text; the agent has no command that posts.

- **Comment on GitHub** on one of your comments posts that comment at once, after you confirm it.
- **Add to GitHub review** picks a comment for one review sent at the end. *GitHub review* in the top
  bar, or *Send review to GitHub* in the recap, shows the picked comments, a summary to write and the
  decision: comment, approve or request changes. margin suggests the decision from your verdicts;
  approve and request changes are off on your own pull request, since GitHub refuses them.

GitHub only takes inline comments on lines its diff shows. Comments are matched to the pull
request's lines by their text, so local edits that moved a line do not misplace them. A comment
outside the diff goes on its file (one comment) or into the review text with its line (a review).
A posted comment is marked *on GitHub* and links to it; it can no longer be reworded. Its card
shows the reactions and replies it got on GitHub.

Everyone else's review threads come into the review too. Each one is drawn on its line, found by
the line's text in the pull request's diff, with its replies and reactions; resolved threads are
folded until you click their header. *Resolve on GitHub* (or *Unresolve*) appears on any thread
GitHub lets you change.

*Reply on GitHub* opens a box under any thread, yours or someone else's, on its line or in the
panel. The reply goes out as you wrote it (Markdown) when you click *Reply* or press `Ctrl+Enter`;
*Reply & resolve* sends it and then resolves the thread. When the agent has checked the thread,
*Use agent's answer* puts what it found into the box for you to edit first. `Esc` closes the box
and keeps what you typed.

*GitHub · N open* in the toolbar (or `B`) opens a panel with every review thread on the pull
request, your own included, ordered by file and line, and the conversation below them. Filter it by
who started a thread (*me* first), by open, resolved or all, by what the agent said, or by text. A
thread you resolve or reopen there stays where it is until you open the panel again, so working
down the list keeps your place.

*Go to code* (or the thread's `path:line`) jumps to its line when a stop shows it, else opens the
code around it. `path:line` mentions and commit hashes inside comments and answers are links too. A
*← GitHub comments* button then takes you back to the same thread, scroll and filters, as does `B`;
closing a peek or commit goes back by itself.

*Ask agent where these stand* sends every thread the panel shows to the agent (*Ask agent* on a
card sends just that one), with an optional line of your own. margin writes the threads, replies
included, into `<review>.github.md` beside the review; the agent checks each against the code and
any commit a reply names, and answers under it with *done*, *partly*, *not done* or *unclear* and
the lines it means. The answer shows beside the thread in the panel, and on the thread's card in
the review, as soon as the agent writes it. The agent is told not to change code or touch GitHub.

margin pulls all of it when the review opens and when the window gets focus again (at most every
30 seconds). **↻** in the toolbar pulls again at once, reading the pull request's diff afresh too. Agent notes and
fix requests are not posted; *Export* still gives everything as text to paste yourself.

## Settings

The gear in the sidebar (or **ctrl+,**) opens the settings. margin-gui remembers its Editor
keybindings locally. Both apps read the shared settings file at `~/.config/margin/config.yaml`.

- **Where reviews are kept.** *In the repository* (the default) keeps them in `.margin/reviews/`,
  which ignores itself in git and is shared by all worktrees of the repository. *A private folder*
  keeps them in `~/.local/state/margin`. *A folder of your choice* takes any directory, for
  example a notes vault, and may use `{project}` (the repository's name, or its `ai.memoryProject`
  git setting), `{topic}` (the branch) and `{repo}` (a unique folder per repository). With
  `{project}` or `{topic}` in it, files are named `margin-…` and start with frontmatter, so they sit
  well among other notes: `~/notes/{project}/topics/{topic}`.
- **Agent.** `claude`, `codex`, `gemini -i {prompt}`, `opencode --prompt {prompt}`, or another
  command. The instructions are passed as its last argument, or in place of `{prompt}`. Installed
  ones are marked.
- **Note for the agent.** A line added to the agent's instructions, with `{project}`, `{topic}` and
  `{dir}` filled in, for example "File the review in the index of {project}."
- **Appearance.** *System* (the default) follows the desktop's light or dark setting and switches
  along with it; *Light* and *Dark* stay put. Light uses a Catppuccin Latte palette for the GUI,
  including the review, try editor and agent terminal.
- **Editor keybindings.** Standard is the default. Choose Vim to use Vim motions and commands in
  *Try a change*. Save applies the mode to an open editor and remembers it for later launches.
- **Agent skill.** Installs margin's skill for Claude Code or Codex, so an agent you start yourself
  knows margin too and can run a margin review when you ask for one.

`$MARGIN_DIR` and `$MARGIN_AGENT` still override the file, and the settings say so when they do.
Changed settings apply to reviews and agents started afterwards.

## Keys

`H` in a review lists every key. They follow margin-tui's; these are the ones only the window has:

| Key | What it does |
| --- | --- |
| `ctrl+k` | go to a review, repository, worktree, branch, pull request or command |
| `ctrl+,` | settings |
| `\` | show or hide the sidebar |
| `` ` `` | put the keyboard in the agent's terminal; `ctrl+esc` takes it out |
| `A` | the agent's answers to your comments |
| `B` | the GitHub panel, back where you left it |
| `T` `i` `o` | run the selected line's tests, try a change to it, show or hide the test output (margin-tui has them too) |
| `j` `k` `enter` | on a worktree page: move through what to review and open it |
| `/` | on a worktree page: filter the branches, commits or pull requests |
| `1` `2` `3` | on a worktree page: select tabs in order (pull requests, branches, commits when `gh` is available) |
| `r` | on a worktree page: read git again; in a review: reload |
| `esc` | on a worktree page: back to the open review |

## Differences from margin-tui

Both apps read and write the same review files and have the same review features: the guided walk,
notes, comments and answers, coverage, running tests and trying a change. The keys are the same too.
What differs is how you get around:

- **Finding a review.** margin-gui keeps the sidebar beside the review, with `ctrl+k` to jump.
  margin-tui has the same list in `margin-tui pick` (the folders are shared), shown before a review
  starts rather than beside it, and the command line (`margin-tui feature-x`, `margin-tui --pr 123`).
- **The agent.** margin-gui runs it in a terminal inside the window. margin-tui runs it in a tmux
  pane beside the review; `margin-tui split` and the tmux layouts have no counterpart here.
- **Settings and export.** margin-gui has a settings window (`ctrl+,`) and an export window.
  margin-tui has `margin-tui config` and `margin-tui export`; they write the same settings file and
  the same Markdown. Editor keybindings apply to margin-gui.
- **Light or dark.** margin-gui follows the desktop, or the theme picked in its settings. margin-tui
  follows the terminal: it asks for the background colour at start and matches it.
- **Clicks and keys.** Every key in margin-gui also has a button. In margin-tui clicks only choose
  where you are (a line, a block, a link, a note, a stop); every action is a key.
- **Layout.** margin-gui always shows the list of stops (margin-tui: `tab`) and shows notes in full
  under their line (margin-tui: a column beside the code).
- **Trying a change.** margin-gui edits in place with Standard or Vim keybindings and puts the run
  options in the editor's bar. margin-tui uses Vim keys. `:w!` runs the stop's
  tests, `:w nocompare` skips the run without your edit, and `:above` and `:below` take more lines
  in. margin-tui can also send the lines to `$EDITOR` with `E`.
- **Answers to your comments.** margin-gui shows the note formatted, with a reply box under each
  answer. margin-tui shows it as text in an overlay, `r` replies, and `e` edits it in `$EDITOR`.
- **Switches.** Use **Hide** in the Notes toolbar control to reveal note cards one stop at a time, and *send messages with
  Enter* replaces `--no-submit`.

## Building

From a checkout:

```sh
go build -tags gtk3 -o margin-gui ./cmd/margin-gui   # Linux: GTK 3 / WebKitGTK 4.1
go build -tags gtk4 -o margin-gui ./cmd/margin-gui   # Linux: GTK 4 / WebKitGTK 6
go build -o margin-gui ./cmd/margin-gui              # macOS
```

On Linux, `go vet ./...` and `go test ./...` need the tag too (`GOFLAGS=-tags=gtk3`), and so does
your editor: for gopls, set `"build.buildFlags": ["-tags=gtk3"]`.

The window is plain HTML, CSS and JavaScript in [`cmd/margin-gui/assets`](../cmd/margin-gui/assets),
embedded in the binary, with [xterm.js](https://xtermjs.org) for the agent's terminal and
[CodeMirror](https://codemirror.net) with optional Vim keybindings for trying a change. Both are
checked in, so building needs no npm. To rebuild the editor bundle, run `npm install && npm run build`
in [`cmd/margin-gui/codemirror`](../cmd/margin-gui/codemirror). `npm test` checks GUI preferences and
discussion navigation. The Go side is a few [Wails v3](https://v3.wails.io) services over margin's own
packages, so the review logic is the same code margin-tui runs.

`docs/screenshots/shoot-gui.sh` regenerates the window's screenshots on the project page. It runs
the page headless in Chrome or Chromium against the real services, through a test-only server in
`cmd/margin-gui/shoot_test.go`, so no window opens.
