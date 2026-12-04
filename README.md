# BruinLab

A free, hands-on course that teaches high school students how AI works and when to trust it.

**Made by [X3KLE](https://github.com/X3KLE)** · about 18,500 lines of code

![BruinLab's home page](images/home.png)

## What's inside

- **Twelve lessons** in three paths: understand AI, use it well, and use it responsibly. Each has an activity, a quiz that explains every answer, and cited sources.
- **Eight labs** where you test the ideas yourself.
- **A final challenge** that covers everything.
- **XP, ranks and thirteen badges**, each earned by reaching a fixed goal.
- **No accounts and no tracking.** Progress stays in your own browser, and you can export it, move it or erase it.

## Learn by doing

**Training-Data Lab.** Train a small model to spot ripe fruit. It scores 75%, which sounds fine until you find out which farm it fails.

![A chart of fruit with the model's mistakes in red](images/training-data-lab.png)

**Pattern-Recognition Lab.** Draw Xs and Os to train a model, then try to fool it.

![Training a model on drawings of X and O](images/pattern-lab.png)

The other six labs cover prompting, fact-checking, bias, privacy, misinformation, and deciding when using AI is fair.

| Lessons | Labs | Progress |
|---|---|---|
| ![Lesson list](images/lessons.png) | ![Lab list](images/labs.png) | ![Rank, XP and badges](images/progress-and-badges.png) |

## How it's built

**The site** is React and strict TypeScript. Each lab is split in two: the logic, which can be tested on its own, and the screen you use. Saved progress is checked every time it loads, so a damaged file can't break a page.

**The server** is a small API for live AI. Before anything is sent, it:

- checks the request's size and shape
- looks for personal information and refuses it, using the same check as the website
- limits how often each person can ask, without keeping their raw IP address
- stops at a daily limit, while the rest of the site keeps working

**The setup** includes scripts to prepare the server, put out a new version, and roll back a bad one.

## Testing

- 92 unit tests, all passing
- Browser tests for lessons, labs, settings, navigation and security
- Automatic accessibility checks
- A scan that stops the build if anything that looks like a secret key ends up in the site

## Good to know

The labs are simulations that run in your browser. A live AI connection is built but turned off.

## Built with

React 19, TypeScript, Vite, Tailwind CSS, React Router and Zod, with a Hono API on Node.js behind nginx on AWS. Tested with Vitest, Playwright and axe-core.

---

Made by [X3KLE](https://github.com/X3KLE), with help from AI coding tools including Claude. The code is private; this page is a showcase. See [all my projects](https://github.com/X3KLE/X3KLE).
