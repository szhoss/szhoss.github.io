---
layout: post
title: 'A Minimalist Obsidian Vault: Flat Structure, Simple Workflow'
categories:
- Technology
tags:
- note-taking
- obsidian
- markdown
date: 2026-11-29 16:06 +0800
---
I use [Obsidian](https://obsidian.md/) as my personal workspace for taking notes, keeping a journal, managing projects, and writing.

Over time, I have come to prefer a simpler approach to organizing information: fewer folders, fewer categories, and fewer rules.

My vault is built around three principles: **minimalism, flexibility, and portability**.

## Design Philosophy

- **Flat Structure**  
  I avoid deeply nested folders and complicated hierarchies. Most of my notes live in just two folders: `Daily` and `Notes`. This keeps the filesystem simple and eliminates unnecessary decisions about where to put things.
- **Minimalism**  
  I keep note types and metadata to a minimum. Every organizational feature should serve a practical purpose. I would rather spend my time reading, thinking, and writing than maintaining my note-taking system.
- **Portability**  
  My notes are stored as plain Markdown files on my local computer. I use Git for version control and backup, and avoid unnecessary dependence on proprietary formats or application-specific features. My knowledge base should remain accessible even if I stop using Obsidian.

## Vault Structure

The entire folder structure is deliberately simple:

```text
Vault/
│
├── Daily/
├── Notes/
├── Attachments/
├── Templates/
├── Bases/
└── .obsidian/
```

- **Daily/** — Dated entries, including daily journals, travel journals, and class notes.
- **Notes/** — All other notes, including ideas, memos, projects, reading notes, and writing drafts.
- **Attachments/** — Images, PDFs, and other attachments.
- **Templates/** — Templates for creating new notes.
- **Bases/** — Obsidian Bases configurations for browsing and organizing notes.
- **.obsidian/** — Obsidian settings and configuration files.

Rather than creating a separate folder for every category, I keep notes together and use metadata to distinguish between them.

## Note Types

Every note has a `type` property in its YAML frontmatter.

I currently use six basic types:

| Type | Purpose |
|---|---|
| Daily | Dated journals and records |
| Idea | Ideas, insights, and reflections |
| Memo | Temporary notes and reminders |
| Project | Project-related notes |
| Book Notes | Notes on books |
| Writing | Essays, articles, and drafts |

This simple classification system is sufficient for most of my needs. Combined with [Obsidian Bases](https://obsidian.md/help/bases), it allows me to create different views of my notes without introducing more folders.

## Get the Template

I have made a reusable version of my vault available on GitHub:

**[Minimalist Obsidian Vault](https://github.com/szhoss/minimalist-obsidian-vault)**

Feel free to use it, fork it, or adapt it to your own workflow.

It is not intended to be a universal solution. It is simply my attempt to build a personal knowledge base that is easy to maintain, independent of any particular application, and flexible enough to grow with me.
