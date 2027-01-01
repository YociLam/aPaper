# Changelog

User-visible changes to the aPaper app. Unreleased entries are dated by integration; release headings use verified publication dates.

## [Unreleased]

## [0.2.5] - 2027-01-01

### 2027-01-01

#### Added

- Added a dedicated **Daily Reading** scope to Global Search (ahead of Web, included in All, and prioritized automatically when searching from Daily Reading), fixed space-separated arXiv ID lookup (`arXiv 2612.14667`), and upgraded Web search to PDF-first federated lookup combining cached Daily Reading packs with academic APIs.
- Expanded verified in-app PDF download support to 40+ cross-disciplinary open-access publisher hosts (including multi-hop Springer Link and MDPI redirects) matching the latest Daily Reading catalog expansion, with refined large-catalog source filters.
- Added **Settings › Network & Proxy** with live system proxy and macOS PAC awareness, OS root-certificate trust, automatic proxy-to-direct failover across updates, papers, and Workbench dependencies, and resumable `Range` update downloads.
- Added an optional **Additional requirements** input at the bottom of the Knowledge Distillation card and an iterative card-revision loop (**Revise card**, composer messages, or queued **Guide** messages) across Knowledge, Discussion, and Confirmation cards.

#### Changed

- Newly built PDFs in Research Workbench now open immediately in the preview pane for both manual and Assistant-triggered builds.
- Research Workbench LaTeX package and optional font downloads now display live progress bars and status notices in the top-left **Tasks & Notifications** indicator.
- Aligned app-wide and Research Workbench context menus with Library semantic icon parity and removed redundant portal wrappers.
- Synchronized bundled managed model-group defaults with the latest cloud configuration.

#### Fixed

- Fixed repeated-invocation tool and discussion failures in the same session and eliminated empty "Waiting for your answer" stalls after silent continuation failures.
- Fixed mid-run guidance carrying files, Skills, or longer text returning a false "Agent is busy" error; guidance now continues seamlessly at the next safe step.
- Fixed in-app update and dependency downloads failing under active local proxies or VPNs.

## [0.2.4] - 2026-12-31

### 2026-12-31

#### Added

- Added AI web-grounded Book Library metadata and introduction enrichment from opening pages and web search (silent and error-free when no AI model is configured).
- Added a dedicated **Manual Setup** button in Settings › Configuration › Browser Use so users without store access can directly prepare and load the unpacked browser companion extension.

#### Changed

- Prioritized fast domestic mirrors for Workbench optional fonts and local Sherpa-ONNX ASR models, preserved upstream URLs with system proxy pass-through for LaTeX Tectonic preparation, and added automatic fallback to aPaper Cloud releases.
- Automatically folds successful Research Workbench command runs, hides recovered retry failures from agent activity lists, and reserves red failed headers on collapsed activity rows strictly for complete failures.

#### Fixed

- Switched production PDF.js and the Workbench geometry worker to the legacy polyfilled bundle, constrained Vite build targets, and enabled WebAssembly decoders (`'wasm-unsafe-eval'`) in Tauri CSP (while continuing to block JS `'unsafe-eval'`), fixing blank pages (“This page could not be rendered.”) on Windows 10/11 WebView2 < 147 and macOS 14.6–15 as well as blank or dropped JBIG2 scanned pages and JPEG2000 figures.
- Overhauled conversation context compaction reliability: lowered compaction reasoning effort with increased output headroom, bounded and split oversized historical tool units within the eight-batch budget, added transient retry and overflow backoff, expanded multilingual checkpoint heading normalization with one-shot format recovery, stopped already-answered transient tool results from pinning the retained tail, and preserved strictly smaller checkpoints under pressure.

## [0.2.3] - 2026-12-30

### 2026-12-30

#### Changed

- Enabled compact binary delta updates (`apaper-delta/v2`) across macOS Apple Silicon, Windows x64, and Windows ARM64 so existing 0.2.2 users update in-app with minimal downloads.
- Added a subtle, semi-transparent right-arrow fill cue at the trailing edge of the inoDive placeholder prompt for natural one-click prompt filling.

#### Fixed

- Completed a full Research Workbench and Research Assistant liveness and fault-isolation overhaul: editor, LaTeX syntax, or disk errors no longer lock up the Workbench or block sending messages—turn preparation settles within bounded timeouts and passes structured diagnostics straight to Research Assistant to help fix issues. Added Windows transient antivirus/index/sync-lock backoff, per-record crash recovery isolation, poison-resilient Core locks, external project-rename reconnection, CRLF preservation in Knowledge notes, and component-level UI error boundaries.
- Overhauled Windows all-drive and folder-permission compatibility across custom drives, restricted parent directories, OneDrive cloud placeholders, `.lnk` shortcuts, and locked files, with clear localized failure explanations, library-location recovery guidance, and Knowledge Base "Add to Library" parity.
- Signing in or signing out of a Dogzee account no longer overwrites or resets non-Dogzee custom model configurations or reasoning-effort settings.

