# The tree view

`/rft` also starts a small local server for the interactive tree view.

- **On the desktop app** it tries to open the view in the app's built-in browser pane, reusing
  the tab already on it. When the plugin cannot reach the browser pane (the usual case today),
  it prints the address and opens the outline pane: click the address and choose to open it in
  the app.
- **In the terminal and elsewhere** it prints the address, e.g. `http://127.0.0.1:41234/?token=…`, and
  opens the outline pane. Open the address in any browser on the same machine.

- A tidy tree, **top-down**, **left-right** or **radial** (never a force layout), arrows from
  parent to child. Each note is a solid shape: a circle, or a **star** for the note that starts a
  concept, with a small star inside in that concept's colour. Its colour is its type (direction violet, experiment teal, reference pink, theory
  blue), and how strong that colour is says its status: full when done, then running, planned,
  and palest as an idea. Dropped notes fade (shape, title and the link into them), discussed and
  moved ones half as much, so what is still open stands out; hovering or reading one shows it in
  full. An open note's priority glows around it in the priority's colour (as on the kanban: urgent
  red, high orange, medium blue, low grey), brighter the higher, and an urgent one pulses.
  The layout button shows the current layout as a symbol and switches to the next one.
- An infinite canvas: drag to pan, scroll or pinch to zoom. One button fits the whole tree,
  then centres on the root; panning or zooming by hand makes it fit again.
  Labels show more of the title the closer you zoom.
- The title is the project's name, or the root note's concept when it declares one.
- **Several notes open.** A click on a node, a kanban card or a link in a note opens it in the
  drawer's current tab; **Ctrl**+click (⌘ on a Mac) or the middle button opens it in a new tab,
  and **Alt**+click on the other side of a split drawer. The drawer's top band stays in view as
  the note scrolls: on its right **⋯**, the note's tools as a menu, each by its name, and **✕**,
  which closes the drawer; on its left the note's concept path, or the tabs once there are two. The
  tabs narrow as more open, down to each note's id (the mouse wheel scrolls them when even that
  does not fit). Click a tab to show it; its **×** shows when you point at it, and closes it, as
  does a middle click. With two sides, the one
  you work in has the drawer's tools and shows its note in full; the other shows its note to
  read, and its links open there (Alt+click: in front). A click in it brings it to the front, the
  note that was there taking its place. Drag a tab out of its side, or Alt+click it, to move it to
  the other; while you drag it, a shaded frame shows where it will open. A side left with none
  goes. The drawer's left edge sets the width of both sides;
  **Full width** (in **⋯**) gives them the whole page, the tree hidden, and back. The
  tabs and the split are kept when the page is reloaded; the drawer's ✕ shuts both and keeps the
  tabs, for the next note opened. A tab follows its note when its type (and id) or its title
  changes, and says so when the note is gone from the tree. A concept's artifact opens in a tab too.

    ![Two notes side by side in the drawer, D02 in front with its tabs, T01 to read](../images/split.png)

- **New window** (in **⋯**) opens the note in a window of its own: the drawer alone,
  over the whole window, with its own tabs, editing as the page does and following the vault. Put
  it on another screen beside the tree.
- On a phone one note fills the screen, its tools a row of named buttons along its top (no
  **⋯**). Once two are open, the drawer's **Open notes** button
  counts them; tap it for the list, tap a note to show it or **×** to close it. Back closes the
  list, as it closes the note.
- Click a node to read its note in a side drawer; links in the note jump to their node. Above the
  note: its concept path, its code folders by name (point at one for its path, click to copy it),
  its line (type, status, date, tags), and one row for its priority, its dates and **Verify**. The
  arrow keys walk the tree from the note shown: ↑ to its parent, ↓ to a child (the one shown
  last, else the first; a folded note unfolds), ← → round its siblings (past the last, the first
  again). Once you click in the drawer they scroll the note instead, until you click the tree
  again. LaTeX
  renders as in Obsidian: `$…$` inline, `$$…$$` displayed (on one line or several); a `$` in
  code, `\$`, and amounts like "$5 and $10" stay text.
