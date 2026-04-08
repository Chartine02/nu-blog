---
layout: post
title: "Automating Code Quality Checks with GitHub Actions"
date: 2026-04-08
categories: [devops, workflow]
tags: [github-actions, ci, markdownlint, automation]
---

Every time you open a pull request, someone has to review it. That review often catches the same kinds of issues over and over: inconsistent formatting, broken links, missing code block languages. These are mechanical checks — and mechanical checks should be automated.

This post documents how I set up a markdownlint workflow for this very blog, and why automation like this matters.

## What is a CI Workflow

CI stands for *Continuous Integration*. In practice, it means: every time code changes, a set of automated checks runs to verify the change doesn't break anything (or violate your standards).

GitHub Actions makes this easy. A workflow is just a YAML file in `.github/workflows/`:

```
name: Lint Markdown

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  markdownlint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install -g markdownlint-cli
      - run: markdownlint --config .markdownlint.yml "**/*.md"
```

## Why Markdownlint

Since every post on this blog is written in Markdown, linting Markdown is the most natural automated check to add. `markdownlint-cli` catches:

- Lists not surrounded by blank lines (which renders incorrectly in some parsers)
- Fenced code blocks with no language tag (breaks syntax highlighting)
- Headings with no blank line after them
- Trailing spaces

These aren't bugs in the traditional sense — but they're inconsistencies that accumulate and make the source harder to read and maintain.

## Branch Protection

The real power comes from combining CI with branch protection rules. In GitHub repository settings, you can require a workflow to pass before any PR can be merged. This turns the linter from "something that runs" into "something that must pass".

The workflow is the gatekeeper. You can't merge broken Markdown.

## What I Learned

Setting this up took under an hour. The interesting part was discovering that my existing posts had a number of small issues — lists immediately after paragraphs without a blank line, a code block without a language tag, a trailing space. None of these broke the rendered output visibly, but they were there.

Running the linter surfaced all of them at once. That's the point: automation sees everything consistently, every time, without fatigue.

The lesson applies beyond linting. Any mechanical check that currently requires human attention is a candidate for automation. Every check you automate is one fewer thing a human reviewer has to think about — freeing them to focus on the things that actually require judgment.
