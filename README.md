# CS Homework Site

A static GitHub Pages knowledge site for worked computer-science examples, focused on operating systems, scheduling, page replacement, deadlocks, parsing, and homework-style explanation pages.

## Portfolio highlights

- Demonstrates static-site publishing with plain HTML/CSS, metadata files, sitemap, robots config, and GitHub Pages automation.
- Organizes many standalone explanation pages into a searchable, crawlable study site rather than loose notes.
- Includes structured article metadata and generated topic-bank data for content expansion.
- Useful as a lightweight example of content architecture, static delivery, and SEO-friendly publishing.

## Included content

- CPU scheduling examples such as Round Robin, SJF, Priority Scheduling, and MLFQ.
- Page replacement examples such as FIFO, LRU, and Belady anomaly.
- Deadlock detection and Banker's Algorithm walkthroughs.
- Compiler/parser examples such as FIRST/FOLLOW sets and shift-reduce parsing.
- Shared styling, metadata, sitemap, and publishing helpers.

## Project structure

```text
index.html              # Site entry point
articles.html           # Article listing
*.html                  # Standalone topic pages
style.css               # Shared styling
articles.json           # Article metadata
faq.json                # FAQ metadata
sitemap.xml             # Static publishing sitemap
robots.txt              # Crawler hints
tools/                  # Helper tooling
topic_bank_auto.json    # Generated topic bank
.github/                # GitHub Pages automation
```

## Local development

Open `index.html` directly in a browser, or serve the folder with any static file server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Portfolio framing

This is a compact static publishing project. It is useful to discuss when asked about organizing educational content, SEO-friendly static pages, GitHub Pages deployment, and maintaining a site without a heavier framework.