- Images show as in Obsidian: `![[name.png]]` and `![alt](path/to/fig.png)`, with a width as
  `![[name.png|400]]` or `![alt|400](…)` (or `400x300`). A path is read from the note's folder or
  the vault's top, or is a path on disk (`/home/…/results/fig.png`); a bare name is the image of
  that name nearest the note, in the vault, else in the Obsidian vault around it (the folder
  holding `.obsidian/`), so `![[Pasted image ….png]]` finds Obsidian's attachments. An image
  outside the vault needs the key (see below); a missing one says so in its place. Click an image
  to open it at full size. A remote image (`https://…`) shows as a link: the page loads nothing
  from elsewhere. `rft_validate` leaves embedded images alone. `/rft-view` shows each image as
  a placeholder.
- **The status**, in the line under the note's path, is a menu: pick another to set it (idea,
  planned, running, done, dropped, discussed, moved). The session that ran `/rft` sets it with
  `rft_set_status`'s code, at no model turn: the frontmatter, the status tag, the **Status** line,
  the tree's colours, and `started:` / `finished:` in a vault that uses dates. A locked note's
  status changes too, as no text is added. A verified note asks first, since a new status ends its
  verification: pick it again within five seconds, and the note loses its stamp, is unlocked, and
  says so in its **History**. Verified itself is **Verify**'s. With no chat connected the menu is
  greyed out and says why.
- **Editing in place.** A note is edited one `##` section at a time, where you read it:
  double-click a section (on a phone, tap the pencil beside its heading; on a desk it shows when
  you point at the section) and its markdown opens there, the rest of the note staying as it is.
  It saves itself a moment after you stop typing (Ctrl/Cmd+S saves at once); **Esc** or a click
  anywhere else closes it and draws the note again. A `## Heading` typed inside becomes a section
  of its own. An empty section says so, to be double-clicked. The note's head (its title, parent
  and status lines) and **Children in the tree** are the tree's: the title is renamed (below), the
  status changes with its menu, the parent with **Move**, and the list of children follows the
  tree. A verified note asks once
  before you edit what it claims (an experiment's Result, a theory's Statement and Explanation, a
  reference's Source and Key results, a direction's Idea), since a change there sends it to
  review.

    ![A section of E07 open in place, its toolbar above it and the note picker under it](../images/section.png)

    - **The toolbar**: heading (`###`), bold, list, quote, a link to a note, and highlight
      (`==…==`), each on the selection or the line. On a phone it sits above the keyboard.
    - **`[[`** anywhere opens the note picker: type part of an id or a title, then ↑ ↓ and Enter
      (or Tab, or a click) to write the link with the note's full name, as links are written in
      the vault.
    - **A write by Claude meanwhile** (or by another editor): when it changed another part of the
      note, your section goes into the newer text without asking; when it changed this section
      too, the section says so and you choose **See its version** or **Keep mine** (yours over that
      section alone). Text that could not be saved is put back when you open the section again.
    - A note whose sections the page cannot find (one with no `##` heading) keeps the pencil
      as **Edit** in **⋯**, which edits its whole text.
