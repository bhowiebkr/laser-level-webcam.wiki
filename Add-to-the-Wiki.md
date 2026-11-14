All persons with a GitHub account can edit this wiki. A set-up that did not operate correctly also helps other persons.

## Add a page

1. Sign in to GitHub.
2. Open the page that you want to add to, for example [Setups](Setups) or [Cameras](Cameras).
3. Do the steps at the top of that page.
4. For a new page, click **New Page**.
5. Copy a template into the page: [Template: Setup](Template-Setup) or [Template: Camera](Template-Camera).
6. Do not use a colon or a slash in the page name. Windows cannot clone a wiki with these names.
7. Write a short message in **Edit message**, for example "Add a set-up: granite plate, 600 mm".
8. Click **Save page**.

## Change a page

1. Click **Edit** at the top of the page.
2. Make the change.
3. Write a short message in **Edit message**.
4. Click **Save page**.

To see the changes and who made them, click the **revisions** link below the page title.

## What to write

- Write what you saw, and how you know it. For example, "Repeatability 3 µm in 10 readings" is better than "very accurate".
- If you do not know a value, write "unknown".
- Add the version of the tool, for example 2.0.0-alpha.3. Put results from the 1.x Python program on a different page, with the mark **1.x**.
- Use short sentences, one step for each action, and the words that the program shows in **bold**.
- Do not copy other pages. Add a link to them.

## What not to write

- Your name, the names of other persons and user names. You can put your own name on your page if you want.
- Serial numbers, addresses and private paths, for example `C:\Users\<name>`.
- Tracking parts and affiliate parts of shop links. Use the plain link to the item.
- Pictures that show a screen with private information. Look at each picture first.

## Pictures

1. On the repository, open an issue or a pull request, or edit a comment box on GitHub.
2. Drag the picture into the box. GitHub uploads the picture and writes a link.
3. Copy the link into the wiki page.
4. Do not save the comment.

Keep pictures small. A width of 1200 pixels is enough.

## Bugs and feature requests

The wiki is for set-ups, hardware and results. Write a bug in [Issues](https://github.com/bhowiebkr/laser-level-webcam/issues). Write a question in [Discussions](https://github.com/bhowiebkr/laser-level-webcam/discussions). Add a link to the issue on your wiki page.

## With an AI agent

An agent that operates in this repository can write a draft page for you. It reads `AGENTS.md`, which tells it to:

- Get the facts from the `laser` tool: `laser camera --list`, `laser camera --usb` and `laser results`.
- Ask you for the other data.
- Not write names and private paths.
- Show you the draft. Save the page only with your approval.
