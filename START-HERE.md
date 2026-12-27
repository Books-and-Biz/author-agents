# Start here: use one free Author Agent

The ZIP contains eight **kits**, not eight apps that turn on when downloaded. You only need one kit today. The kit tells your AI app what job to do; your own book information stays in a separate folder.

## Easiest first run

1. [Download the free ZIP from GitHub](https://github.com/Books-and-Biz/author-agents/archive/refs/heads/main.zip). You do not need a GitHub account.
2. Choose **one** agent below. For book links on Amazon, Barnes & Noble, Kobo, and other stores, choose **Book Page Watch** (the link watcher).
3. In Codex desktop or Claude Cowork, attach the ZIP or open the extracted folder. Open the [prompt builder](https://books-and-biz.github.io/author-agents/#install), choose your agent and app, click **Copy first-run prompt**, and paste it into your AI app.
4. Let the AI app ask you for the first piece of information. Start with **one** book, link, task, or question. Ask it to show you the filled input file before it runs.
5. Review the first saved result. You can run the agent manually whenever you want. A recurring schedule is optional.

If your AI app says it cannot read or write the ZIP or folders, ask it how to open the kit in a file-capable session. The ZIP download alone does not install the agent.

## What are these files?

- `.md` files are instructions and notes for the AI app. Most members do **not** need to edit them.
- The input `.csv` file is a simple table for **your** facts. The AI app can help fill it from your answers.
- `Run Log.csv` and files named `Checks.csv` or `Site Checks.csv` record **results**. They are not where you enter book links.
- A **data folder** is an ordinary folder on your computer for **your** book details and the agent's saved results. For example, create `Documents/Author Agent Info`. Your AI app can help you make it.
- Keep that data folder separate from the downloaded kit so a future kit download does not overwrite your information.

| Agent | Put your information in | First thing to give it | Video |
| --- | --- | --- | --- |
| Author Weekly Desk | `Tasks.csv`, `Author Profile.md` | One book and up to three tasks | [Watch](https://youtu.be/IyttbdhLGHk) |
| Book Page Watch | `Pages.csv` | One public book page URL | [Watch](https://youtu.be/JeWKWZk_DJU) |
| Launch Deadline Desk | `Launch.csv` | One confirmed launch task or date | [Watch](https://youtu.be/4drBHz0YPqE) |
| Reader Question Desk | `Questions.csv`, `Books.csv` | One anonymous reader question and approved book facts | [Watch](https://youtu.be/FIhgqnzqb6c) |
| Review Signal Desk | `Review Notes.csv` | One or two public review links or excerpts | [Watch](https://youtu.be/p3pxVn9FUYc) |
| Newsletter Idea Desk | `News.csv`, `Books.csv` | One confirmed announcement or approved book fact | [Watch](https://youtu.be/wo_73rZrY48) |
| Backlist Opportunity Desk | `Catalog.csv` | One older book and its public link | [Watch](https://youtu.be/lOjmIq5fVD8) |
| Author Site Path Watch | `Site Paths.csv` | One public site page and where its button should lead | [Watch](https://youtu.be/omC1ixW-Tlc) |

## Pick by the thing you keep forgetting

| If this sounds like you | Start with | Ask it to run |
| --- | --- | --- |
| The newsletter never goes out | Newsletter Idea Desk | `weekly-idea-list`, then `issue-draft` |
| My website is out of date | Author Site Path Watch | `site-refresh` |
| I never ask for reviews | Review Signal Desk | `review-ask` |
| Everything takes longer than I think | Author Weekly Desk | `monday-plan`. It compares your estimates with your real times once three finished tasks have both |
| I make the list, then do not do the list | Author Weekly Desk | `daily-one-thing` |
| I do everything myself | Author Weekly Desk | `monday-plan`, and read Hand Off or Drop |
| I forget this is a business | Author Weekly Desk | `monthly-business-check` |
| I work too late, or through my days off | Author Weekly Desk | `monday-plan`, with your stop time and days off in `Author Profile.md` |
| I never notice what I got done | Author Weekly Desk | `friday-review` |
| I rush past release day to the next book | Launch Deadline Desk | `launch-closeout` |

**In Lab Premium:** if you forget to reply, ship orders, or promote your own books, freeze when you have to talk about your book, or start too many projects, the Follow-Up, Book Promo, Author Event, and Project Focus Desks cover those. [See what Premium includes](https://books-and-biz.github.io/author-agents/#premium).

**Already using an older kit?** Keep your data folder. Download the new kit and ask your AI app to add any missing template files or columns without changing your rows.

## Book Page Watch: where do Amazon and B&N links go?

Put them in **`Pages.csv`**. Find it under `roles/book-page-watch/templates/`, or ask your AI app to copy that template into your own author-information folder and fill it with you. Use **one row per public page**: an Amazon listing is one row, a Barnes & Noble listing is another. The column `canonical_url` means the page link. `expected_title`, `expected_pen_name`, `expected_format`, and `region` describe what you expect to see. `active` is `true` for a page you want checked.

For a harmless practice run, this is a real public-domain example row:

```csv
id,book,canonical_url,expected_title,expected_pen_name,expected_format,region,active
P1,Pride and Prejudice,https://www.gutenberg.org/ebooks/1342,Pride and Prejudice,Jane Austen,EPUB3,US,true
```

Replace that example with your own public book pages when you are ready. The agent reports blocked pages as **unknown**, not automatically broken.

## Need a person to help?

[Join AIWEAF free on Heartbeat](https://app.heartbeat.chat/aiweaf/invitation?code=CG8J5F) if you are new. Then open the [free Author Agents course](https://app.heartbeat.chat/aiweaf/courses/c/8546726f-23a6-46a5-9e4c-ca7d274b1c59). Each agent lesson has the walkthrough at the top and a first-run prompt. You can ask for help in [Systems and Agents](https://app.heartbeat.chat/aiweaf/t/systems-and-agents); say which agent and step you reached. Do not post passwords or private reader information.
