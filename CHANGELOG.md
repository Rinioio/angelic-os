# Changelog

Newest first. Every OS update is a signed `angelic_update.bin` in the `updates/` folder; the build number is in About and in the Network window.

## Build 40 (2026-12-12)
- **Sleep, second try:** deep sleep woke the real laptop (fans) but left the screen dark. Sleep now uses light sleep (s2idle), which keeps the screen hardware powered, and turns on wake-up for keyboards, USB and the lid. New Terminal command `sleep` (light) and `sleep deep` (the old deep sleep) so both can be compared on the laptop. Deep sleep is tested in the emulator; light sleep cannot be woken in the emulator, so it needs a real-laptop test.

## Build 455 (2026-12-30)
- Workshop: you can now type and edit the program yourself (click in the program box; arrow keys, Home, End, Delete, Tab; Ctrl+C copies the program, Ctrl+V pastes).
- Workshop: "Answers" box under the output, so programs that ask questions (input) get answers you type, separated by commas.
- Workshop: Back button (undo, remembers 8 earlier versions), Explain (plain-words explanation), Test it (Angel writes checks and runs them, shows passed/failed).
- Workshop: [copy code] and [copy output] links, run time next to "What it printed", [ren] to rename a saved program, and typing in the message box searches My programs.

## Build 452 (2026-12-30)
- Workshop: the heading of the My programs list no longer runs past the edge of the box.

## Build 451 (2026-12-30)
- Workshop: each saved program in the Open list now has a [run] button that opens it and runs it at once.

## Build 450 (2026-12-30)
- Workshop upgrades: Save and Open buttons (programs are kept in the folder my_programs on the data disk; Open lists them, click one to open it, click its x twice to delete it); five starter ideas in the empty program box; a Fix it button that sends the last error back to Angel; the Thinking box can be hidden ([hide]/[show]); chat can be scrolled with ^ / v buttons when it is long; long model names are shortened (for example qwen2.5-coder-1.5b); the language, brain choice, Ideas on/off and Thinking shown/hidden are remembered between sessions.

## Build 449 (2026-12-29)
- Deep bug check. Fixed: the black-box file kept the data disk busy, so formatting the data disk failed ("the disk is busy") and a shutdown could end with a not-cleanly-unmounted disk. The file is now let go before an unmount and reopened after a format.
- Fixed: with about 20 or more windows open, the last taskbar buttons ran off the edge and a stray icon was drawn over the Start button. Buttons that do not fit are now skipped and the smallest button is narrower.
- Fixed: Gabriel could show the wrong message when picking a drive that was no longer there; the driver check could misbehave if its built-in list file was missing.
- Every window was photographed (normal and maximized) and checked for overlaps; none found.

## Build 446 (2026-12-27)
- Copy check while reading: when a new lesson says the same thing as one already on that document's shelf (same important words in the answer, even with a reworded question), it is thrown away instead of kept.
- New button "Remove copies" (top of the Documents page): goes through every document shelf in the background and removes copies, including the same lesson hiding on a different document's shelf. The first copy is always kept. Lesson counts and the kit counter are updated.

## Build 445 (2026-12-27)
- Faster notebook lookups: Angel now keeps a saved index of her notes in memory. It is rebuilt only when a document changes, and let go after a quiet couple of minutes. In a test with 300 big documents (120,000 notes) a lookup went from about 0.6 s to 0.03 s, and the notebook counter no longer re-reads every file (no more screen pauses).

## Build 444 (2026-12-27)
- Fixed: on the Coding skills page the "Fix her mistakes" button was cut off by the bottom of the window. The page is a little tighter now, so the button is fully visible.
- Fixed: on the Brain tab the first line of text was partly hidden under the button row; it is moved down.
- A full look through every Halo Academy tab and page found no other overlapping buttons.

## Build 443 (2026-12-27)
- New "Graphs" page on the Brain tab: a box that shows each limit in red when it is reached (training kit 100 new lessons, full lesson lists, notebook 90%, full document shelves, flat exam scores), and four charts with the limit lines drawn: new lessons since the last kit, all lessons, notebook fullness, and exam / document quiz / brain quiz scores.
- Her training is now written to a history file (angel_history.txt) every few minutes while something changes, and a Log line says "Limit reached: ..." the first time a limit is hit. The charts start empty and grow from this build on; the score charts use the exam and quiz files that already exist.
- Brain tab: the Re-test button is narrower to make room, and an old label that was drawn underneath the Brain map button is gone.

## Build 441 (2026-12-27)
- New "Quiz file" button (Documents page): quizzes her, with her notes, on just the file picked in the File bar.
- New "Quiz brain" button: asks the same kind of questions twice, first with her notes, then to her brain alone (notebook off), and shows both scores side by side with the last time. Load a brain first; a small untrained brain scoring low is the normal starting point.
- Runs on a background worker so the screen stays usable; the black box marks it as a brain job.

## Build 440 (2026-12-26)
- Fixed: the "New lessons since last kit" number dropped when a finished document was read again. The lessons were still on the shelf; only the count was reset. Now the count always matches what is on the shelf, and numbers that were already too low are corrected at start.
- A document that changed size is read again from the start, but its lessons are kept (before, its shelf was erased).
- Tests that read the disk right after a kill now replay the disk journal first, so they stop failing at random.

