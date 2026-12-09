# Aether External Mentoring Meeting

Date: 2026-12-03

Location: Teams

Attending:
  - corentin.bergaentzle@epitech.eu
  - nathan.callegari@epitech.eu
  - matteo.milin@epitech.eu
  - thomas.richalet@epitech.eu
  - axel.battigelli@epitech.eu
  - jean-philippe.roze@epitech.eu

## Work presentation
Corentin:
  - AET-66: Play a video (basically done with MPV, including SD)
  - AET-76: Play common videos formats (common formats work; niche formats still need a check, and a fix when they do not play)
  - AET-72: Seek in a video (works from a test page: step through the timeline, add or remove 10 seconds)
  - AET-71: See playback progress in a video (the on-video slider is not part of this work)
  - AET-69: Adjust volume's video (done)
  - AET-60: OpenGL render optimization (started looking at the rendering path, and at how to benchmark)
  - Vulkan as an alternative to OpenGL was dropped. It would mean building MPV compatibility from scratch, close to another project on its own.
Nathan:
  - AET-74: Change playback speed of a video (done, from the video controls)
  - The video can be resized so frames display at the right size.
  - A bug that blocked replaying a video after it finished is fixed (it came from Servo).
  - Tests were added on the features already done, and the delay from week 2 is caught up.
Mattéo:
  - AET-34: List of bookmarks (functional, pull request in review)
  - AET-113: Bookmarks page (functional: bar under the address bar, page to list, search, and organize, folders and reorder)
  - AET-114: Bookmarks (finished)
  - AET-21: Display a pdf document (next task, display only; PDF.js or a Rust library, not a reader from scratch)
Axel:
  - AET-43: Filtering network with ablock (finished, in-house Rust implementation)
  - AET-44: Configure adblock lists (in progress this week: a repository combines the lists into two files the engine reads)
  - AET-117: Open Link in New Tab, AET-118: Open Link in New Window, AET-120: Copy Link, AET-121: Open Image in New Tab, AET-122: Copy Image Link (extra menu and right-click entries)
  - AET-19: History page (done; Mattéo had already done the feature work, the CSS refactor landed afterwards)
Thomas:
  - AET-40: Dev tools console in read mode (not updated)
  - AET-41: Dev tools network (not updated)
  - AET-42: Dev tools inspector (not updated)
  - AET-45: Dev tools storage (not updated)
  - AET-103: Dev tools performance (later)
  - The dev tools were split into separate modules, with bugs and missing behaviour fixed along the way. Docking is on the right instead of the bottom since September... Resize and CSS were reworked (but always not require in these tasks) so a window that is too small or too large does not break the layout. A few security issues that had been left in were cleaned up. None of that is tracked on the tasks above.

## Remark
  - Blocker: the Microsoft, GitHub, and Ubuntu outage. A large amount of time was lost on it, and it is outside the product itself.
    - The Microsoft outage is why the deliverables were rewritten in Markdown. Word files on OneDrive had no usable copy when Microsoft was down. Markdown is in the repo, so everyone keeps a local copy, and it matches the open source approach.
    - CI: some merges were marked as passed because a job that does not run counts as valid. After the Servo merges on top, almost every test was failing. The way out was to go back, check block by block, and fix the divergence. Doing it as one conflict was not workable. It took about a week.
  - People were sick during the sprint. Progress still landed on most of what was planned.

## Objectives
Technology Monitoring & Hard Problem:
  - The watch itself is unchanged: the same sites are still followed.
  - Vulkan versus OpenGL was checked after a note about Minecraft using OpenGL instead of Vulkan to speed up video rendering. It does not carry over. Vulkan is not workable here. The write-up still has to be added. It was looked at the day before the meeting.
  - The ad blocker choice is written up: a custom module rather than consuming block lists as raw text. Raw lists are heavy, full of comments, and numerous. The custom format is there for control and speed, and can drop some list features while staying effective. A later step is to move from raw text to a hash list.
  - CVE tracking no longer waits on Servo to ship a fix. cargo-deny still blocks a merge while a dependency is unsafe on main. Dependabot already reports security and quality warnings and opens a pull request to fix them. Those pull requests do not close on their own yet. This is written up at the end of the note, under Security Tracking and action, in the project book.
Architecture & Reliability:
  - The architecture document itself barely moved. The schema in the book is still being improved.
  - We note that Chromium and Firefox do not publish an architecture schema. With that much code they cannot maintain one, and a developer owns a module rather than the whole graph. Chromium is about 51 million lines and has about five high-level schemas, small hand-drawn boxes.
  - The schema stays at the large parts and the links between them, with a class-level detail knob. It does not go down to how each function works. One schema cannot hold all of it. Different views are the way to add detail.
Open Source:
  - Meeting notes stay public.
  - Good first issue was tried on the context menu, which is small enough. The tag is documented. Someone at the university went through the flow on a separate account with the minimum setup: ask for the task, get it assigned, branch on a fork, open a pull request, get a review, and merge if it is fine. It was understandable. The change was a single line.
  - Many people still do not sign or verify commits, even though the book says to. The failure shows up quickly. The preconfigured account made that visible.
  - AET-126: Merge queue is in place. Pull requests can be approved in a row (about five) and merge one after another. A failing one is skipped. This was planned for later. Servo changed their workflow, in particular so WPT runs at the end of the queue, which forced the setup now. Incoming Servo commits are still applied with a force-push on main.
Measure, Test & Optimize:
  - benchmark.dev got in touch for feedback. It does not work yet, so there was nothing useful to send back. The original use is the size of the binary we ship, to see whether a change is too heavy.
  - Codecov is still running. Coverage is about 50%. Aether is covered as far as the team can take it. What remains is Servo code.
  - WPT timings will not be documented as our own design. They come from the official repository, maintained by the major browsers (Edge, Firefox, Chromium, and Safari contributors). The note records that this is an existing standard.
  - test262 on the JavaScript engine was considered and dropped. The engine is developed by the Mozilla Foundation, not by the team. It would matter for an iOS Europe requirement of 90% tests passed. Firefox has already given up on that, so it is out of scope here.