- **Renaming.** Click the note's title (on a phone, tap the pencil beside it; on a desk it shows
  when you point at the title): it opens in a box, the old title chosen. Type, then **Enter**;
  **Esc** leaves it as it was, and a click elsewhere renames it too, as Obsidian's title does. The
  session that ran `/rft` renames it, at no model turn: the file, the `# E07 · Title` heading, and
  every link to the note in the vault (`[[E07 Title]]`, `[[E07 Title|alias]]`,
  `[[E07 Title#Result]]`), then the index and the canvas; the id stays. A title that is empty, the
  same, longer than 100 characters, starting or ending with a dot, or holding a character that
  breaks links (`^ # | [ ] \ / : * " < > ?`) is refused with the reason, the box kept open to fix
  it. A locked or verified note renames too, since its title is not its claim; a verified note
  whose claim links to the renamed one keeps its verification. With no chat connected the title
  is greyed out and says why.

    ![E05's title open in its box, a new title typed](../images/rename.png)

- **Open in Obsidian** (a diamond beside the title) opens the note in Obsidian, when the notes are
  in an Obsidian vault (the folder holding `.obsidian/`, the vault's or one above it), as
  `obsidian://open?vault=…&file=…`. On a phone it opens Obsidian's vault of the same name.
- Fold a branch with its **−** / **+** badge or a double-click; one button expands every
  branch while one is folded, and collapses them all otherwise.
- **Add child** (**Add a child note** in **⋯**) adds a direction or an experiment under
  the note shown: choose the type (the other one than the note's comes first), type a title,
  **Add** or Enter. The note is
  made as Claude's `rft_add_node` makes it (the next free id, the title cleaned, the template,
  the default status, linked under its parent, the index and canvas regenerated), by the plugin
  in the session that ran `/rft`, so it costs no model turn and no tokens; it then opens with
  its first section ready to write.
- **Change type** (in **⋯**) changes the type of a note made
  with the wrong one: choose the type, **Change**. The note gets the next free id of that type and moves to its folder; its text
  stays, the type's missing sections are added, and every link to it is renamed. Like
  **Add child**, the session that ran `/rft` does it with `rft_set_type`'s code, at no model turn.
  The root stays a direction.
- **Footnotes** show as in a book's margin: a mark `[^1]` in the text, its text on a line
  `[^1]: …` (indented lines continue it), or inline `^[…]`, as Obsidian writes them. Each mark is
  numbered in reading order and has a number in the drawer's right margin; hover either (or tap
  it) to read the footnote, links and LaTeX included. Select text and choose **Footnote** to add
  one: its mark goes after the selection, its text at the end of the note.
- **The highlighter** (**Highlighter** in **⋯**) is a mode of the drawer, like a pen:
  while it is on, the text you select is highlighted at once, `==like this==` in the note, as
  Obsidian writes it, so Obsidian shows it too; selecting inside or across a highlight, or
  clicking one, takes it out. A selection over several lines gets one highlight per line, and one
  that cuts into bold, italics or a link grows to hold it whole; code and formula blocks take
  none. **Esc** or the marker turns it off; **Comment**, **Suggest** and **Footnote** wait until
  then.
- **The margin column**: when the drawer leaves the text room beside it (drag its left edge to
  widen it), the margin shows each footnote's text level with its mark, and a card for each open
  comment or suggestion level with its text: its kind, a suggestion's new text, and the last
  message, cut short. Hover a card to light up its text; click it to open the thread below. Each
  card also has a box for a short reply (**Enter** posts it) and the thread's buttons as icons:
  reply, ask Claude (with the reply, if one is written), then accept and reject for a suggestion,
  or resolve for a comment. What is typed there shows in the thread's box below too. On a
  narrower drawer the margin keeps only the footnotes' numbers.
- **Comments and suggestions**, as in Overleaf, discuss a part of a note before anyone edits it.
  Select text in the drawer and choose:
    - **Comment**: a question or remark on that text;
    - **Suggest**: new text for it (the markdown as written, to change), or, with the text left
      as it is, what should change in words, for Claude to write.

    Open threads are marked in the text (a suggestion as the old text struck through and the new
    text after it) and listed under the note, where icons let you **Reply** (↩), **Ask Claude** (✦),
    **Resolve** a comment (a ticked circle), **Accept** a suggestion (✓, its new text is written into
    the note) or **Reject** it (✕); hover one for its name. Closed threads stay in
    the note's **History**, and **Reopen** brings one back.

    - **Ask Claude** (on a thread, or **Post and ask Claude** / **Post and suggest** when posting) sends the thread to a background
      Claude (a subagent of the session that ran `/rft`), so the main chat does not grow with each
      answer. Claude answers only when asked, and in the thread: a comment gets a reply, a
      suggestion gets its new text as a replacement for you to accept or reject. The subagent only
      reads; the note changes only when you accept. When no subagent can start, the thread goes to
      the session as a turn of its own. With [agents of your own](agents.md) set up, a picker
      (**Answers by**), in the box you write in and above the threads, says who answers, the
      buttons name it (**Ask qwen**, **Post and ask qwen**), and the answer is signed with its
      name.
    - A thread keeps its quote and the text around it, so it is found again after the note is
      edited. When the quoted text itself changed, the thread says what it now reads, and its
      suggestion can no longer be accepted. When the text is gone, the thread says so.
    - The threads live beside the notes, one file per note: `vault/.comments/<id>.json`, a dot
      folder Obsidian leaves alone. They follow a note whose type (and id) changes.
- **Lock** (in **⋯**) makes a note yours: `locked: true` in its frontmatter.
  Claude then changes nothing in its text, only suggests changes, which you accept. The plugin
  refuses Claude's Edit and Write on a locked note, shell commands that write to it (a redirection,
  `tee`, `sed -i`, `perl -i`, `mv`, `cp`, `rm`, ...; a script run by an interpreter, when it names
  the note), and `rft_set_status` notes and `rft_set_code` on it.
  Status, tags and the tree's derived fields still change. Your own edits in the drawer are not
  affected, and neither are Obsidian's. Moving a locked note, or marking it superseded, writes a
  line in its **History**, so it unlocks the note, and only once you agree: the session asks you
  (Claude cannot answer for you), and the tree view's **Move** says so first (its button becomes
  **Move and unlock**). If you keep it locked, nothing changes. Its locked parents and the notes
  below it ask nothing and stay locked: they only get the tree's derived changes.
