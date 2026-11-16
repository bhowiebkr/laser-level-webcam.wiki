Only the collaborators of the repository can edit this wiki. Other persons post their page in [Show and tell](https://github.com/bhowiebkr/laser-level-webcam/discussions/categories/show-and-tell), and a collaborator adds it to the wiki. A set-up that did not operate correctly also helps other persons.

## Post in Show and tell

1. Sign in to GitHub.
2. Open [Show and tell](https://github.com/bhowiebkr/laser-level-webcam/discussions/categories/show-and-tell).
3. Click **New discussion**.
4. Write a title, for example "Set-up: granite plate, 600 mm" or "Camera: C922 Pro Stream Webcam".
5. For a set-up or a camera, copy a template into the text: [Template: Setup](Template-Setup) or [Template: Camera](Template-Camera).
6. For a row in a table, for example on [Lasers](Lasers) or [Results](Results), write the value of each column.
7. Drag your pictures into the text.
8. Click **Start discussion**.

A collaborator copies your post to the wiki and adds a link to it.

## Add a page

Only collaborators can do these steps.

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

In a post in Show and tell, drag the picture into the text. For a wiki page:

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
- Show you the draft. Save the page, or post it in Show and tell if you cannot edit the wiki, only with your approval.