## Build 439 (2026-12-26)
- Much bigger notebook for big documents: she can now read up to 2,000 files, and keep up to 200,000 notes (the number grows with the computer's free memory; small computers keep the old 20,000). She remembers up to 500 documents (was 100), and the file picker lists up to 700 files.
- The Documents page notebook line shows the new limits and re-counts every five minutes.
- Note: a very big notebook makes each answer slower, because she looks through all of it.

## Build 438 (2026-12-26)
- The Documents page now shows how full her notebook is: files used out of 140 and notes used out of 20000. Green is fine, yellow from 70%, red with a warning from 90%.

## Build 437 (2026-12-25)
- New "black box": every few seconds Angel saves a small note on the data disk with what she is doing and how much memory is free. If the computer restarts by itself, the next start opens a "Last stop" window that says what she was doing and the most likely reason (out of memory, a program error, or a power/hardware reset).
- The brain-loading steps (copy, check, test new, test old) are marked in that note, so a restart while loading a brain names the step.
- A program error (crash) is written down and then the computer restarts cleanly. A short history is kept in angel_crashes.txt on the data disk.

## Build 436 (2026-12-25)
- Get texts can now fetch official Python and JavaScript reference pages (docs.python.org and MDN). Press the "Topics come from" button until it shows the one you want.
- Type a word like "math" or "array", or press "Batch on this theme" or "Surprise me" to get several pages from a built-in list. Pages she already has are skipped.
- Code examples on the pages keep their line breaks, and side menus are left out.
- Pages are saved only to the downloads folder on the data disk, like every other Get texts page.

## Build 435 (2026-12-25)
- Trials in steps. About 3 out of 5 Trials are now cut into 3 smaller versions of the same puzzle (25 kinds: knapsack, queens, edit distance, paths over a grid, coin ways, huge Fibonacci and power remainders, egg drop and more). Each step has its own answer, so each is checked by running the program.
- A step that passes is kept as a lesson, and the next step starts from that working program, which the teacher is shown. A step that fails is retried again and again (up to 50 tries), and only that step.
- Trials no longer ask other languages to confirm the answer, because Angel worked the answer out herself. This makes them much easier for a small teacher to pass.
- Fixed a wrong answer in the Trial "strings of 0 and 1 with no two 1s together" (found by checking every Trial type against an independent program).

## Build 434 (2026-12-25)
- New "Trials" level at the bottom of the Questions list on the Code tab. Angel makes very hard puzzles herself (about 55 kinds: queens on a board, knapsack, cheapest roads and cables, partitions, edit distance, huge modular powers, mazes of blocked squares, egg drop, nim and more) and works out the answers.
- A Trial is never thrown away at the first miss. The teacher gets the same puzzle again and again until a program passes it, up to 50 tries, and Stop works at any time. Each miss shows as "Trial: try N of 50".
- Trials have their own bar and counter ("Trials 3/25") and are kept apart from the other levels.
- Fixed: levels 10 and up (Titan, Cosmic, Infinite) now save and come back after a restart.

## Build 432 (2026-12-25)
- Two more big coding question banks for Angel's practice. Bank 3 adds about 175 everyday question types (letters and words, sentences, money, clocks and calendars, lists, grids, rules and errors, dictionaries and classes). Bank 4 adds about 135 harder types (functions that call themselves, sorting and searching steps, bits, primes, counting ways, mazes and maps, number bases, matrices). In an offline run they produced about 40,000 different questions, all with answers worked out by the program itself.
- A weak teacher (1.5B or smaller) now gets a much wider mix of questions at every level.

## Build 431 (2026-12-25)
- Two more question banks for the Code tab. About 240 kinds of questions in all, about 12,000 different questions in a test run. A second everyday bank (dictionaries, stacks, queues, ordinals, pig latin, fizz buzz, grades, interest) and a ladder of harder families for Expert and up (primes, number bases, roman numerals, 3n+1, knapsack, longest common subsequence, edit distance, N-queens, catalan, derangements, big factorials). Every answer is worked out by the program.

## Build 430 (2026-12-25)
- Big question bank for the Code tab: about 118 kinds of everyday coding questions (words, sentences, numbers, lists, number tricks, small bug fixes), each made from fresh words, numbers and lists, with the answer worked out by the program. Over 4,000 different questions in a test run. Three out of four of Angel's own questions now come from the bank for Easy, Medium and Hard (and some at higher levels), so she no longer keeps asking things like reversing a word.

## Build 429 (2026-12-25)
- Brain map now also lists questions she got wrong on her last exam (the exam saves its misses). Page spacing tightened to fit.

## Build 428 (2026-12-25)
- Brain tab: new Brain map button. Bars show how many lessons she has in each topic, in coding and from documents, with the number she is unsure of. Below it lists questions she could not answer, each with a Look it up button that fetches a page about it.

## Build 427 (2026-12-24)
- Documents page: new Browse button. Lists every lesson she kept from a document (question and answer), with Prev/Next document, Up/Down, and a Remove this lesson button.

## Build 425 (2026-12-24)
- Documents page: new Quiz her button. She is asked 20 random lessons from her documents, worded a different way, and the score is shown and saved (with the last score for comparison).

## Build 424 (2026-12-24)
- Angel can now keep lessons from up to 100 documents (was 30). The lookup limits (files and lesson chunks) were raised to match.

## Build 423 (2026-12-24)
- Progress tab: the token lines no longer overlap the drill text; the exam chart is a little tighter to make room.

## Build 421 (2026-12-24)
- Halo Academy Progress tab now counts the teacher's tokens (what goes in and what comes out), for this start and all time, with a Reset button. Cost shows $0 because the teacher runs on your own PC. If a teacher does not report its tokens, the count is estimated.

## Build 420 (2026-12-24)

- Documents page: the file button now opens a drop-down list of all the text files. A file she has read all the way is green and says read, a partly read one is yellow, a new one is plain, so you do not pick one twice. Up and Down scroll a long list; picking a file or Close shuts it.

## Build 418 (2026-12-24)

- Get texts: the progress bar stays full when a batch is finished instead of going empty.

## Build 416 (2026-12-24)

- Fixed: the lessons she learned from documents were not in the training kit. They are now (each question and its other wordings with the answer), and they count toward the kit's new-lessons bar, so a new brain can learn what she read.

## Build 415 (2026-12-24)

- Get texts: you choose how many pages a batch fetches (Pages: 5, 10 or 15). The Batch and Surprise me buttons use it.
- New option on the Get texts page: Look up a page when she can't answer a question (only when idle). When Angel could not answer a question and nobody has used the computer for 2 minutes, she picks the key words of the question, fetches one Wikipedia page about them and learns from it. At most 5 pages a day, each question is tried once, and it waits for the network.

## Build 413 (2026-12-24)

- Get texts now has batches: type a theme (like space) and press Get 12 on this theme, or press Surprise me (12) for random pages. Angel finds the pages, fetches them slowly (kind to the site), skips pages she already has and pages that are too short, keeps the start of each article (the main facts), then learns from each one in turn. A bar and messages show where she is; Stop ends it.
- She can now keep up to 30 documents (it was 12).
- Fixed a bug in the text cleaner that could add leftover junk to the end of a fetched page.

## Build 411 (2026-12-24)

- New: Get texts (Halo Academy, Brain tab, Documents page, Get texts button). Type a topic like Mars or paste a web address and Angel downloads it, turns it into plain text (no menus, scripts or odd letters) and saves a .txt file in the downloads folder of the data disk. The new file is picked on the Documents page, ready for Learn from it. Topics come from Wikipedia or Simple English Wikipedia (a button switches). It only writes to the data disk downloads folder.

## Build 409 (2026-12-24)

- Learning from code files (Documents page): the code keeps its indentation, so Python reads correctly, and the file is cut into pieces just before a new function or class instead of in the middle of one.

## Build 408 (2026-12-24)

- With a small teacher (about 1.5B or less), Angel now makes up the coding questions herself and the teacher only writes the programs that solve them. Before, the small teacher spent each turn trying to invent a question and mostly failed. The sandbox and the second-language check still verify every answer. The Academy log says so once.

## Build 407 (2026-12-24)

- Angel's own question maker now also asks "find the bug" questions (a program that subtracts instead of adds, a loop that stops one short, a comparison pointing the wrong way, a counter that starts at 1).
- No one kind of question can fill her list any more: each kind gets a few places, and the allowance grows as the list grows, so she spreads across many kinds.

## Build 406 (2026-12-23)

- Angel's own question maker now invents everyday-programming questions too, not just number puzzles: text handling, filtering and sorting lists, dictionaries, a small counter class, two functions together, recursion, adding and removing list items, counting different values, a grid diagonal, catching an error, and fizz buzz. Answers are worked out by the program, so a small teacher model is not needed to invent them. Every other question is one of these.

## Build 404 (2026-12-23)
- Fixed a screen bug on the Teacher tab: with "Model list" open, the "Study one topic" row was drawn over the list and its buttons sat on top of the third Download button (a click there could start a study run). That row now hides while the list is open.

## Build 403 (2026-12-23)
- Fact-check and Teacher check now show a progress bar on the Options tab, next to the Fact-check button, with the website she is asking right now (Wikipedia, Simple English Wikipedia, Wiktionary, Wikidata, Stack Exchange), the lesson number and how long is left. The Re-test page shows the same website name and how many lessons each source has backed up so far.

## Build 401 (2026-12-23)
- Halo Academy, Brain tab: new "Re-test" page. Re-test lessons runs the teacher check on all lessons and then the fact-check, one after the other. Re-test coding answers makes the teacher work out each invented challenge's answer on its own; a different answer is listed as suspect. Suspect challenges are removed only when you press Remove suspects.

## Build 400 (2026-12-23)
- Documents: besides questions and answers, the teacher now writes a short note in simple words for each piece of the document. A note is kept only when most of its words are in that piece, then it goes on the document's shelf, so Angel can answer a question about the document from the notes, in simple words, and says which document it came from. The page shows how many kept lessons are notes.

## Build 399 (2026-12-23)
- Documents page: two progress bars. "Reading" shows how far through the document she is, with words read out of the total. "Understanding" shows how many of her answers the document backs up. A line shows how many words she is looking at right now, with the start of that piece.

## Build 398 (2026-12-23)
- Halo Academy, Brain tab: new "Documents" page. Pick a text file on the data disk (notes, a textbook, code, a story), press Learn from it, and Angel reads it a piece at a time with the teacher. A question and answer is kept only if the words of the answer are really in that piece of the document, so made-up answers are thrown away. Stop pauses it and pressing it again goes on from there. Forget it removes what she learned from that file.
- Each document gets its own shelf (up to 12 documents). Angel searches the shelves when you ask her something and says which document the answer came from.

## Build 396 (2026-12-23)
- Halo Academy: in Auto, the coding questions now stay within what the teacher's size can manage, read from its name (up to 1B: very easy and easy; up to 2B: medium arrays and strings; up to 4B: medium objects and functions; bigger or unknown: no limit). The log says what it chose. Pick a level on the Questions button to go higher.

## Build 395 (2026-12-23)
- Halo Academy, Code tab: new "All: Yes/No" button next to the Queue buttons. With All: Yes, a queue makes that many new lessons in each of JavaScript, Python and Lua, taking turns, and the bar shows all three together. A language whose list is full is skipped.

## Build 394 (2026-12-23)
- Halo Academy, Code tab: new "Queue 100 / 500 / 1000 / 4000" buttons. Angel makes that many new coding lessons by herself, run after run, with a progress bar and a "Queue 37/500 kept" counter. Stop coding lessons ends it and saves everything. A queue only makes new challenges and gives up after 150 ideas in a row with none kept.
- Each language can now hold up to 4,000 invented challenges (was 1,500).

## Build 393 (2026-12-23)
- Halo Academy: when a checker program in another language (often Lua) crashes, that check is skipped instead of throwing away a good challenge. At least one other language must still agree, so wrong challenges are still rejected.

## Build 392 (2026-12-23)
- Workshop: room for thinking models. Coding answers and the ideas step may use up to 4,000 new tokens (was 1,500 and 200), and the default memory sent to Ollama is 8,192 (was 4,096). The thinking pane keeps up to 20,000 characters.

## Build 391 (2026-12-23)
- Fixed: in Halo Academy's Teacher tab, the list of brains printed on top of the Study-one-topic row. The topic row moved lower (under the answer-length setting) and the help text is shorter.
- Fixed a cut-off help line about LM Studio's context length.

## Build 390 (2026-12-23)
- Workshop: the file list now closes by itself when you send a message, so the program box is visible again.

## Build 389 (2026-12-23)
- Workshop: Chat mode (button next to Brain). Just talk with the teacher (or Angel's own brain): plain chat instructions, longer memory, longer answers. The program box, running and ideas are paused and nothing is lost; turn Chat off to build again.

## Build 388 (2026-12-23)
- Workshop: Brain switch (top right). "Brain: Teacher" uses the model from Halo Academy; "Brain: Angel's own" uses her own brain file (angel_model) on this computer, streamed live, with Stop. Use it to test how well she codes by herself.
- Workshop now says which model is answering: in the chat when empty, in the Thinking title and in the status.

## Build 387 (2026-12-23)
- Workshop: bigger Thinking pane. Brains that show their thinking stream it live; for the others Angel now starts each answer with a one-line plan, shown there.
- Workshop: ideas. After a program runs fine, Angel suggests three short ideas as buttons; click one and she builds it. "[Ideas on]" turns this off. If you start typing while she is still thinking of ideas, she stops and answers you.

## Build 385 (2026-12-23)
- Workshop: pictures. Attach a png, jpg, gif, webp or bmp (up to 2 MB). When you send, a vision model looks at it first and describes it, then the coder writes the program from that description.
- The picker has an "Eyes for pictures" button: it picks a vision model automatically (names like llava, qwen-vl, gemma3) or cycles the models Halo Academy found.

## Build 384 (2026-12-22)
- Workshop: Attach button. Pick up to 3 text files from the data disk (folders work); Angel reads the start of each one together with your next messages. Click a file again to remove it. Pictures and programs are refused.
- Workshop buttons are now Send, Stop, Attach, New.

## Build 381 (2026-12-22)
- New app: Workshop (Start > Apps > Workshop). Tell Angel what to build in the chat on the left; the program appears on the right as she writes it, with her thinking shown under the chat. She runs it in the sandbox, shows what it printed, and if it fails she reads the error and fixes it (up to two tries).
- Pick JavaScript, Python or Lua. The brain is the model chosen in Halo Academy (a bigger coder model on your PC gives much better programs). Last program is saved on the data disk as workshop_last.
- The desktop can now hold 32 windows (it was 24).

## Build 377 (2026-12-22)
- Full overnight test: all 188 test files pass.
- Layout polish: Tasks window columns no longer overlap long app names; Progress tab labels no longer touch their bars; Lessons tab hint fits the window.

## Build 375 (2026-12-22)
- The teacher limit meter now works per topic. Click the Topic button on the Teacher tab and the verdict and bars show that topic (new ideas, repeats) plus one bar for coding repeats. A topic where the teacher repeats itself shows red, so you can move on to another topic. The numbers are still kept per teacher model. (The earlier whole-teacher counts from Build 373 are not carried over.)

## Build 374 (2026-12-22)
- USB hotplug fix: pulling out a USB mouse receiver and plugging it back in now works without a reboot. The desktop used to keep the dead device marked as open, so a device that came back under the same number was ignored. A removed device is now closed and forgotten, and a new one is picked up within a second. The serial log shows HERMES_INPUT_REMOVED and HERMES_INPUT_ADDED. A new hotplug test unplugs and replugs a virtual USB mouse twice.

## Build 373 (2026-12-22)
- Teacher limit meter at the bottom of the Teacher tab: three bars (new ideas, repeated ideas, programs that work) and a one-line verdict (still giving new ideas / starting to repeat itself / repeats itself a lot: it will not offer much more). Counted per teacher model and saved on the data disk; a different model starts again from zero.

## Build 372 (2026-12-22)
- The teacher's Python requests (first try, fix, and second programmer) now say it may import math, string, collections or itertools, and no other module.

## Build 371 (2026-12-22)
- Her Python sandbox can now import collections (Counter, defaultdict, deque) and itertools (permutations, combinations, product, chain, accumulate, islice, zip_longest, groupby and more). They are written in Python and loaded only when a program imports them. A new host test checks 14 programs against real Python. Classes with __iter__ now work in for loops. json, re, datetime and generators (yield) are still not supported.

## Build 370 (2026-12-22)
- Topic sessions: on the Teacher tab, click the topic button to pick one of the 8 topics, then press Study 30 min, 1 hour or 3 hours. Angel and the teacher talk only about that topic until the time is up. Her built-in questions come first, then the teacher keeps writing new ones (never repeating what she knows). At the end the usual kit and fact-check steps run.

## Build 368 (2026-12-22)
- Typo practice: a button on the Brain tab. The computer makes misspelled versions (swapped, missing, doubled or neighboring letters) of the questions of lessons she can trust and keeps them as other ways to ask. No teacher is used, and the answers stay the checked ones. Pressing it again adds nothing twice. They go into the next training kit.

## Build 367 (2026-12-22)
- Tighter repeat check: a new coding challenge is refused when its question or its task shares about 3 of every 4 key words with one she already has, so reworded copies no longer get in.

## Build 366 (2026-12-22)
- Three strikes: a coding challenge that fails its lesson 3 times is parked so each run moves on and the teacher invents new ones. The log says how many are parked. "Fix her mistakes" lets her try them again.

## Build 365 (2026-12-21)
- Coding lessons: small teachers often answered "how do I print hello world" instead of the three lines (Q, TASK, ANSWER). The first Auto level now asks for a small calculation instead of printing text, and the request includes a worked example and says the task must not contain the answer.

## Build 364 (2026-12-21)
- Teacher programs: curly quotes, long dashes and no-break spaces are turned into plain characters (they caused "invalid character" errors), and a "CODE:" line the model repeats inside its code block as a comment is dropped, so it no longer ends up in the saved lesson.

## Build 363 (2026-12-21)
- Log tab: new "What she asks" button shows every question she sent to a teacher and the answer that came back (and what her own brain was given and wrote in Test her brain and the Exam). "Show the log" switches back. Kept in memory only.
- Test her brain / Exam: her lessons store a program on one line with " | " between its lines and "Example:" in front, and her brain copied that, so her programs failed with a syntax error. The "Example:" is now dropped and " | " turned back into line breaks before her program runs.

## Build 361 (2026-12-21)
- Much stricter checks on coding lessons the teacher invents, so a small teacher cannot teach her bad code:
  - The task may not already say the answer ("print 10"), and the answer may not be an error, "none" or "undefined".
  - The program may not use random numbers, the clock, input, files, eval or other tricks (words inside quoted text are fine).
  - It must do real work: a program that only prints typed-in numbers or text is refused.
  - It must use what the lesson is about (for example upper for "uppercase", sort for "sort").
  - All three languages must agree: after the first program, a second and a third programmer write it in the other two languages, and every answer must match.
- The teacher gets 400 tokens for each of those programs.

## Build 359 (2026-12-21)
- Fix: a coding program that ran in about half a second was refused as "too slow" on a computer with a slow disk, because the time spent writing the log line was counted. The run time is now measured once, before logging.
- Teacher check: a small teacher (1.5B or less) is asked for only YES or NO. An answer in words such as "The answer is correct." or "That is incorrect." now counts too, so fewer lessons end up "unclear".

## Build 358 (2026-12-21)
- Fix: coding lessons stopped with "the teacher's answer was far too long" when the teacher (especially a thinking model, or with 4x longer on) wrote a long streamed reply. The reply buffer is now 1.5 MB instead of 120 KB.

## Build 357 (2026-12-21)
- Teacher replies: a reasoning model's <think>...</think> part is now skipped even when it is thousands of characters long (replies are read up to 12,000 characters, not 800). If a reply ends while the model is still thinking, the log says so and suggests 4x longer or a non-thinking model.

## Build 356 (2026-12-21)
- Lessons tab: new "Teacher check unsure" and "Teacher check all" buttons. The teacher reads each lesson and says whether the answer is right. A lesson it says is wrong is marked unsure (?) and the log shows what it suggests. A teacher over 1.5B that agrees marks the lesson checked (+); a small teacher that agrees only removes the unsure mark, and never overrules a lesson a web source backed up. Coding lessons and lessons you corrected are skipped.

## Build 354 (2026-12-20)
- Coding lessons: the teacher is now asked for the program first (CODE:) and the one-sentence explanation after it, with room for 400 tokens, so small teachers no longer run out of room before the code. Python and Lua programs may use several lines.
- When the teacher sends no program, the log shows the start of what it said.

## Build 353 (2026-12-20)
- Code tab: while her own brain writes a program (Test her brain, Exam), the end of what she has written so far shows live in the "She wrote:" box.

## Build 352 (2026-12-20)
- Test her brain / Exam: opening sentences before her program are skipped (up to 6 lines), she is asked to start with the first line of code, and she gets more room (320 tokens) to answer.

## Build 351 (2026-12-20)
- Test her brain / Exam: a line of talk before her program ("Here is the program:", or just "python") is now removed, so it no longer causes a syntax error on line 1.
- When she fails, the log now shows the start of what she wrote, so you can see why.

## Build 350 (2026-12-20)
- Brain tab: new "Mark as done" button sets both training bars back to zero without making a kit.
- Brain tab: when there is no saving disk, a red line says the bars start over after a restart.

## Build 349 (2026-12-20)
- Cross-language check: when the teacher invents a coding challenge, a second program is now written in a different language (JavaScript and Lua lessons get a Python check, Python lessons get a Lua check). Both programs must print the same answer as the expected one before the lesson is kept.

## Build 348 (2026-12-20)
- Her mistakes are now tracked. A question she gets wrong on her own, in Test her brain or the Exam, is logged as an open mistake for that language.
- The wrong ones go back into the lesson pool. A mistake from Test her brain is reset so the teacher teaches it again. A mistake from the Exam, which was a fresh question, is kept as a real challenge instead of being thrown away.
- The Coding skills page (Brain tab) has a new bar, "Her mistakes (fixed)", showing how many mistakes she has fixed out of all she has made, with the open counts for JavaScript, Python and Lua.
- New "Fix her mistakes" button on that page: it starts the coding lessons with her open mistakes first (the teacher writes them again and the sandbox checks them).
- Test her brain tests her open mistakes first. A mistake counts as fixed only when she solves it herself, with no teacher.
- New tests for the mistake tracking and the fix button.

## Build 346 (2026-12-20)
- New Exam button on the Code tab. It makes 10 fresh coding questions for the chosen language and level (the answers are worked out by her own code, not by a teacher), skips any she has ever been taught, and has her own brain write each program with no teacher. The sandbox checks the output. The score is kept for each brain file, and the log says how the brain before it did, so you can compare an old and a new brain fairly. The exam questions are thrown away afterwards and never added to her lessons.
- The buttons on the Code tab row were resized to fit the new button.
- New test for the exam.

## Build 345 (2026-12-20)
- The training kit now only holds lessons that can be trusted without the person checking them: lessons a program tested in the sandbox, lessons a fact-check backed up with a source (the "+" ones), lessons you corrected, and her own fixes. Lessons that only the teacher vouched for stay as notes until a check passes them. This protects the new brain from a small teacher's mistakes.
- New checkbox on the Brain tab: "Kit: only lessons that were tested or checked (safest)", on by default. Turn it off to put every lesson she is sure of into the kit like before. A line below it says how many lessons are waiting for a check.
- The "new lessons since last kit" bar counts the same lessons the kit will hold.
- If nothing is checked yet, making a kit says so and tells you what to run first.

## Build 344 (2026-12-20)
- The training kit now asks Windows (and macOS) not to go to sleep while it trains, because training takes a long time and a laptop would otherwise sleep partway through. Closing the lid still puts a laptop to sleep, so the kit tells you to keep the lid open and plug in the charger. The kit's README says the same.

## Build 343 (2026-12-20)
- Tighter coding check: a new challenge is thrown away if the program just has the expected text typed into it (3 or more letters on a line) and the task never said that text. Before, only hardcoded numbers were caught. Tasks that spell the text out ("print the word hello in capital letters") still count.
- New test for it.

## Build 342 (2026-12-20)
- The Questions button on the Code tab now opens a drop-down list of all 13 levels (Auto to Infinite) to pick from, instead of cycling one level per click. The current level is marked with ">". Click a level to choose it; click anywhere else to close the list.
- New test for the drop-down.

## Build 341 (2026-12-20)
- Coding lessons have their own lists: one each for JavaScript, Python and Lua, with room for 500 lessons per language. They no longer compete with the 100-lesson list that everything else shares, so coding practice cannot push out other lessons (or the other way round).
- Lessons she already has in the old shared list are moved into the right coding list once, the first time you open the Code or Lessons tab. Nothing is deleted.
- The Lessons tab, training kit, lesson backup/restore, undo and Angel's own lookups all include the coding lists. Angel can now search up to 3,400 lesson snippets at once.
- The Brain tab's "lesson lists are full" warning counts coding lists too (full at 500).
- New test for the move; older tests updated for the new file names.

## Build 340 (2026-12-20)
- Coding lessons no longer repeat: a new challenge is refused if its key words match one she already has (so "how do I print out hello world?" and "how to print hello world in lua" count as the same), or if its task text is the same.
- Test updated: reworded copies from the teacher are refused and only one is kept.

## Build 339 (2026-12-20)
- The coding challenge bar now works in rounds. When she has passed every challenge and the teacher starts inventing new ones, the bar starts over at 0 and fills toward 20 new challenges ("Round 2: 4 of 20"). It is no longer stuck full and creeping up by one. The all-time total is still shown beside it.
- Rounds are remembered for each language.

## Build 338 (2026-12-20)
- The fact-check remembers what it has proven: a lesson that Wikipedia or another source backs up is marked as fact-checked (a "+" in the Lessons tab) and left out of later fact-checks, so she stops looking the same lessons up again. Unsure lessons and ones no source could confirm are still asked again later.
- The Lessons tab and the fact-check no longer stop at 200 lessons: they now cover every lesson file (up to 900).
- New test for a full set of 900 lessons; fact-check tests updated.

## Build 337 (2026-12-20)
Safe shutdown, expanded.
- Fixed the disk being checked at every start: after Angel had used her real brain (a GGUF file), that file stayed open from the data disk, so shutdown could not unmount the disk cleanly. Shutdown and restart now stop any answer being written, let go of the brain file, then unmount.
- The physical power button now does a safe shutdown (disk unmounted, external drive told to spin down) instead of doing nothing.
- New tests: shutdown with a brain in use, and the power button.

## Build 335 (2026-12-20)
Night check: spelling and layout pass over every window.
- Fixed text that was cut off or overlapping: Music "Rpt:Off" button, Paint "Select" button (now "Sel"), Teacher tab memory value overlapping its + button, Halo Academy Fixes tab lines running off the edge, Code tab buttons covering the description, Minesweeper flag button, Sudoku description.
- Fixed wording: "1 items" and similar one-versus-many mistakes (Files, lessons, minutes, downloads, notes, checklists); "Best -0" in Sliding Puzzle and Lights Out; Angel's weather error no longer shows a blank city.
- Terminal help now wraps at spaces instead of cutting words in half.
- American spelling on screen: color, neighbors, organize, math, practice, Analyze, license, tire.
- Test updates: Tasks and Academy 3 tests no longer depend on old window counts or tab positions.

## Build 329 (2026-12-20)
- Training kit fix: the kit no longer downloads the newest llama.cpp, whose converter broke ("cannot import name ModelBase"). It now uses older known-good versions and tries several in turn.
- If the last step fails, the trained model is kept. Running the kit again skips the training and only finishes the conversion (or run it with --finish).

## Build 328 (2026-12-20)
- Brain tab: two progress bars show when it is time to update her brain: "New lessons since last kit" and "Coding lessons since last kit", each out of 100. When one fills up it says to make a training kit. A red note appears if a lesson list is full and older lessons are being dropped.
- The automatic kit now also starts when 100 new coding lessons have been passed, not only 100 new lessons overall.
- The Brain tab controls below the bars moved down a little to make room.

## Build 325 (2026-12-20)
- Code tab: new "Test her brain" button. Her own brain (angel_model.gguf) writes 10 coding programs by itself with no teacher; the sandbox runs them and checks the answers. Only challenges the teacher already passed are used, at the question level picked for that language.
- Brain tab, Coding skills page: each language now shows "On her own: X of Y tried", so you can see whether training a new brain on the coding lessons really made her better. The results start fresh whenever the brain file changes.

## Build 323 (2026-12-20)
- Code tab, Questions button: three more levels after Divine: Titan (sums of primes, factorials modulo a number, divisor counts, repeating decimals), Cosmic (matrix chains, kings on a board, cheapest grid paths, binary tree counts) and Infinite (huge Josephus circles, partition numbers, knapsack, palindromes in two bases). Twelve levels above Auto in all.
- Her templates were checked against independent Python code (707 questions). Question wording now says 2nd, 3rd and so on correctly, and a kings-on-a-board question that could run for ages was limited.

## Build 321 (2026-12-20)
- Code tab, Questions button: three more levels after Legend: Genius (counting primes, modular powers, huge sums, amicable numbers), Mythic (partitions, blocked grid paths, maximum subarray, Stirling and Bell numbers, fewest jumps) and Divine (domino tilings, euler totients, inversion counts, distinct subsequences, palindrome products). That makes nine levels above Auto.
- Her own templates for the higher levels were checked against independent Python code (888 questions, no wrong answers).

## Build 319 (2026-12-20)
- Code tab, Questions button: three harder levels after Hard: Expert (nth prime, digit sums over ranges, longest runs), Master (Josephus, lattice paths, edit distance, partitions, coin change) and Legend (N-Queens, longest rising run, knapsack, derangements, subset sums). The answers for her own templates are worked out in the OS and were checked against independent Python code.

## Build 317 (2026-12-20)
- Code tab: new "Questions: Auto / Easy / Medium / Hard" button next to the language button, remembered for each language. Easy is the beginner set, Medium adds lists, strings and small functions, Hard adds small algorithms such as primes, fibonacci, gcd, collatz and binary.
- When she has passed everything at the chosen level, her teacher invents new questions at that level. If the teacher cannot, she makes some herself from templates with answers worked out in the OS. Each saved challenge remembers its level.

## Build 315 (2026-12-20)
- Coding lessons: the limit on new challenges per language went from 300 to 1,500, so she can keep learning much longer before the Code tab runs dry.

## Build 313 (2026-12-20)
- Halo Academy, Brain tab: new "Coding skills" page (button top right). For JavaScript, Python and Lua it shows how much she has passed, a level (just starting to very strong), her share of all her coding knowledge, and progress bars for seven skill areas (basics, numbers, text, lists and tables, loops, functions, choices and errors).

## Build 310 (2026-12-19)
- The Write box ("write a program that ...") now works in Python and Lua as well as JavaScript, using the language picked in the Code tab.
- Halo Academy, Teacher tab: new "Teacher memory (context length)" setting (up to 65536 tokens) that is sent to Ollama with every question, and "Teacher answer length" (normal or 4x longer) so the teacher can give longer answers. LM Studio and other servers take the context length only when the model is loaded there.
- Fixed: a Python program whose last block ended at the very end of the text (for example a final try/except) was rejected as a syntax error.
- Fixed: a teacher reply wrapped in a python or lua code fence is read correctly.

## Build 305 (2026-12-19)
- Lua joins JavaScript and Python as a coding-lesson language (press the Language button in the Code tab). It has its own 40 challenges and results file.
- Lua is the real Lua 5.4 (MIT licence), run in a separate helper process with only the safe libraries: no files, no os, no io, no loading other code. Memory and run-time are capped.

## Build 303 (2026-12-19)
- Coding lessons now have a language button in the Code tab. Python joins JavaScript, with its own 40 challenges, its own results file and its own teacher prompts.
- Python programs run in a small Python interpreter built into the OS, inside a separate helper process with time and memory limits.
- Writing programs from a request (the Write box) still works with JavaScript only.

## Build 300 (2026-12-19)
- Coding lessons: new "Practise 1 hour" button. She keeps starting new runs by herself (including challenges she makes herself) until the hour is up or you press Stop; the Code tab shows the minutes left.
- The coding challenge list can now hold 300 challenges (was 60).

## Build 298 (2026-12-19)
- Coding lessons: when the teacher is too small to invent a challenge, Angel now makes one herself (numbers, words, loops, factorials...) with the answer worked out in her own code. The teacher only has to write the program, and it still has to pass checks (including a second program) before she keeps it.
- The Log tab says why a teacher idea was refused, what the teacher said, and when she made one herself.

## Build 295 (2026-12-19)
- Coding lessons: new-challenge ideas from the teacher are read more forgiving (Question:/Task:/Output: also accepted), and the Log tab now says why an idea was refused and shows what the teacher said.

## Build 294 (2026-12-19)
- Coding lessons: when the teacher invents new challenges, the finish line now says what happened (kept, thrown away, ideas I could not use), so "40 of 40" staying put is explained.

## Build 293 (2026-12-19)
- Halo Academy: the training-kit reminder (and the automatic kit) now waits for 100 new lessons instead of 30, so each PC training run teaches her a bigger batch.

## Build 292 (2026-12-19)
- Halo Academy Brain tab: with an external HDD and the brain stick both plugged in, Angel now tries every USB drive until she finds the brain file (drives labelled ANGEL, MOVING or OLD-ANGEL are skipped unless picked).
- New "Change" button in the Brain tab to pick which USB drive is the stick (automatic, then each drive in turn).
- Clearer messages when the file is not on any drive or a drive cannot be read.

## Build 290 (2026-12-19)
- Gabriel's progress is much clearer. One bar now covers both copying and checking, with the percent, speed, an estimate of the time left, and a running timer that counts up every second so you can tell slow from frozen. It shows which file it is on and whether it is copying, checking, or waiting for the drive to write out. If no data moves for 15 seconds it says the drive is slow or busy. Data is pushed to the drive as it goes, so the bar follows the real speed of the drive instead of stalling at the end of a big file.

## Build 288 (2026-12-19)
- Gabriel has an Erase drive button for a USB drive that has the wrong file system (a Windows drive, for example). It asks twice, then wipes the start and end of the drive so it is blank, and Move data can use it. It never works on the data disk, the boot stick, or the drive that just received a copy of your data.

## Build 286 (2026-12-19)
- Safer shutdown and restart. Disk jobs (defragmenting, scanning, copying) are told to stop first. The data disk is then unmounted, retrying for a few seconds if something is still finishing a write, and the drives Gabriel and the backup helper mounted are let go too.
- When the data disk is an external (USB) hard drive, Shut down now also tells it to write out its cache and spin down before the power goes. Flash drives are left alone.

## Build 285 (2026-12-19)
- Seraph's Scan disk now keeps a list of the unreadable blocks it finds. A new button, Avoid these blocks (press twice, after a backup), schedules marking them as bad at the next start, so the file system stops using them. Files that sat on those blocks are moved off first. Marking blocks does not bring back data that was already lost, and a drive with bad blocks is failing: replace it.
- Progress bars for the file system check: Seraph's Check files shows a bar and percent, and the check at startup shows a bar on the boot screen.

## Build 283 (2026-12-19)
- The data disk now gets a real file system check (the e2fsck program, carried inside the OS so updates bring it along). If the computer was not shut down cleanly, the disk is checked and safe problems are fixed automatically before it is used. If something needs a manual repair, the disk is opened read only so nothing gets worse.
- Seraph has two new buttons. Check files looks at the file system without changing anything. Repair (press twice, after a backup) schedules a full repair that runs at the next start, before anything else uses the disk, and saves a report.
- The Seraph window is wider to fit the new buttons.

## Build 280 (2026-12-19)
- Deleting a file in Files now asks "Delete NAME (size) for good?" so you see how big it is and that there is no trash bin. Seraph shows a tip to ask Angel to back up first.

## Build 279 (2026-12-19)
- New app Gabriel (System menu, above Seraph) that carries data between drives. Move data copies the whole data disk to a blank (or empty ANGEL) USB or SD drive, checks every file byte for byte, and only when you press Switch makes the new drive the data disk. The old drive is kept and renamed OLD-ANGEL, never erased. You can stop and carry on later. Import copies the files of a FAT32 or ext4 drive (or an old ANGEL disk) into /data/Imported/<name>; the other drive is only read, nothing is overwritten.
- Only USB and SD drives are ever offered. Never the boot stick, never an internal or Windows disk.

## Build 275 (2026-12-19)
- Seraph has two new buttons. Health reads the drive's own SMART report (reallocated, waiting and unfixable sectors, spin-up retries, cable errors, hours, temperature) and gives a plain verdict: Good, Watch it, Failing. Scan disk reads every block of the data disk once, with a progress bar, and counts blocks that cannot be read and slow spots. Both only read and never write.
- Fixed a crash: opening Seraph on real hardware could take down the desktop, because the disk lookup used a buffer that was too small for long system paths.

## Build 272 (2026-12-19)
- Seraph now reports the free space on the data disk: how many separate pieces it is in and how big the biggest piece is. After a defragment it shows the numbers from before next to the new ones, so you can see what the defrag changed.

## Build 270 (2026-12-19)
- New app **Seraph** (System menu), a disk defrag tool for Angel's data disk. Analyse shows how many big files are split into pieces, and on a spinning hard drive Defragment puts them back in one piece. Each file is copied whole, checked byte for byte, then swapped in with one rename, so the original is safe if you stop it or the power fails. It works only on the data disk (never the boot stick or an internal disk), refuses flash storage (SSD, USB stick, SD card), and skips files that changed a moment ago. Say "open Seraph" or "defrag my disk" to Angel.

## Build 268 (2026-12-19)
- Fixed "Coding lessons stopped: file too big". A teacher that streams a lot of data per word (a coding model, or a thinking model that writes out its thoughts) could overflow the 24 KB reply buffer. The limit is now 120 KB, and if a teacher still writes far too much, the message says so in plain words instead of "file too big".

## Build 267 (2026-12-19)
- Two more guards on coding lessons. A program that passes is run a second time and must print the same thing, and a program that is far too long (over 500 characters) or too slow (over 2 seconds) is not kept. This applies to the built-in and the teacher-invented challenges. The log now shows how long each program took.

## Build 265 (2026-12-19)
- Every app now has a small icon: in the Start menu (Apps, System and the other entries), on the taskbar buttons, and in each window's title bar.

## Build 263 (2026-12-19)
- Challenges the teacher invents now go through extra checks before Angel keeps them. The teacher must work out the answer a second time and agree with itself, a program that only prints the expected number is rejected, and a second program written without seeing the first must print the same answer. A challenge that fails any check is thrown away.

## Build 261 (2026-12-19)
- Once Angel has passed all the coding challenges, pressing "Start coding lessons" makes the teacher invent new ones (up to 5 per run, easy to hard, up to 100 in total). A new challenge is kept only if a program written by the teacher passes it in the sandbox; the ones no program can pass are thrown away. Kept challenges are saved and become lessons.

## Build 260 (2026-12-19)
- The Code tab in Halo Academy now has a live panel. While Angel does a coding lesson (or writes a program for you) it shows the question, the program the teacher wrote, what the sandbox printed next to what it should print, and the result (asking, running, passed, or asking for a fix).

## Build 259 (2026-12-19)
- Angel can now write programs for you: say "write a program that counts the vowels in a word" (or use the new "Ask her to write a program" box in the Code tab). The teacher writes a JavaScript function and three tests, the sandbox runs them, and a failure goes back to the teacher for a fix (up to 3 tries). The result says how it was checked, and a program that never passed is marked "NOT checked OK".

## Build 258 (2026-12-19)
- Halo Academy has a new **Code** tab. The teacher writes a small JavaScript program for each of 40 coding questions, Angel runs it in the safe sandbox (no files, no network, time and memory limits), and only programs that print the right answer become lessons in Computers. A wrong program gets one fix attempt.
- The Code tab also has a "Try some JavaScript" box that runs one line in the sandbox and shows what it printed.
- Lessons can now hold up to 100 per topic (was 60). Tested code lessons are not fact-checked against Wikipedia.
- The tab strip is a little narrower to fit eight tabs.

## Build 256 (2026-12-19)
- Fact-check: Stack Exchange question-and-answer sites are now the fifth place she asks, for how-to lessons. She picks the site from the words of the question (Cooking, Lifehacks, Home Improvement, Mechanics, Security, Stack Overflow, Super User) and reads the top accepted or well-voted answers.
- The result line counts them as "Q&A sites". If the site says the daily limit is reached she stops asking it for an hour and the log says the web asked her to slow down.

## Build 252 (2026-12-19)
- Fact-check: when a site answers "too many requests" or "busy" she waits a moment and asks once more, pauses briefly between questions, and tells you in the log how many times the web asked her to slow down (so "nothing found" is not mistaken for "no page").
- Wikidata: names of several capital words ("Mount Everest") are looked up as one name; the question's subject only has to be in the description (60%), and short words like "DNA" count.
- Wiktionary: reads the English entries first; a dictionary definition backs a lesson with a 40% word match (definitions are short).

## Build 250 (2026-12-18)
- Halo Academy fact-check now asks more than Wikipedia. When Wikipedia does not confirm a lesson it tries Simple English Wikipedia, then Wiktionary (for questions about a word or an idea about language), then Wikidata (short descriptions of the names in her answer, matched against the question). A lesson counts as backed up as soon as one of them confirms it.
- The result line says how many each place backed up. Lessons are marked unsure (?) only when pages were found and none of them backed the lesson up; a lesson nothing covers is counted under "Nothing found" and left alone.
- Wikidata alone never marks a lesson unsure: a short description that does not match is only "unclear".

## Build 247 (2026-12-18)
- Halo Academy Log tab: long lines now wrap onto the next row (indented) instead of being cut off at the window edge, and Older/Newer scroll by rows.
- The log keeps much more of each line: the teacher's answer, the second teacher, Angel's reply and the reworded question (up to about 200 to 250 characters instead of 70 to 90).

## Build 245 (2026-12-18)
- Empyrean: fixed lines drawn through the text on Wikipedia and other pages (the bottom border of a block was one row too low).
- Empyrean: the little [1] citation numbers, "[citation needed]" and the reference-list back arrows are hidden, and pronunciation guides are left out.
- Empyrean: big headings no longer get cut off when a page lays its title out in a narrow column ("Canberra" showed as "Canb").
- Empyrean: no stray space between a link and the comma or full stop after it.
- Accented letters (Kāshān, Ñandú, Łódź) now show as the plain letter instead of a wrong letter or a question mark; a whole run of letters from another script shows as one "?" instead of one per letter.
- Angel's Wikipedia answers: accents become plain letters, and bracket groups that only held a name in another script (for example "(Persian: ?)") are removed.

## Build 242 (2026-12-18)
- Halo Academy: every built-in topic now has 40 starter questions instead of 6 (320 in all), so she has far more to study before the teacher has to write new ones.
- Computers now includes coding questions (variables, loops, functions, git, Linux commands, debugging, JSON and more).
- Existing lessons are untouched; a topic she had finished simply carries on with the new questions.

## Build 241 (2026-12-18)
- Wikipedia checks (fact-check and the in-lesson check) now find pages for questions: when the whole question is not a page title she picks out its key words, searches Wikipedia for them, and reads the best page.
- The fact-check is gentler: only clear clashes get the ? mark; in-between lessons are counted as "Unclear" and left alone.

## Build 240 (2026-12-18)
- The Wikipedia fact-check now tells "could not reach the web" apart from "Wikipedia had no page for my questions". If the web is unreachable it stops after three tries instead of asking every lesson.

## Build 239 (2026-12-18)
- After each lesson run Angel counts the new lessons she is sure of since the last training kit. At 30 or more she tells you (Log and status line): "I have N new lessons since the last kit. Brain tab > Make training kit."
- New tick box on the Brain tab: **Write a new kit to the USB stick by herself after a lesson run**. Off by default. When on, she writes the kit (same files as Make training kit) as soon as she has 30 new lessons and a USB stick is plugged in.
- The Brain tab shows the running count of new lessons since the last kit.

## Build 238 (2026-12-18)
- Halo Academy **Fact-check lessons** (Options tab button, or say "fact check my lessons"): goes through every lesson she has learned and asks Wikipedia about it. Lessons Wikipedia does not back up are marked unsure (? in the Lessons tab); nothing is deleted and lessons you corrected yourself are never touched.
- **Small teachers** (about 1.5B or less, like qwen2.5-0.5b): the Wikipedia check turns on by itself during lessons, and the full fact-check runs when the lesson run ends.
- The Wikipedia match is now stricter: whole words, at least half of the lesson's key words ("butter" no longer matches "buttermilk").

## Build 234 (2026-12-18)
- Halo Academy: text no longer runs past the window edge onto the desktop. Every line is cut at the window edge, long status messages wrap onto two lines beside the Start/Stop button, and the "Test teacher" hint no longer collides with the Model list button.

## Build 232 (2026-12-18)
- Halo Academy **Model list** now has a **Download** button for each of the three Qwen2.5 models. Angel fetches the file from Hugging Face onto her data disk with a progress percentage and a Cancel button. Only those three fixed addresses are used, only /data is written, and the file must match its exact size and SHA-256 and be a runnable GGUF before it gets its real name; anything else is deleted.
- Not yet tried against the real Hugging Face site from the OS (only against a test server).

## Build 230 (2026-12-18)
- Halo Academy Teacher tab: new **Model list** button shows three Qwen2.5 GGUF models that run inside Angel (size, RAM needed, what each is good for) and marks the ones already on the data disk.
- **Find brains** now shows each model's size next to its name (Ollama models and .gguf files on the data disk), and clicking one says how much RAM it needs.
- Sizes now show in GB for big files.

## Build 228 (2026-12-18)
- Halo Academy warns when her own brain file (angel_model.gguf) is picked as the teacher: red line on the Teacher tab, a status message when you click it, and a note in the Log when lessons start.

## Build 227 (2026-12-18)
- Halo Academy has a new **Brain** tab: Make training kit writes her lessons plus a ready-to-run training program to a second USB stick; run it on a PC, plug the stick back in, press Load new brain. She tests the new brain against her old one and keeps it only if it is not worse. Roll back restores the old one.
- Angel understands: "make a training kit", "load my new brain", "roll back my brain".
- Note: the PC training script has not been run end to end yet.

## Build 226 (2026-12-18)
Halo Academy: nine more improvements.
- New tabs: Lessons (click a lesson to see it, who taught it, then Forget / Confirm / Unsure) and Fixes (failed drills, with Teach / Teach all / Clear).
- Progress tab: exam score charts (basic and hard) and the latest drill results.
- Failed drills now teach her a fix: safety and ask-back fixes at once, troubleshooting fixes written by the teacher.
- Teacher setup help: a Test teacher button (shows answer speed), model suggestions, and an estimate of how long a session will take.
- Scheduling: study at a set hour every day, stop a session after N minutes or N teacher questions, only study when plugged in. All settable in Options or by voice ("study every night at 3 am", "limit lessons to 20 minutes", "limit lessons to 50 questions").
- Automatic lesson backup to the USB stick after each session (when one is plugged in); importing a pack now also merges near-duplicate lessons.
- A second, harder 30-question exam alongside the basic one.
- Safety fix: "forget everything" (and similar requests like "erase all my notes and memories") now asks "Are you sure?" instead of wiping her memory at once.

## Build 222 (2026-12-17)
Halo Academy window now has four tabs: Teacher, Progress, Log and Options (learn-right-away, files, Wikipedia and idle-study switches, second teacher, weekly report, teacher report card). Start/Stop and the status line stay visible on every tab. The window is shorter (560 px) and the log is taller.

## Build 220 (2026-12-17)
Halo Academy trust and training upgrade. Angel can now:
- Undo the last lesson session ("undo your last lesson"): a copy of her lessons is kept before each run.
- Take a fixed 41-question exam before and after each lesson session, with score history ("take the exam", "exam score").
- Safety drills (risky requests must be refused or confirmed), troubleshooting scenarios, ask-back lessons and multi-step rehearsals, all graded; failures are logged. Practice runs are sandboxed and change nothing.
- Check maths and units with her own calculator instead of trusting the teacher; learn typo and speech-to-text wordings; memory drill; tidy near-duplicate and stale lessons.
- Teacher report card ("teacher report card") and weekly report ("what did you learn this week").
- Test fix: the window-list test now expects 22 windows.

## Build 217 (2026-12-17)
- Halo Academy can use a second teacher: where the two agree she trusts a lesson more, where they disagree she keeps it as unsure ("use <model> as second teacher").
- Optional Wikipedia check of the teacher's facts ("check facts on the web on").
- Practice chats: the teacher plays you in a short chat with follow-ups and grades her; nothing from the practice is kept and nothing is done.
- She studies the mistakes you correct, topics you ask for ("teach yourself about gardening"), and wording for every skill she has, not just a few commands.
- Export her lessons as training data ("export my lessons for training") to fine-tune a model on a PC.
- Save her lessons to a USB stick and load them on another computer ("save my lessons to the usb stick" / "load my lessons from the usb stick").
- Optional study while nobody is using the computer ("study while idle on"): at most one lesson every 6 hours, and she stops when you come back.
- Fixed: the USB backup could not read FAT32 sticks.

## Build 214 (2026-12-17)
- Halo Academy: when Angel can't answer a question, she asks her teacher right away (if one is set up); say "stop learning from my questions" to turn it off.
- The teacher now grades her answers, writes routines for her (checked against her real skills), gives a deeper answer to your own questions ("tell me more"), and checks her lessons for doubtful answers ("which lessons look wrong").
- It also studies how you talk ("what is my style"), suggests skills she is missing ("what should you learn"), and can learn from a short piece of your text files (off by default: "study my files").
- New Routines bar in Halo Academy.

## Build 212 (2026-12-17)
- Halo Academy tells the teacher on every question: answer briefly, and if unsure say so once and move on.
- Angel skips questions she already knows (a lesson she is sure of, or one you corrected, including its other wordings) instead of asking the teacher again; the log says how many were skipped.

## Build 211 (2026-12-17)
- New: ask Angel "how big is your brain" to see the model file size, about how many weights it has, and how many lessons, wordings and memory files she holds.
- Halo Academy shows the same "Her brain" readout at the bottom of its window.

## Build 210 (2026-12-17)
- Halo Academy now learns better: the teacher rates how sure it is (unsure answers are dropped or marked), writes other ways to ask each question, and can write new questions per topic.
- Weak topics and Angel's own unanswered questions come first; old lessons are reviewed again on a schedule.
- New "Command wording" lessons: the teacher writes other ways to say a command; the ones Angel misses are learned.
- You can say: "what did you learn", "forget the lesson about X", and "that's wrong, it is X" (your correction wins).
- Lesson search is no longer limited to the start of a file.

## Build 206 (2026-12-17)
- Model runner: Angelic OS can now run GGUF models (the format Ollama and Hugging Face use): Llama and Qwen types (Llama 2/3, TinyLlama, SmolLM, Qwen2/2.5) with F16, Q4_0, Q4_1, Q5_0, Q8_0, Q4_K, Q5_K and Q6_K weights. Copy a .gguf file to the data disk as angel_model.gguf (or angel_model.bin) and Angel uses it as her brain on Comfortable and Smart RAM.
- Halo Academy: a third teacher type, "This computer", uses a .gguf file on the data disk as the teacher, with no network needed.
- Output is folded to plain ASCII for the screen font.

## Build 204 (2026-12-16)
- New app: Halo Academy (Start > System). Angel is the student and a language model you choose is the teacher (Ollama, LM Studio or llama.cpp on another computer). Pick the address and the brain, tick GPU and/or CPU, press Start lessons. Angel asks questions, keeps the answers as her own knowledge, then tests herself with reworded questions. Bars show how sure she is per topic, and a log shows everything the teacher and Angel said.
- Angel: "start training", "stop training", "how is your training going". Questions she could not answer are kept so the teacher can be asked about them.
- Network: POST requests can now send JSON.

## Build 199 (2026-12-16)
- Angel: planning agent. "plan my day", "organize my week", "tidy up my computer", "get ready for my trip to X", or "make a plan: A, B". She shows the steps, you say yes, no or skip N, then she runs them and reports. Steps that delete or change things are refused.
- Angel: personal knowledge base. Save a page or a fact, ask "what do I know about X" and get the answer with its source, list and remove items.

## Build 195 (2026-12-16)
- Angel: meeting notes mode, reading list (save a page for later), offline password-strength and link-safety checks, trip planner, scale a recipe from the open page.
- Angel: search inside your files, back up to a second USB drive (asks first, never touches boot media), table commands in the note (total, average, sort, add column), countdown bars, shopping list from recipes, medication log, named timers, text cleanup, writing prompts.

## Build 192 (2026-12-16)
Driver repair no longer needs any driver files from the author. The signed list (drivers/catalog.bin) only names Ubuntu's own kernel-module packages; Angel streams the package from Ubuntu's servers, keeps only the modules whose SHA-256 matches the signed list, backs up the old file first, then installs. No kernel module or firmware is hosted in this repository.

## Build 191 (2026-12-16)
Angel gets more smart skills: feet-and-inches conversion, snooze for reminders (and she notices ones you snooze a lot), note commands (add a line, read it back, make a new note file), quick decisions (pick one, random number, draw a contact), typo-proof contact and list names, monthly budget goals with an 80% warning, a clash warning and durations when adding calendar events, page helpers for the browser (find a price, read in chunks), birthday card messages and next birthdays, a sleep and mood log (also in the weekly report), an offline facts pack (capitals, science, history), and a guided setup wizard (say: setup wizard).

## Build 183 (2026-12-16)
Angel gets 19 new skills: duplicate and old file finder (moves extra copies to the trash only after you say yes), bill splitting, days between dates, age, note word count, password/PIN maker (shown once, never stored), checklist templates, recipe scaling, cups-to-grams and substitutions, "what's on / am I free" for any day and moving calendar events, habit coaching, spending summary, "add that to my list/note", asking about your note, reminder follow-up question ("When?"), teach-by-example ("when I say X, do Y"), currency rates, download-link opening, scores search, package and flight tracking, record-and-replay routines, weekly report, and study mode with spaced-repetition flashcards from your note.

## Build 172 (2026-12-16)
- Angel summarizes web addresses: "summarize bbc.com/news" (needs a network cable).
- Angel tells the time in other cities, with summer time: "what time is it in Tokyo".
- Angel keeps a contacts book: "add contact Sam phone 555 0100 email sam@home.com birthday May 3", "what is Sam's number", "my contacts", "delete contact Sam". A birthday also goes into her birthday reminders.
- Angel makes repeating reminders: "remind me every Monday at 9 to take out the bins" (see them with "my schedule").
- Angel shows what uses your disk: "what's using my space".

## Build 170 (2026-12-16)
- Angel file helpers (data disk only): "make a folder called Photos", "rename recipe.txt to pancakes.txt", "copy notes.txt to Photos", "move it to Photos", "delete notes.txt" (asks yes/no, goes to the trash and can be restored), "what files do I have", "what is notes.txt". Her own files and system folders are protected.
- Angel and Raziel: "is notes.txt safe" checks one file, "scan my files" opens Raziel.
- Angel changes the time zone and summer time: "set my time zone to Chicago", "turn summer time off", "what is my time zone".

## Build 167 (2026-12-16)
- Angel follow-ups: "tell me more" goes on with a Wikipedia summary or the next web result, "do that again" repeats the last request, "and in German?", "what about Rome?" change the last translation, weather or look-up, and "open it" opens a web result in Empyrean.
- Angel web answers: "web search pancakes" (also "research ...", "find out about ...") reads the top results with their web sites and a short preview. Needs a network cable.
- Angel "what am I looking at?" describes each open window (the page in Empyrean, the file in Notepad, the last Terminal command, the Files folder, Raziel's last scan) with a suggestion.
- Angel skills by topic: "skills by topic", "help with web", "what haven't I tried" suggests something new.
- Angel "Did you mean ...? Say yes" when a request is close to something she can do.

## Build 160 (2026-12-15)
- Browser: Brotli pages, more CSS (block backgrounds, font sizes, underline/strike, right-align, attribute and first/nth-child selectors), flexbox and grid shown side by side, animated GIFs, history page (about:history), private browsing, Ctrl+S saves the page text, certificate warning page with a per-site "Continue anyway".

## Build 156 (2026-12-15)
- Browser: find in page (Ctrl+F) with highlighted matches, "2 of 12" count, Enter for next, and a find bar with buttons.
- Browser: select text by dragging across words, Ctrl+A selects the page, Ctrl+C copies.
- Browser: table cells sit side by side in columns (rows line up); tables inside other tables work.
- Browser: CSS borders and table border="1" are drawn as boxes.
- Browser: cookies are saved to the data disk and survive a restart.
- Browser: page, script, item and picture limits now grow with the RAM tier (page up to 2.5 MB Tiny, 4 MB Standard, 8 MB Comfortable, 16 MB Smart).
- Browser: YouTube search pages are shown as a plain list (title, channel, length, views, age); the YouTube home page becomes a search box.

## Build 148 (2026-12-15)
- Browser: pages sent compressed (gzip) now load.
- Browser: pages that redirect themselves (meta refresh) are followed.
- Browser: lazy-loaded pictures (data-src, srcset) load.
- Browser: drop-down menus work (click to step through the choices).
- Browser: centred text (the centre tag and CSS text-align) is drawn in the middle.
- Browser: a video link served as a generic file (.mp4 or .webm) opens in the video player.

## Build 147 (2026-12-15)
- Browser: working forms. Click a text box and type, press Enter or click a button to send the form (GET and POST); tick boxes and radio buttons work.
- Browser: cookies are kept in memory and sent back to the site (including after redirects).
- Browser: scripts get a few more browser pieces (Image, performance, Event, observers) so fewer pages stop on an error.
- Browser: the log now says why a picture failed to load.

## Build 145 (2026-12-15)
- Browser: pages now show their text colours, background colours (including a dark page background), and spacing from margins and padding (gaps above and below blocks, indented blocks). Centred text and boxes with borders are not drawn yet.

## Build 144 (2026-12-15)
- Browser: the secure handshake now offers ciphers, curves and settings in the same order as a mainstream browser. NPR (text.npr.org) now opens instead of being refused with 403. BBC still refuses us.

## Build 143 (2026-12-15)
- Browser: real CSS. The browser now reads a page's style sheets (linked and inline, with @media for screen width) and uses them to hide hidden parts (display:none), keep blocks and inline parts as the page says, and show bold and italic. Wikipedia articles now look like articles.

## Build 141 (2026-12-15)
- Browser: long pages (like Wikipedia articles) now open instead of failing with 'stopped'; pages that mark their content with <main> show just that content; hidden elements and Wikipedia's language list, menus and tool panels are left out; a browser-style User-Agent is sent.

## Build 137 (2026-12-15)
- Angel: weather and news headlines (needs a network cable), email drafts in Notepad (no Mail app yet), an offline phrase book (Spanish, French, German), and 'this is Sam speaking' name profiles (voices are not recognised yet).

## Build 136 (2026-12-15)
- Angel: scheduled routines (every weekday at 8...), learns what you ask often, nickname and sign-off phrase, explains common errors and open windows, disk cleanup with a trash folder, backups and restore.
- Angel: daily quote/fact/word, journal with mood summary, read-aloud, setup tour, language flashcards, hangman, number guessing, twenty questions, word association and a maths tutor.
- Help now has two pages (say: help more).

## Build 131 (2026-12-14)
- Angel can keep named lists (shopping, packing), track habits with streaks, note spending, count down to dates, learn your own currency rates and run a focus timer.

## Build 130 (2026-12-14)
- Angel learns 11 new things: maths and unit conversions ("15% of 240", "70 F to C", "days until Christmas"); jokes, riddles, trivia, short stories, coin and dice; a daily briefing ("good morning"); routines you teach her ("create a routine called work mode: open music, set volume to 30") and "do X then Y" chains; a calendar with a 10-minute warning; chat history that survives restarts ("what did I ask last time"); one-time heads-ups about low battery, a nearly full disk, low memory and ready updates (switch off with "turn suggestions off"); note tools in Notepad (tidy, fix spelling, to-do list, sort, remove duplicates, with "undo that"); "quiz me on my notes"; and step-by-step tours ("give me a tour", "show me how to update").
- Her search no longer reads her own angel_*.txt files.

## Build 119 (2026-12-14)
- Angel's driver doctor. "check my drivers" tests every driver file against this build's list. "look up my drivers online" compares them with a signed driver list (same author key as updates). "fix my drivers" shows what is wrong, asks yes/no, backs up the old files first, downloads the right ones, checks each against the signed hash, and installs them on the data disk only; they are used after a restart, and skipped automatically if a start fails with them. "restore my drivers" undoes it. Forged lists, wrong kernel and tampered downloads are refused.

## Build 118 (2026-12-14)
- Troubleshooting helper: ask "why is there no sound", "my microphone isn't working", "why can't I connect to wifi", "everything is slow", "my notes aren't saving", "the battery isn't charging", "why is the clock wrong", "my keyboard isn't working" or "the screen is dark". She checks the real state (sound card, mute and volume, network adapter, memory, data disk, battery, input devices) and says what is wrong and what to try. "Run a health check" checks everything and lists only the problems.

## Build 116 (2026-12-14)
- Moods: "be calm", "be cheerful", "be brief" (or "I like short answers"). Her greetings, thanks and replies change, her halo colour changes, brief mode cuts long answers to one sentence, and the mood is remembered after a restart.
- Smarter memory: she connects what you tell her. Say "my sister is Anna" and "Anna's birthday is June 3", then ask "when is my sister's birthday?". Newer facts replace older ones. She says what she doesn't know about someone, and asks you to tell her.
- Dates: "what's coming up" lists birthdays and anniversaries in the next 60 days, and she gives a heads-up at start (and once a day) about any in the next 3 days.

## Build 113 (2026-12-14)
- Angel summarizes and reads aloud: "summarize this page", "summarize my note", "summarize story.txt", "read this page", "read my note", then "keep reading" for the next piece. Summaries pick the key sentences (no AI model needed). Reading speaks even when Voice is Off in Settings, because you asked her to; "stop reading" stops it.
- Fixed: when Angel (or anything) opened Empyrean with an address before it was ever shown, it jumped back to its home page.
- Three new voice phrases: "read this page", "summarize this", "keep reading".

## Build 111 (2026-12-14)
- Hands-free voice: in Settings, click Microphone until it says Hands-free. Say "angel", she answers "Yes?", then say a phrase ("what time is it", "set a timer for one minute", "volume up"...). She keeps listening for follow-ups for about 9 seconds, then goes back to waiting for the wake word. She never listens while she is speaking or thinking. Setting it back to Off stops it at once.
- 13 new phrases she can recognise by voice (angel, volume up/down, mute, unmute, open music, open the browser, lock the screen, battery, two timers, my reminders, cancel my reminders). Spoken numbers like "one minute" now work for timers typed too.

## Build 108 (2026-12-14)
- Angel can look things up online: "look up pancakes" fetches a short summary from Wikipedia (needs a network cable; she says so when offline). She only goes online when you ask.

## Build 106 (2026-12-14)
- Angel sets reminders, timers and alarms: "remind me in 10 minutes to stretch", "set a timer for 5 minutes", "set an alarm for 7:30 am". When one goes off her window comes to the front and she says it. "My reminders" lists them, "cancel my reminders" clears them. They are kept on the data disk, so they survive a restart.

## Build 103 (2026-12-14)
- Angel can now do things, not just talk: open more apps (music, browser, monitor, devices, volume...), open a website or search ("go to example.com", "search for pancakes"), change the volume ("volume up", "set volume to 40", "mute"), find your files ("find recipe"), tell battery / free memory / uptime, and lock the screen.
- Shut down, restart and sleep: she asks "yes or no?" first, and does nothing unless you say yes.

## Build 102 (2026-12-14)
- Angel searches her own knowledge: about 45 built-in how-to facts about the OS, her memories, your Notepad notes and the text/markdown files on the data disk (and in Downloads). With no AI model she answers from the best match and says where it came from ("From your notes: ..."); with a model the best facts are put into its prompt. Typos and plurals are tolerated; chatter that only shares stray words does not trigger it. "Tell me about raziel" now gets an answer instead of an "open about" hint.

## Build 99 (2026-12-14)
- Angel's AI model: loads its file from the drive in one steady 1 MB-at-a-time sweep and shows "Loading her model: N%" with a progress bar. Before using a model she checks it fits in the free RAM; if not, the status says "too big for free RAM" and she answers without it.
- Downloads: files are written as NAME.part, pushed to the drive every 2 MB, and only get their real name when complete (the folder is synced too). A cancelled or cut-off download leaves no half file behind. Unfinished downloads are hidden from the Downloads list.

## Build 98 (2026-12-13)
- Browser JavaScript: mouse on canvas. Pressing, dragging, releasing and clicking on a script-drawn canvas reach the page (mousedown, mousemove, mouseup, click with positions), and pages that watch the pointer get hover moves too. Drawing programs and click-to-play games can now react. Right/middle buttons, scroll wheel and touch are not sent yet.

## Build 97 (2026-12-13)
- Browser JavaScript: canvas drawing. Pages can paint on a <canvas> with scripts: filled and outlined rectangles, lines, paths, circles and arcs, colours (hex, rgb, hsl, names), transparency, move/scale/rotate, text (simple built-in font), copying one canvas onto another, and animation with requestAnimationFrame. Not yet: mouse input on the canvas, gradients (first colour is used), clipping, image files drawn onto the canvas.

## Build 96 (2026-12-13)
- Browser JavaScript: fetch() and XMLHttpRequest work for GET requests (text, JSON, status codes, failures). Page scripts can load data after the page is shown and redraw. Other request types (POST) report a network error for now.

## Build 94 (2026-12-13)
- Browser JavaScript: clicks, keys and timers now reach the page's scripts. Things with onclick or click listeners can be clicked, arrow/letter keys go to pages that listen for them, and timers (setInterval/setTimeout) keep running while the page is shown. The page is redrawn when scripts change it. Scripts that hang are cut off without freezing the desktop.

## Build 93 (2026-12-13)
- Empyrean browser: JavaScript step 2: EXTERNAL SCRIPT FILES. Pages that load their code with <script src=...> now get those files fetched (up to 12, 600 KB each, relative and // addresses understood) and run in order in the same sandbox, so libraries and app scripts share their functions and variables. A file that cannot be fetched is skipped; a broken one does not stop the others.

## Build 92 (2026-12-13)
- Empyrean browser: JAVASCRIPT, step 1. A page's own <script> blocks now run in a sandbox (the QuickJS engine, in a separate helper process with a 3 second limit, a memory limit, no files and no network) before the page is shown.
- A small page API works: document.write, getElementById/querySelector(All), innerHTML, textContent, attributes, style, classList, createElement/appendChild, document.title, location, console.log, setTimeout/setInterval, DOMContentLoaded/load/onload, promises and modern JavaScript.
- Not yet: external script files (src=), clicks and typing reaching scripts, fetch/XMLHttpRequest, canvas. Pages that need those will still look plain.
- Switch JavaScript on or off from the browser home page (saved on the data disk).
- New open-source part: QuickJS (MIT licence).

## Build 91 (2026-12-13)
- Browser video extras: a VOLUME slider (small bar after the Snd button; click to set), a FULLSCREEN button ([] at the right end of the controls) that fills the page area with the picture, and keys in fullscreen: Space pause, Left/Right jump 10 s, Up/Down volume, M mute, F or Esc leave.
- Volume stays set for the next video; sound follows the slider (squared so it feels even).

## Build 89 (2026-12-13)
- Empyrean browser: WebP pictures (still ones, lossy and lossless, with see-through parts) and SVG drawings now show. Both are decoded in the sandboxed picture helper, so a damaged file can only fail, never crash the desktop. Tiny SVG icons are drawn twice as big; wide pictures are shrunk to fit.
- New open-source parts: libwebp (BSD) and nanosvg (zlib licence).

## Build 88 (2026-12-13)
- Empyrean browser: better DOWNLOADS. The status bar shows the file name, percent and size while it downloads, and a blue progress line runs under the buttons.
- A file with a name that already exists is saved as name-1, name-2... instead of overwriting.
- New Downloads page (about:downloads, linked from the home page and from every download message): lists saved files with sizes and a delete link.

## Build 86 (2026-12-13)
- Empyrean browser: TABS. New buttons in the bar: [+] new tab, [*] bookmark or un-bookmark this page, [B] the bookmark list (each entry has a remove link). With two or more tabs a tab strip appears; click a tab to switch, its x to close (up to 6 tabs).
- Bookmarks are saved on the data disk (/data/browser_bookmarks); without a data disk they last until shutdown.
- The address bar moved right to make room for the new buttons.

## Build 85 (2026-12-13)
- Browser videos now have SOUND. The audio track (AAC, Vorbis, Opus, MP3) is decoded next to the picture and played through the sound card, kept in step with the picture; pausing or jumping silences it at once.
- New Snd/Off button between the play button and the seek bar to mute the video. Angel's voice and the music player still get the card first.

## Build 84 (2026-12-13)
- **Five more games** on a second page of the Games menu (Tab or the Page button; press 1-5 on that page): **Solitaire** (Klondike: click a card then where it goes, click the stock to deal, click a top card twice to send it to its foundation), **Sudoku** (every puzzle has exactly one solution; click a square and type 1-9, or use the number buttons), **Space Invaders** (Left/Right, Space to fire, waves get faster), **Lights Out** and the **Sliding Puzzle** (click a tile or use the arrow keys). Fewest-moves bests and wins are saved on the data disk. That makes 13 games.

## Build 82 (2026-12-13)
- **Four more games** in the Games window (now eight; press 1-8): **Breakout** (Left/Right keys or click to move the paddle, Space or click to launch, 3 lives, levels get faster), **Pong** (you against the computer, first to 7, Up/Down or W/S), **Memory** (find the 8 pairs in as few moves as you can) and **Connect Four** (click a column or press 1-7 against a computer player that blocks and sets traps). Best scores and wins are saved on the data disk.

## Build 81 (2026-12-13)
- **Games.** A new Games window (Start > Apps > Games) with four built-in games that run right in the OS, no web needed: **Snake**, **Minesweeper**, **Tetris** and **2048**. Pick one by clicking or pressing 1-4; Esc goes back to the menu, N starts over, P pauses. Arrow keys (or WASD) play; Tetris uses Up to turn and Space to drop; Minesweeper opens squares with a click and places flags with the Flag button or the F key. Best scores are kept on the data disk.

## Build 78 (2026-12-13)
- **Videos in the Empyrean browser.** Pages with a video (MP4 or WebM: H.264, VP8, VP9) now show a video box. Click it to play or pause; a bar under it shows how much is played (blue) and how much is downloaded (green) and you can click the bar to jump. A link straight to a .mp4 or .webm file opens in a little player page. No sound yet.
- **Video buffer slider** in the browser's status bar (shown on pages with a video), like the picture one: [-] bar [+] sets how much memory the downloaded video may use (8 to 128 MB, remembered). If a video is bigger than the buffer it stops downloading, says "Video buffer full: press + below for more", and fetches the rest when you press +.
- Videos are decoded by a separate helper process at low priority, so a broken file cannot take the desktop down. The update file grows to about 9 MB (FFmpeg decoders, LGPL).

## Build 73 (2026-12-13)
- **Uriel window text fixed:** the "Takes minutes..." line was wider than the window and spilled onto the desktop, and long drive names or messages could do the same. Lines are now shortened to fit and spaced a little wider.

## Build 72 (2026-12-13)
- **Delete a whole folder at once.** In the Files window, Delete on a folder that has things in it now asks "Delete folder X and EVERYTHING in it? Press Delete again (Esc cancels)" and then removes the folder and all its contents in the background (Esc stops it). Terminal: `rm -r FOLDER` (check progress with `zipstatus`); plain `rm` still refuses a full folder. It only works inside your data disk, never follows links, and never touches anything outside the folder.

## Build 69 (2026-12-13)
- **Zip and unzip.** Make standard .zip files (they open on Windows, macOS and Linux) and unpack them. In the Files window the fourth button is now **Zip** (or **Unzip** when a .zip is selected, **Cancel** while it works; key F8): it packs the selected file or folder into a new .zip next to it, or unpacks a .zip into a new folder named after it. Terminal: `zip OUT.zip FILE_OR_FOLDER...`, `unzip FILE.zip [FOLDER]`, `zipstatus`. Big jobs run in the background with progress.
- Unpacking is careful: it never writes outside its new folder, never overwrites anything, checks every file's checksum, refuses password-protected zips and zip bombs, skips links, and gives files no run permission. Already-compressed files (pictures, music, zips) are stored as they are.
- The Files window's Refresh button is gone (F5 still works, and the list refreshes by itself).

## Build 67 (2026-12-13)
- **Video login screen.** The login screen now plays the angel animation (a 6-second loop, 12 frames a second) on the left, with the title and the password box on the right. It only runs while the login screen is up (also when you lock the desktop) and stops when you log in. Costs about 1.6 MB for the video built into the OS.

## Build 66 (2026-12-13)
- **Uriel can use only the good part of a fake drive.** After a FAKE CAPACITY verdict where the start of the drive passed every check, a button offers to format just that good part (with a safety margin) as your data disk. Terminal: `uriel usegood erase`.
- Formatting such a drive again later keeps its smaller size and never writes to the fake part.

## Build 65 (2026-12-13)
- Uriel: the real-size estimate for fake drives is now right when the extra data bounces around (the real 965 MB stick reported "about 1 MB" instead of about 503 MB). The damage start point is used when nearly everything after it is wrong.
- Uriel: overall progress no longer goes past 100%, and the counters fit in the window.

## Build 64 (2026-12-13)
- **Uriel, a disk checker (Start > System > Uriel, or Terminal `uriel`).** Tests a USB stick or SD card byte by byte: every 4 KB block gets its own pattern, is read back and compared, then the same with every bit inverted, then read once more. It catches fake capacity (and works out the real size), unreadable or bad blocks, stuck bits and bits that flip between reads, and gives a verdict: GENUINE, FAKE CAPACITY or FAILING. It shows progress, speed and time left, and can be cancelled.
- It only ever lists USB sticks and SD cards (never the boot disc or an internal disk), asks before erasing, and leaves a genuine drive blank so the New drive window offers it as a data disk.
- The Terminal command `uriel /dev/sdX erase` runs a test; `uriel` shows the drives and progress.

## Build 58 (2026-12-13)
- The "New drive" window now says what is on the drive before asking to erase it: empty, a Linux disk with files, a Windows (NTFS) disk, a FAT drive, or other data.

## Build 57 (2026-12-13)
- **Safety fix:** the data disk is now only ever a blank drive or a drive we formatted ourselves (label ANGEL). Before, any disk with a Linux file system could be picked up and written to, which damaged one on the old PC. Other people's disks are ignored and never touched.
- The kernel's own messages no longer print over the desktop (only emergencies do).
- The data disk is mounted so that it goes read-only if it reports errors.

## Build 56 (2026-12-13)
- **Picture buffer:** the browser's status bar has a gauge `[-] [bar] [+]` showing how much memory decoded pictures use and the limit. `-` and `+` change the limit (4, 8, 16, 32 or 64 MB, never more than a quarter of the RAM) and it is remembered on the data disk. The bar turns amber, then red when nearly full. Pictures that do not fit say "picture buffer full: press +", and raising the limit fetches just those. Tested in the emulator (limit 4 MB: 4 of 8 pictures load, raising it loads the rest).

## Build 55 (2026-12-12)
- **Pictures in the browser (Empyrean):** JPEG, PNG, GIF (first frame) and BMP pictures now show on web pages. They load one after another after the page appears, wide ones are shrunk to fit, linked pictures are still clickable, and a picture that fails (or is WebP/SVG, not supported yet) shows its description text. Pictures are decoded by a separate helper process, so a damaged or malicious picture cannot crash the desktop. Skipped on the smallest memory tier. Tested in the emulator with a local web server (good, shrunk, junk and missing pictures) and with host tests of the decoder.
- **Browser and desktop lag fixed:** every change used to repaint all open windows (and re-lay-out the whole web page, even for the clock tick). Now only the window that changed is repainted when it is already on top, and scroll-bar drags are applied at most every 25 ms. This is what made the CPU jump to 45% with the browser open.
- All web requests now go one at a time (the page, its pictures and the updater share the TLS settings).
- Credits: picture decoding uses stb_image (public domain / MIT) by Sean Barrett.

## Build 53 (2026-12-12)
- **Tidier Start menu:** the long list is now five rows: **Apps** (Empyrean, Files, Notepad, Calculator, Paint, Music, Terminal, Angel), **System** (Settings, Devices, Monitor, Raziel, Tasks, Volume, About), Lock, Sleep and Shut down. Apps and System open a list beside the menu. Apps hidden by a low memory tier still disappear from the lists, and a folder with nothing left disappears.
- Updated about 50 test scripts to the new menu positions and ran the desktop, apps and Angel test groups: all passed.

## Build 52 (2026-12-12)
- **Fan wording:** a fan that only has on and off (common on old PCs, shown as "lvl 1/1") now reads "ON" or "off" in the System Monitor and "on (on/off only)" in the Terminal. Fans with several levels still show "level N of M", and fans that report speed show RPM.

## Build 51 (2026-12-12)
- **Lighter on old CPUs:** dragging or resizing a window now applies mouse movement at most every 25 ms (using the newest position) instead of repainting the whole screen for every tiny movement. If one repaint takes more than 12 ms (a slow computer), the window is dragged as an outline over a saved picture of the screen and repainted once when you let go. Fast computers keep the live drag. Tested, including a forced-outline test.

## Build 49 (2026-12-12)
- **System Monitor** (Start menu, top; Terminal `monitor`): bars for CPU load, RAM and data-disk use, plus every temperature and fan speed the machine reports (hwmon sensors, ACPI thermal zones, ACPI fan level). Sensor drivers for Intel, AMD, Dell and HP were added. Machines that report no temperatures or fan speed say so instead of showing nothing. Updates every 1.5 s only while the window is open. Tested with fake sensor data (unit test) and in the emulator; real readings depend on the laptop.

## Build 46 (2026-12-12)
- **Screen sleep now really blacks out the screen.** On the real laptops the screen never switched off (the graphics driver ignores the blank request and there is no backlight control), so Sleep only looked like a quick lock. The OS now paints the whole screen black itself and draws nothing until it is woken. Test checks the screen is black while asleep.

## Build 45 (2026-12-12)
- **Screen sleep woke instantly on a real laptop** (the click that started it counted as a wake-up). It now ignores input for 2.5 seconds, then wakes on a key or button press, a good amount of mouse movement, or the lid opening. What woke it is written to `/data/sleep.log` when a data disk is present.

## Build 43 (2026-12-12)
- **Sleep, third try:** real suspend (deep and light) woke both test machines with a dark screen. Start > Sleep and Terminal `sleep` now do a **screen sleep**: the desktop locks, the screen and backlight switch off, and the first key press, mouse movement or lid opening wakes it. The machine keeps running, so it always wakes. Real suspend is still available as `sleep deep` (experimental). Tested in the emulator.

## Build 41 (2026-12-12, ISO only)
- **Old network cards:** the ISO now carries drivers for about 25 older Ethernet chips (Realtek 8139, Intel e100, VIA Rhine, SiS, nForce, Broadcom, Atheros, 3Com, AMD PCnet, Marvell and more). Confirmed on an old eMachine booted from a CD-R: it connects to the internet. Idle memory is about 5 MB higher (111 MB).

## Build 37 (2026-12-12)
- **Sleep wake-up fix:** on the real laptop the machine suspended but the screen stayed black after waking. After waking, the OS now switches the display and backlight back on (several ways, retried a few times) and redraws the screen. It also writes `/data/sleep.log` (when a data disk is present) so a failed wake can be diagnosed. Not yet confirmed on the real laptop.

## Build 36 (2026-12-12)
- **Sleep mode:** Start menu "Sleep" (top of the menu), lid close, and the keyboard sleep key lock the desktop, save to disk and suspend the machine. Waking shows the login screen and redraws the whole screen. Tested in the emulator (real suspend and wake).
- **SD card slot support:** the laptop's built-in card reader (Realtek RTS5227) and SD card drivers are now loaded (shipped inside the update), and a card in the slot gets the same "New drive" offer as a USB drive. An SD card with an update file can be used for updates. Tested with an emulated card reader; not yet tried on the real laptop.

## Overnight test run (2026-12-12, no new build needed)
Full suite (all 36 original steps) plus every test added since build 21, on the build 34 code.
- **Result:** everything passed except two out-of-date tests. No bug in the OS was found, so **build 34 is still the newest build**.
- **Test fixes (not OS changes):**
  - The Tasks test counted windows; it expected 16 and now there are 18 (Device Manager, New drive, Raziel were added). Updated.
  - The browser unit test did not link after downloads started being scanned by Raziel. Added stand-ins for the two Raziel functions.
- **Extra checks:** the Raziel scanner (including clicks and drawing) and the Device Manager scroll-drag code were also run under AddressSanitizer and UndefinedBehaviorSanitizer with files that cross a block edge and tiny or odd-sized windows. No memory or undefined-behaviour errors.
- **Not covered by any test (QEMU cannot do these):** touchpad tap-to-click, keyboard lights, the real Realtek Ethernet fix, the card reader, battery readings, real HTTPS from inside the OS to GitHub.

## Build 34: Ethernet fix
- **Fixed:** the wired Realtek Ethernet chip (10ec:8136) was not found ("no network adapter found"). The kernel log showed the Ethernet driver (r8169) failing with error -49 because its PHY driver (`realtek`) was loaded after it. The PHY driver now loads first, and after all network drivers are loaded the OS asks the kernel to retry every network card that has no driver.

## Build 33: keyboard and pointer
- **Fixed:** extra mouse arrows left on screen while dragging a scroll bar (the window was redrawn while the pointer was drawn, so a copy of the arrow stayed behind). Paint had the same bug.
- **Added:** number pad. Digits and `. + - * /` type while Num Lock is on; with Num Lock off the pad moves like arrows, Home, End, Page Up/Down, Insert, Delete. Keypad Enter works.
- **Fixed:** Caps Lock and Num Lock lights now follow the keys (the OS reads keys raw, so it has to set the lights itself).

## Build 32: update progress
- **Added:** a box with the current step and a progress bar while an update installs from a stick, over the wallpaper. (The screen is set up first, because the update runs before the desktop is drawn.)

## Build 31 and 29-30 (internal builds)
- Test and tooling builds; no user-visible changes beyond the above.

## Build 28
- **Fixed:** the "New drive" popup could be lost if a drive was noticed while the login screen was showing. It now waits for the desktop.

## Build 27
- **Added:** `dmesg [word]` in the Terminal: shows the kernel log (network and driver lines by default). This is how the Ethernet problem was found.
- **Fixed:** the "Drivers: N loaded, M failed" line counted 0 after an update restart (the drivers had loaded before the restart). Already-loaded drivers now count as loaded, and a missing driver list is reported.

## Build 26: Raziel antivirus
- **Added:** Raziel, a basic antivirus (Start menu, top item; Terminal `raziel`). Scans the data disk for the EICAR test file, destructive and hidden scripts, programs disguised as documents, USB autorun files; notes Windows programs. Can quarantine or delete. Browser downloads are checked automatically.

## Build 25: drives
- **Added:** "New drive" window. When no data disk is attached and a USB drive is plugged in, it offers to format it and use it as the data disk (erases only that drive; never the boot stick or an internal disk). A drive that already is an Angelic data disk is used as it is.

## Build 24
- **Added:** draggable scroll bars in the Device Manager and the Empyrean browser.
- **Added:** tap to click on touchpads (a quick one-finger tap).
- **Added:** `net` in the Terminal ends with the driver count and the names of any drivers that failed to load.
- **Fixed:** the network test expected an old "https needs ..." message (stale since TLS was added).

## Builds 22-23
- **Added:** Device Manager (Start > Devices): processor, memory, PCI, USB, disks, network, sound, input, display and power; drivers missing are flagged.
- **Added:** updates can carry kernel modules and firmware (extras), so new drivers do not need a new ISO and a reflash.
- **Fixed:** touchpad jumping to the screen centre after lifting a finger; windows disappearing and flicker in Paint on real hardware (the screen is now double buffered).
- **Added:** auto-updater and Network window; default update address is this repository's `updates/` folder.
- **Added:** Empyrean web browser (simple pages, history, downloads).