- The drawer lists the references a note **builds on**, and on a reference the notes that
  **cite** it, each a link to its node; a reference whose paper was saved links its PDF.
- **Move** (in **⋯**) moves the note shown, and every note below it, under another note:
  pick it from the list (or type its id), **Move** or Enter. As with **Add child**, the plugin
  makes the move with `rft_move_node`'s code. A moved note shows where it came from at the top
  of the drawer, and **Came from** draws a faint dashed link from its previous parent.
- **A concept's artifact** opens in the drawer when you click the concept: its name on a region
  or badge, its node in the concept view, or the concept path at the top of a note (see Concept
  artifacts).
- **Tree**, **Concepts**, **Kanban** and **Calendar** at the top switch between the reasoning tree,
  the concept tree, the kanban and the calendar (below).
- Hover a node to highlight its path to the root; **search** (Enter jumps to the next match).
- **Filters** (a funnel) opens a side panel: topical tags (with counts, matching **any** or **all**), type,
  status (the same filter as clicking the legend), and a date range. Notes that do not match
  are dimmed, keeping the tree's shape, or hidden, keeping every ancestor of a match so the tree
  stays connected. The toolbar shows how many filters are on, with **Clear**.
- **Text size** (**Aa**) opens **A−** / **A+**, which set the size of the labels and the note text.
- The tree's own controls (layout, fit, fold, the concept overlay, Came from) are one group; on the
  other pages their place stays empty, so the bar's other buttons do not move.
- On a desk the bar keeps one line: as the window narrows the note counts beside the title go
  first, then the title and the search box narrow; below about 940 px the search box is a
  magnifier that opens over the bar's end when you click it.
- The sun / moon button switches between light and dark. Until it is used the view follows the
  system's theme; then it keeps the choice, for every project.
- **The scratchpad** (the note icon at the bottom left, the legend's faint **?** beside it) holds
  quick notes and to-dos, saved as you type to `Scratchpad.md` at the vault's top: plain markdown that Obsidian shows too, and
  not a note of the tree. A to-do is a list item with a box, `- [ ] …`: **Ctrl/Cmd+Enter** makes
  the line a to-do or ticks it, **Enter** continues a list (on an empty item it ends it), **+ To-do**
  adds one, and the icon shows how many are open. A change made meanwhile in Obsidian or by Claude
  comes in; one that crosses your typing asks you to **Keep mine** or **Take theirs**. **Esc**
  closes it. It is on every page; `/rft-view` leaves it out.
- **The inbox** (the tray icon beside the scratchpad's) has a page of its own:
  [The inbox and reading notes](inbox.md).
- It follows the vault live, and keeps the zoom, layout, folds, filters and text size between
  visits.
