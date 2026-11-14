Anyone with a GitHub account can edit this wiki. A set-up that did not work helps others too.

## Add a page

1. Sign in to GitHub.
2. Open the page that you want to add to, for example [Setups](Setups) or [Cameras](Cameras).
3. Follow the steps at the top of that page.
4. For a new page, click **New Page**. Copy a template into it: [Template: Setup](Template-Setup) or [Template: Camera](Template-Camera). Do not use a colon or a slash in the page name. Windows cannot clone a wiki with such names.
5. Write a short message in **Edit message**, for example "Add a set-up: granite plate, 600 mm".
6. Click **Save page**.

## Change a page

1. Click **Edit** at the top of the page.
2. Make the change.
3. Write a short message in **Edit message**.
4. Click **Save page**.

To see who changed what, click the **revisions** link under the page title.

## What to write

- Write what you saw, and how you know it. "Repeatability 3 µm over 10 readings" is better than "very accurate".
- Write "unknown" for what you do not know.
- Add the version of the tool, for example 2.0.0-alpha.3. Results from the 1.x Python program go on a page of their own, marked **1.x**.
- Use short sentences, one step for each action, and the words that the program shows in **bold**.
- Link to other pages instead of copying them.

## What to leave out

- Your name, other persons' names and user names, unless you want your own name on your page.
- Serial numbers, addresses and private paths, for example `C:\Users\<name>`.
- Tracking parts and affiliate parts of shop links. Use the plain link to the item.
- Pictures that show a screen with private information. Look at each picture first.

## Pictures

1. Open an issue or a pull request on the repository, or edit any comment box on GitHub.
2. Drag the picture into the box. GitHub uploads it and writes a link.
3. Copy the link into the wiki page. Do not save the comment.

Keep pictures small. A width of 1200 pixels is enough.

## Bugs and feature requests

The wiki is for set-ups, hardware and results. A bug goes to [Issues](https://github.com/bhowiebkr/laser-level-webcam/issues). A question goes to [Discussions](https://github.com/bhowiebkr/laser-level-webcam/discussions). Link the issue from your wiki page.

## With an AI agent

An agent that works in this repository can draft a page for you. It reads `AGENTS.md`, which tells it to:

- Take the facts from the `laser` tool: `laser camera --list`, `laser camera --usb` and `laser results`.
- Ask you for the rest.
- Leave out names and private paths.
- Show you the draft. You save the page yourself.