## [0.2.2] - 2026-12-30

### 2026-12-30

#### Changed

- Upgraded the in-app updater to compact binary deltas and hardened cross-drive staging and rollback so future updates are significantly smaller and safer.
- Right-clicking the Windows system tray icon now opens a clean, rounded, aPaper-styled menu that respects your theme and focus state.

#### Fixed

- Fixed a Windows 10 and Windows 11 21H2 kernel sharing violation (`ERROR_SHARING_VIOLATION` / error 32) caused by holding `DELETE` access on newly created attachment and snapshot directories during staging-to-library rename, which caused PDF imports and AI paper reading to roll back after ~0.6 s.
- Updating on Windows from an earlier version (including 0.2.0 and 0.2.1) now replaces your existing installation in place on its original drive and folder (`C:\`, `D:\aPaper`, `E:\aPaper`, or any custom path) instead of creating a second copy in `Program Files`, and per-user installations no longer trigger an unnecessary administrator prompt.
- Research Workbench now preserves Windows CRLF and mixed line endings without editor snapshot mismatches, fixes `Expected 1-256 actual replacement ranges` save/assistant errors, and hardens IME composition and recovery handoffs.
- Left-clicking the Windows system tray icon now brings aPaper straight to the foreground, opening the Quick Companion only when the main window is already active in front.

## [0.2.1] - 2026-12-29

### 2026-12-29

#### Changed

- When your email code is right, the six boxes now melt smoothly into one bar as it turns a fresher, brighter green.
- When Paper Insights or translations stay unfinished, **Activity and notices** now says why. A cause that all papers share, such as an exhausted model quota, is shown once with what to do about it, and different causes are named paper by paper. If the model is the cause, **Model Settings** takes you straight to Settings › Models.
- On Windows, the NSIS installer now lets you choose between installing for the current user or for all users (with UAC elevation for drives such as `D:\`) and matches your system language automatically.

#### Fixed

- During the Research Workbench guided tour, inoDive now creates or reuses the sample project automatically before the first step and continues seamlessly through Split view, Build, Research Assistant, and `/discuss` without interrupting the walkthrough.
- An exhausted model quota is no longer reported as a busy service when the provider answers with HTTP 429. This also corrects the reason shown for papers that failed earlier.
- Zhipu (including its Anthropic-compatible Coding Plan endpoint), Claude, and Gemini models no longer fail with `capability_mismatch` when a thinking level is selected, and capability errors now name the specific unsupported option.
- Opening a second paper from the Library while a Reader tab is already open now stays on the newly opened paper instead of snapping back to the previous tab.
- Importing PDFs and books now copies readable files from any external location — including OneDrive/cloud-synced folders, symbolic links, Windows junctions and `.lnk` shortcuts, Parallels/network UNC shares, mapped drives, and removable media — while accepting publisher PDFs with owner-only restrictions, tolerating transient Windows Defender scan locks during staging, and keeping Windows drag-and-drop and picker error reporting reliable.
- Daily Reading, online PDF preview, and Deep Research downloads now retry transient Windows Defender file-lock conflicts on save and accept recoverable publisher PDFs downloaded through the browser companion.
- On Windows, the main window now keeps rounded corners on Windows 10 too (with a fallback for older WebView2) and no longer enables the slow acrylic fallback during dragging; clicking the system tray icon now opens aPaper directly (with Quick Panel in the right-click menu), and password fields show a single reveal eye.

## [0.2.0] - 2026-12-28

### 2026-12-28

#### Added

- On macOS, aPaper 0.2.0 automatically copies readable papers from your previous Documents/aPaper library once, including their metadata, folders, tags, favorites and pins.
- Join any two Knowledge notes with **Connect to…**, also across domains, and say how they relate. Both notes show the link. Remove any link where it is listed, and undo that if you change your mind.
- The Primary Knowledge Base opens with the places where your domains meet. Its graph shows the whole notebook: every domain with its papers, the papers they share and the syntheses. Press a shared paper to compare what each domain says about it.
- Type `[[` in a note to find notes of every domain, syntheses, papers and domains, and add `#` to point at a section. The link opens the note at that section.
- A paper lists the notes that mention it: in the Library, beside the Reader and on the graph.
- A synthesis can be withdrawn from the Primary Knowledge Base, with an undo.
- Switch between multiple timelines per Knowledge domain directly from the Timeline title, or ask Knowledge Steward to create another timeline.
- Zotero libraries can now be previewed and migrated on Windows. Long previews can be cancelled while their source files remain read-only.

#### Changed

- The Dogzee card in Settings › Models now says where your account stands: not linked, linked, in use by all agents, or signed out. If a Dogzee account is already linked on this computer, you can connect it there in one click.
- The verification code sent to your email is entered in six separate boxes, when you create an account and when you reset your password. Paste the whole code or type it digit by digit. A wrong code turns the boxes red with a short shake, and typing starts over. A correct one joins the boxes into a green bar that says “Verified”.
- Every password field, including those for Dogzee, shows a mark while Caps Lock is on, on macOS and Windows.
- When you create a Dogzee account or reset its password, the password and its confirmation are now full-width fields, one below the other.
- Voice input now defaults to System on macOS and Local on Windows. Local requires a downloaded model and keeps audio on your device. Auto uses an installed model first, then a configured transcription API or system speech where available.
- Quick Cite for several papers or books now lists each one that lacks details for the chosen style and shows the fields to fill in. Complete them there, or remove an item from the citation without removing it from your Library. Copying and exporting unlock as soon as nothing required is missing.
- The Headings, Text, Lists and Math menus on the Research Workbench toolbar no longer leave an empty column for a checkmark. Each command starts with its symbol.
- Find and Replace in the Research Workbench is now a compact floating panel. Drag it by its top, like a window, anywhere over the editor or PDF, open the replacement in place, and switch case, whole-word and regular-expression matching inside the search field. It no longer pushes the text down.
- The graph of a domain shows every paper with its themes, your notes and the key points of each paper, not only the notes, with minimum visible node sizes, non-overlapping organic branches, and a live zoom percentage control that resets to 100%. Press a paper to read what your notes say about it.
- Click a year, era, or research-route heading on a Timeline to quietly focus its matching cards while dimming unrelated ones; click again, press Escape, or click empty space to clear focus. Use Reset View to restore card layout and refit the canvas. Scrolling pans the Timeline while Ctrl+scroll (or trackpad pinch) zooms, and zooming far out flattens cards uniformly.
- A synthesis stays readable when a note it rests on changes. It says “Sources updated” until Knowledge Steward has reviewed it. Before, it disappeared.
- A synthesis brings together at least two domains. With notes in only one domain, updating the Primary Knowledge Base starts no model.
- Automatic updates of the Primary Knowledge Base, off by default, start a model only when something new connects your domains, and no longer after every edit. Correcting a word starts none.
- Voice transcription API settings now share the same structured configuration sheet and model discovery flow as model providers.

#### Fixed

- Unlinking Dogzee now keeps your custom models and their reasoning effort. Only agents using Dogzee switch to a fallback.
- Saving a paper from Daily Reading now looks up its metadata even from an open preview or a scanned PDF. aPaper uses the recommendation’s identifiers, title and authors to find published versions and fill in missing publication details.
- Paper Insights now generate consistently in the current app language, offer one-click regeneration when an existing insight is in another language, avoid duplicate headings or icons in the 4-part brief, and align facet rows cleanly.
- Stepping through search matches in the Research Workbench keeps each match in view instead of scrolling past it.
- Restoring valid Reader tabs at launch now keeps a paper or book in front, including when no Reader session was saved or book details load later. Empty startup stays empty, stale tabs are discarded, and the full-screen Library opens when no valid tabs remain or after the last tab closes.
- Renaming a note no longer breaks the links to it in other notes.
- Checking a domain's links no longer reports notes of other domains as missing, so Knowledge Steward does not write them a second time.
- Papers you have not opened yet can now be added to a Knowledge domain, by you or by Knowledge Steward. Before, each one was reported as unavailable until you had opened it in the Reader.
- Fixed desktop startup and smoke crashes during workspace initialization.

### 2026-12-27

#### Added

- Quick access companions are now available in the macOS menu bar (with magnetic file drop) and the Windows system tray.
- Zotero migration now previews discovered libraries and collections first before importing, with continuous paper-by-paper progress.
- Guided zero-cost milestone tours introduce inoDive (using a temporary sample paper when the Library is empty), Research Workbench, Daily Reading, and Knowledge.
- Configure a standalone voice transcription API in General › inoDive settings independently of chat models.

#### Changed

- Renamed Multi-Agent Discussion to Academic Roundtable, with whole-second elapsed timers in headers and participant rows.
- Browser Use setup now links to the Chrome Web Store companion listing while keeping a quiet manual-setup link when needed.
- API key fields stay masked on open with an inside-field visibility toggle that resets on close or provider switch, and provider sheets use a single-row embedded layout.
- Multi-platform Undo/Redo shortcuts adapt to macOS and Windows conventions across Reader and Workbench; the Workbench Edit / Split / Preview switcher stays centered over the middle pane.
- The global Search Palette defaults to All with foreground-library priority, thinking effort `none` displays as None / 无 / 無, launch transitions dissolve smoothly into the workspace, and voice input appears only in inoDive and Agent composers.

#### Fixed

- Dogzee Top-Up now opens Alipay and WeChat Pay checkout pages in the same sheet so you can scan the payment QR code there, and Dogzee catalog/QR redemptions work natively.
- Agent replies appear as words arrive, including after the agent uses a tool.
- Clicking a citation in a reopened conversation now highlights the translation. Smart projection shows the corresponding page position while it looks for the translated passage and keeps that position if it cannot find a match.
- Drag files into aPaper again to preview documents, import papers and books, add Markdown notes or attach files to a conversation. Library and Reader show when a file is unsupported or already inside the workspace.
- GitHub and Google sign-in can now continue when an email matches an existing aPaper account. If authorization expires, aPaper asks you to sign in again.
- Models connected through a local gateway on this computer now work in release builds. Conversation and Paper Insight errors explain which model settings to check.
- Fixed macOS Keychain sign-in lockouts across app signatures, hardened document translator requests with vector-outlined OCR and empty-scan guards, and improved OneScholar metadata integration.

### 2026-12-26

#### Changed

- Windows windows now adopt continuous rounded corners and preserve workspace sheets cleanly when maximized.
- Timeline route headings follow live cards smoothly, and Daily Reading places its preview action next to Plan.

#### Fixed

- Research Workbench bundles its verified Windows LaTeX engine, and the browser extension helper supports native file dragging on Windows. The Windows taskbar icon now uses a full-size icon treatment.
- Global Web search finds classic papers by title with all-time arXiv search, downloaded-pack matches, automatic settled typing and immediate Enter. inoDive Stop now ends its model run, repeated literature searches close with a clarification, and unfinished ino or active-agent composer drafts survive an inoDive restart.
- Windows caption icons share a consistent size and stroke, including when Maximize switches to Restore.
- In the full-screen Library, start multi-select from an item's context menu or with keyboard shortcuts. Selection actions show icons in compact layouts and labels together in wide layouts.
- Library scans and model changes wait up to five seconds for a busy database. Shortcut recording errors now follow the app language.

### 2026-12-25

#### Added

- Research Assistant runs scripts and programs in your project with the tools and environments you already have, on macOS and Windows. Long runs go on in the background, and the conversation continues by itself when they end.
- It does the same on a server or cluster you reach with `ssh`, including jobs of a scheduler such as Slurm, and brings the results back into the project. aPaper uses your own ssh settings and stores no host, key or password.
- Ask Research Assistant to continue later: at a time, on a schedule, or when a file such as your measurements appears in the project.
- For a decision with real trade-offs, Research Assistant can arrange a discussion. Several roles, each with a model of its own if you like, answer at the same time, and it sums up where they agree and differ.
- Papers from your Library, a literature search or your notes go straight into a project's `.bib` file with keys you can cite. Existing keys are kept, and details nothing confirms are marked.
- A new Skill, Experiment Execution, carries an experiment through its rounds in any field. Experiment Design keeps the plan and the rounds in a notebook inside the project.
- inoDive can scroll any page, list, sidebar or dialog for you, fill in fields, set sliders and lists, and move through menus with the arrow keys. Passwords, keys, account details and whatever confirms a deletion are always left to you.
- A timeline can be read as chapters: every milestone with what happened, why it mattered, what it builds on and the papers behind it.
- An empty Timeline shows which papers, years and notes the knowledge base already has, and prepares a request for Knowledge Steward with one click.
- Stored timelines are listed in the Knowledge sidebar with their notes. You can rename, delete or have Steward revise them there.
- When Steward has built a timeline, its receipt says what was stored and opens it.

#### Changed

- Research Assistant works on a long task for as long as it makes progress. A failed command, build or edit no longer ends its work; it reads the error and tries another way.
- The project permissions for network access and destructive operations now also apply to the commands Research Assistant runs itself.
- Commands in an isolated copy may use 8 GB of memory instead of 512 MB and run for 30 minutes instead of 10.
- One research turn can read four times as much from your knowledge base and no longer loses access to it after 15 minutes.
- inoDive knows how each view stands and how far it is scrolled, so it finds papers and settings that are further down.
- Each of inoDive’s five teaching styles begins and ends a step in its own way. The marks of one step are cleared when the next begins, and figures, tables and equations are found by their number.
- The timeline canvas is redrawn. Eras and research routes keep their names in view, turning points stand out, long quiet periods say how long they were, and lines between milestones no longer cross cards or lie on each other. Two arrows step through the eras one by one.
- Steward plans a whole timeline at once, shows you its title, eras and routes, and stores it after one answer. You can approve with the button or in your own words.
- Small corrections to a timeline, up to three milestones, are made without asking again.
- Papers on a timeline stand at the year they were published.
- The Primary Knowledge Base shows connections between bases in words, one row for each kind, and names the notes they join.

#### Fixed

- Reminders and scheduled continuations set in a Workbench conversation now start it at their time. Before, nothing happened.
- Research Assistant can create a file in a folder that does not exist yet.
- A project that was edited can be deleted from the Trash for good. Before, only untouched projects could.
- The full-screen Books shelf scrolls when it holds more books than fit.
- inoDive finds and marks passages that run over more than one line.
- Calling inoDive while you write to an agent leaves the keyboard in the message box.
- Asking Knowledge Steward for a timeline now creates one. Before, it asked for the same approval again, or stopped before anything was stored.
- Long replies continue where a provider's time limit cut them off instead of failing.
- Steward and the Primary Knowledge Base save notes and links that a model sent with small formatting mistakes, and name what is wrong when they can't.
- Searching a knowledge base for several Chinese terms at once finds notes.
- Notes that Steward files start the Primary Knowledge Base's own update when automatic updates are on.
- Reading, saving and checking notes is faster in knowledge bases with many quoted papers.

### 2026-12-24

#### Added

- Hold the inoDive microphone to speak and release to send, or tap for continuous listening. General settings now offer downloadable Whisper models and an Auto mode that uses a configured speech provider with offline fallback when a local model is installed.
- Quick Cite previews, copies and exports one paper or a selection in seven formats. BibTeX and RIS files use distinct keys for each paper.
- Paper Mentor and Research Assistant can read all seven citation formats at once and fill missing Library metadata. Existing details are preserved by default.
- inoDive can change the open document’s zoom, layout and page position, open or close the side panels, and resize or move the aPaper window.
- inoDive can compare up to four papers or books at once and look up your Knowledge notes, Daily Reading and Workbench projects while it helps you.

#### Changed

- PDF selections follow columns, highlights cover equations evenly, and copying, quoting or translating a passage rejoins words split across lines.
- Asked to read a paper with you, inoDive looks over the whole paper first, suggests a route and starts where that reading begins instead of on the page that happens to be open.

#### Fixed

- Daily Reading now switches to today’s papers each new day, even when aPaper stays open overnight.
- inoDive opens its island with an answer when work finishes.
- inoDive opens papers in Papers and books in Books, and knows about every document you have open.

### 2026-12-23

#### Added

- Research Insights now generate automatically for imported papers. You can prioritize a paper, pause or resume the queue, retry failed papers together, or turn off automatic generation in General settings.

#### Fixed

- Changes to your Library wait for background work to finish instead of failing with “Library unavailable”. Opening a paper no longer rewrites the whole Library file. If a change still can't be saved, its notice includes diagnostics you can copy.
- Only the conversation in view can guide you with inoDive. Switching away stops its demonstration, and requests from ino’s own bar take priority.
- Research conversations now run independently across sessions while keeping each session's turns serialized.
- Saved Dogzee links no longer show an unsaved warning when a background account check fails. aPaper retries the check automatically.
- You can retry a failed Paper Insight after automatic retries run out. Diagnostics now show the provider failure and request duration.
- Primary Knowledge Base maintenance can continue after a DeepSeek tool call returns no reasoning text.
- Knowledge Steward uses paper titles for citation links that would otherwise display a UUID or a shortened ID.

### 2026-12-21

#### Fixed

- Library metadata lookups pause after five consecutive connection failures and resume when connectivity returns or you request another lookup. Papers from the same journal share verified rankings and a 48-hour refresh window.
- On macOS, Library reads scanned and damaged PDF headers with on-device text recognition. Metadata fallback can repair broken Chinese and English text using the original page as evidence while preserving your edits.

### 2026-12-19

#### Fixed

- Knowledge notes distinguish the Properties heading from group names and align the Add group button with the remove buttons below.
- Sign-in stays available if a saved session becomes unreadable. Closing sign-in returns keyboard focus to the previous control. Dogzee keeps Retry available in Personal Center, the account menu and Models when it cannot read account details.

### 2026-12-18

#### Changed

- Knowledge Steward can compare selected papers with existing notes, verify source passages and save related notes and links together in a single recoverable batch.
- Paper Mentor, Knowledge Steward and Research Assistant can follow references and citing papers across research tasks and offer institutional browser searches when public results fall short.
- Replace Knowledge's narrow search popover with a centered note palette for recent notes and instant full-text search, and simplify the New Tab launcher.
- Sort empty-query Knowledge palette results by note update time across domains.
- Group Knowledge Markdown and domain archive exports in one submenu. Export domain packages as `.apkb` while retaining imports of `.apaper-domain` backups.

#### Fixed

- Retry and Re-translate now resume interrupted TR2 document translations and reuse completed translations.
- Knowledge Steward now reads paper passages before drafting literature notes, links unambiguous Library citations to their papers, and suggests valid IDs and folders after rejected edits. Conversations retry malformed model responses up to twice.
- Wake now resumes a conversation waiting on a browser tab. Conversations retry a failed refresh after resuming, and Go to tab reports a disconnected browser extension accurately.
- Stopping a conversation cancels its browser watches even after the assistant pauses for input. A watch now checks the exact destination and the original browser connection before continuing. Watch summaries omit private URL parameters.
- Ordinary questions can offer five choices again.

### 2026-12-13

#### Added

- Drag Markdown files into Knowledge domains or folders and move notes and nested folders within a domain. Copy a Library paper's absolute or workspace-relative path from its context menu.
- Open a changed note directly from Steward review in the focused Knowledge column. Knowledge and Workbench reviews share a top-left close button and Escape shortcut.
- Drag tabs to reorder open papers and Knowledge views, or move a Knowledge tab to another column. Press Escape to cancel.
- Knowledge Steward can organize a domain from selected papers, a Library folder, imported files or a topic alone. Each question shows its task summary, and follow-ups keep the controls collapsed.

#### Fixed

- Steward keeps task summaries through reopen, edit and retry, and preserves the original scope during clarification. Folder changes now move nested notes and folders together and can be undone in one step.
- Closing the Pulse panel while an action is retracting now brings it back from its current position without first drawing it farther into the capsule.

### 2026-12-12

#### Added

- Knowledge 2.0 brings independent research notebooks into one workspace, with offline Markdown notes, linked evidence, property comparisons, and scoped multi-hop search. Earlier Knowledge records remain available from the Knowledge menu.
- Direct Steward to maintain cross-domain syntheses in Primary. Source changes withdraw affected syntheses for review. The selected Knowledge scope also limits retrieval in Mentor, Workbench and Steward conversations.

#### Fixed

- Reconcile every directly linked metadata duplicate while preserving DOI conflict boundaries, retry automatically after active Mentor runs, remove idle saved conversations with settled duplicates, and keep multi-copy deletion atomic.

## [0.1.4] - 2026-11-25

### 2026-11-25

#### Added

- Receive rich announcements tailored to the app language and client. During use, the island shows a brief tap hint and a bell above the update button keeps unread messages accessible. Unread announcements open on the next launch, even offline.
- Find the aPaper QQ group invitation in About when using Simplified or Traditional Chinese.

#### Changed

- Narrowing the main window hides the library sidebar, switches side-by-side reading to one pane, then hides the inspector. Widening the window restores the selected layout in reverse order, using the same transitions as the manual controls.
- Use GPT 6.2 Sol at Medium as the Dogzee default for Paper Mentor, Research Assistant, and Knowledge Steward.

#### Fixed

- Restore the workspace and its announcement controls when reopening the main window from the Dock or Quick Research.
- Open the local workspace even when an AI assistant role profile cannot be installed or validated.
- When a provider rejects the selected reasoning level, try the same model's other eligible levels and remember the first successful level for matching requests.
- Scroll long drafts inside the message composer and keep its expanded height after sending.

## [0.1.3] - 2026-11-21

### 2026-11-21

#### Fixed

- Show the selected update package size and skip known-incompatible delta updates before download.
- Prevent update metadata checks from crashing when an appcast contains structured delta metadata.
- Recover the linked Dogzee management token when local credentials are missing, including optional account-service bindings.

### 2026-11-20

#### Fixed

- Request Documents access only after authorization, skip the step when access is already granted, and keep setup language state outside workspace data.

#### Changed

- Size the Quick Research shortcut button to its label.

## [0.1.2] - 2026-11-19

### 2026-11-19

#### Fixed

- Keep the reader’s parallel translation controls, settings, and model binding visible for every target language. When the original PDF already uses the target language, skip translation, keep the button in its default style, and show a floating-island notice. Reserve the red icon and badge for translation errors.
- Ask for confirmation before deleting a reader annotation.
- Hide passwords again when switching between sign-in, registration, and password reset, and keep each password field's visibility independent.
- Restore cached Ergouzi models at launch while refreshing in the background. Report local configuration failures separately from service response errors. After unlinking, remove Ergouzi providers and select a configured alternative when available.
- Show sending and error feedback when requesting Ergouzi registration and password reset codes. After a successful request, show a 30-second resend countdown in the button. Request a human check only when the service requires it.
- Save and check the first custom model provider even when an older binding uses a reasoning level its model no longer supports. Show specific feedback for invalid keys, model lists, and local configuration failures.
- Read PDFs whose text lives in form objects or that declare their cross-reference table unusually, such as some CNKI downloads, in Paper Mentor, the Knowledge Steward and the Research Assistant, and read the pages of PDFs that carry embedded files without sending the embedded files to the model.
- Remove a failed, rejected or pending attachment at any time, and stop a message from being sent while a rejected attachment is still in its draft, instead of answering as if the file had been read.
- Open a supplementary paper in the reader's second pane with an ordinary click, and open PDFs, Word documents, spreadsheets and text files from Paper Mentor or the Research Assistant beside the current paper or manuscript without changing the editor, build entry or compiled PDF.
- Show attached images, and sources opened from Knowledge details, in a viewer over the current window with the workspace blurred behind it, one close button and a compact tool strip. Images can be zoomed, panned, marked up, cropped and saved as a separate copy without changing the original; documents can be zoomed in and out.
- Keep the attachment and source viewer in front of everything in its window: opening a source from Knowledge details puts the details away and brings them back unchanged, with the same selection, scroll position and focus, when the viewer closes; Escape closes only the viewer.
- Show images and PDF pages directly on the blurred window without a white panel behind them, open PDF previews with the whole page in view, place the viewer's tool strip at the bottom of the window like the reader's, and zoom around the pointer with Command or Control and the scroll wheel.
- Send the images and PDFs you add to a quoted follow-up with that follow-up in the Research Assistant and the Knowledge Steward, and accept a follow-up with files while the main reply is still running, instead of refusing it or moving the files to the main draft.
- Remove an attachment with a click anywhere near its cross, instead of opening its preview when the click lands just beside the small cross.
- Keep each queued message's files with that message, so the next draft starts empty, and stop a follow-up from being sent as text alone while one of its files was rejected.
- Keep a quoted follow-up and its streaming reply, and the continuation after answering a question from the Research Assistant, below the earlier answer instead of above it.
- Load a Research Assistant reply's change card when the reply continued after you answered one of its questions, so it matches the full change review.
- Let Retry run again in the Research Assistant after a retry could not start, instead of silently ignoring later clicks and disabling Save and Build.
- Keep citation numbers fully visible beside punctuation, at narrow widths and in fallback formula and diagram blocks, and stop malformed blocks from printing raw diagnostics.

#### Changed

- Start new installations with an empty model setup. When updating, remove the old unconfigured placeholder and keep existing providers and model selections. Reset a saved reasoning level to Automatic if its model no longer supports it.
- Use a capsule control for the Quick Research menu bar shortcut. Press Escape while recording or click the clear button to remove the saved shortcut.

### 2026-11-18

#### Fixed

- Show models as loading while aPaper restores your Ergouzi subscription at launch, instead of briefly saying that no model is configured.
- Let Paper Mentor read, search and quote PDFs you attach to a conversation as evidence. Their citations open the PDF in the in-app preview at the quoted page with the passage highlighted, and show as unavailable once the attachment is removed.
- Outline figure, table and formula regions in Workbench review notes instead of shading them as selected text, and say when a citation could only be located to its page.
- Let a quoted follow-up research and stream its reply while the main Paper Mentor conversation is still answering, and the other way round. Each keeps its own progress, Stop and waiting messages, and stopping or failing one leaves the other running.
- Send follow-up questions about quoted text reliably and keep the main conversation usable when a follow-up fails, stops or is left waiting; waiting messages stay until you send, retry or remove them.
- Preview attached images, PDFs, text, Markdown, Word and RTF documents, spreadsheets and slides inside the app from any agent sidebar without leaving the current paper, with zoom and pan for images and an explicit option to open the file in its default app.
- Let Paper Mentor read and correct a Library paper's bibliographic details through the metadata editor's rules; the reply states what changed, and the Library and Reader update at once.
- Show the drop state only on the attachments panel while dragging files into an agent sidebar, instead of outlining the whole sidebar.
- Show citations whose source paper is no longer in the Library as unavailable instead of as grey sources that cannot be opened, and restore citations that were waiting for the Library to load.
- Require agreeing to aPaper's terms before continuing without signing in, with the same checkbox and guidance as signing in.
- Accept files dropped anywhere in the Paper Mentor, Knowledge Steward or Research Assistant sidebar, including over rendered answers, adding them to the current draft without sending.
- Show a message's images above its documents and question as one aligned group in every agent sidebar, keeping image proportions and wrapping to the sidebar width.
- Stack sentence-length answer choices one per row, using two columns only for short balanced pairs in a wide sidebar, with calmer styling and no stretched last item.
- Clear the composer immediately on the first send after launch, including after input-method composition, and show each message's own attachments without repeating earlier files on later messages.

## [0.1.1] - 2026-11-17

### 2026-11-17

#### Fixed

- Resume saved scoped Knowledge work after restarting, recover eligible failed jobs when current model dependencies become available, and retry transient model failures within each task's existing budget without enabling automatic discovery or reopening paused or cancelled work.
- Record failures in Knowledge supplements and reprocessing rounds correctly, preserving existing Knowledge and the specific reason for failure.
- Use shared capsule controls for Knowledge retry actions and clarify authorization failures without duplicate sentence punctuation in all five app languages.
- Keep scrolling inside the hovered floating island, including its header and padding, without moving the background page at scroll boundaries.
- Let Zotero imports use their existing identifiers or titles for metadata lookup, replace imported values with verified provider results, and retain the imported record quietly when no verified result is available. Prevent stalled lookups from remaining in progress indefinitely.
- Show nested folder submenus for Move To and Copy To, with parent folders remaining selectable.
- Keep Knowledge startup reads in a loading state during bounded recovery, discard cancelled startup results, and show localized failures instead of internal storage codes.
- Remove generic warning strips from inspector panel headers and hide the legacy Zotero folder membership repair entry.
- Keep the authorization page open when revisiting onboarding, and align Back and Continue with their navigation arrows.
- Simplify workspace permission controls to Allow and Authorized consistently in onboarding and General settings.
- Prevent concurrent aPaper instances from opening the same research workspace, with a localized Retry prompt.
- Preserve SQLite transaction locks during catalog identity checks.
- Restore question editing on failed or stopped Paper Mentor replies so users can edit and resubmit or retry the original question.
- Place Import Paper immediately below Rename in library folder context menus.
- Keep verified Dogzee model groups usable when an optional key-name migration cannot validate the provider's editable token response.
- Restore Knowledge Steward sedimentation cards and current task progress from saved conversations after reopening, and reconnect waiting requests to their background worker after restart.
- Use consistent inline feedback for failed agent responses and annotation actions.
- Use the shared adaptive dialog layout and action buttons for organization history and change reviews.
- Avoid displaying Unix timestamps as elapsed response times when an agent's start time is missing.

### 2026-11-16

#### Added

- Give research figures and generated views a shared app-style visual vocabulary, with verified source excerpts, remembered view state, and bounded choices prepared in the owning conversation composer.
- Add Import Paper actions to the library blank-area and folder context menus, with folder imports going directly into that folder.
- Let the Research Assistant copy original attachments into project files, open attached folders for editing, manage the project list, and read, write, move, or delete resources across registered projects.

#### Changed

- Apply model-specific reasoning presets when importing providers, including Dogzee models, and keep Model Settings and all conversation pickers consistent; unknown models use the full default effort list, including Maximum, with localized labels in all five app languages.

#### Fixed

- Preserve Kimi reasoning continuations with the model’s supported request fields while keeping internal reasoning separate from visible answers.
- Allow Workbench commands to load common Homebrew, MacPorts, Python, Java, TeX, and font dependencies, give package and plotting tools writable caches inside their isolated run directory, and avoid terminating commands when a cache file disappears during quota sampling.
- Include hidden files and datasets in project command workspaces, refresh affected project resources after assistant edits, and let system Python and Ruby resolve their runtimes. Report installed and successfully tested interpreters separately, with actionable command failure diagnostics.
- Avoid repeating the unconfigured model message beneath the Research Assistant setup card.
- Start a requested Knowledge reprocess or supplement for a paper as its own request even while background Knowledge processing is off, instead of failing with "Workspace Knowledge read unavailable"; say that the request was not queued when the processor genuinely cannot open.
- Show a Knowledge request that only reuses earlier results as "Processed earlier" with those earlier counts, instead of as a completed round with zero results, and open the operated papers’ current Knowledge through "View results", preserving Cards or Graph mode and focusing a single paper’s root card.
- Treat an empty entity response in the recognized source-summary text path at 8,000 Unicode scalar values or more as a retryable failure explained on the card, instead of recording that the paper has no new knowledge; empty results for short excerpts and for the relation stage are still accepted.
- Load the complete paged graph for a selected paper instead of the limited card neighborhood, while keeping its Library selection and root-card focus when switching views.
- Keep Back and other left-side content controls clickable while the sidebar is collapsed; reveal the temporary sidebar only after a brief dwell at the window edge and cancel stale reveals on resize, focus changes, or explicit sidebar actions.
- Use the shared dialog header and controls for Recent Organization and its change review, with consistent Restore, Undo, and Close buttons; align Knowledge retry actions with the app’s capsule controls.
- Keep conversation lists responsive with many sessions by presenting rows lazily and publishing latest-question summaries in batches.
- Avoid rerendering unchanged response blocks as the active answer streams, while keeping citation actions current.
- Avoid repeating Knowledge graph validation and serialization when the same presentation is delivered again.
- Keep the pointer stable while moving over interactive nodes, citation links, web sources, and buttons in agent responses.
- Render bold text consistently around adjacent Chinese punctuation in all three agents, including streamed responses and conversation history.
- Show that the app is up to date after a successful update check finds no applicable release; continue to report network and metadata errors separately.
