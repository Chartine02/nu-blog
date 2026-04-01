---
layout: post
title: "Building a CLI Tool with Node.js"
date: 2026-03-18
categories: [projects, nodejs]
tags: [nodejs, cli, javascript, tutorial]
---

Command-line tools are some of the most satisfying things to build. You create something useful, use it yourself, and can share it with others in a single `npm install -g`. 

In this post I'll walk through how I built a simple task manager CLI in Node.js — from scratch, no framework.

## What We're Building

A CLI called `tasks` that supports:

```bash
tasks add "Write blog post"
tasks list
tasks done 1
tasks remove 1
```

Tasks are stored locally in a `tasks.json` file. Nothing fancy — but it's real and useful.

## Project Setup

```bash
mkdir tasks-cli && cd tasks-cli
npm init -y
```

Install [Commander.js](https://github.com/tj/commander.js/) — the most popular library for building Node.js CLIs:

```bash
npm install commander
```

## The Storage Layer

First, a simple file-based store:

```js
// store.js
import fs from "fs";
import path from "path";

const FILE = path.join(process.env.HOME, ".tasks.json");

export const load = () => {
  if (!fs.existsSync(FILE)) return [];
  return JSON.parse(fs.readFileSync(FILE, "utf8"));
};

export const save = (tasks) => {
  fs.writeFileSync(FILE, JSON.stringify(tasks, null, 2));
};
```

Keeping it in `~/.tasks.json` means it's available from anywhere on your machine.

## Defining Commands with Commander

```js
// index.js
import { program } from "commander";
import { load, save } from "./store.js";

program.name("tasks").description("A minimal CLI task manager").version("1.0.0");

program
  .command("add <task>")
  .description("Add a new task")
  .action((task) => {
    const tasks = load();
    tasks.push({ id: Date.now(), text: task, done: false });
    save(tasks);
    console.log(`✅ Added: "${task}"`);
  });

program
  .command("list")
  .description("List all tasks")
  .action(() => {
    const tasks = load();
    if (tasks.length === 0) return console.log("No tasks yet!");
    tasks.forEach((t, i) =>
      console.log(`${i + 1}. [${t.done ? "x" : " "}] ${t.text}`)
    );
  });

program
  .command("done <number>")
  .description("Mark a task as done")
  .action((num) => {
    const tasks = load();
    const task = tasks[Number(num) - 1];
    if (!task) return console.error("Task not found.");
    task.done = true;
    save(tasks);
    console.log(`Marked as done: "${task.text}"`);
  });

program.parse();
```

## Making it Executable

Add this to the top of `index.js`:

```js
#!/usr/bin/env node
```

Then in `package.json`:

```json
{
  "bin": {
    "tasks": "./index.js"
  }
}
```

Now `npm link` will install it globally on your machine so you can run `tasks` from anywhere.

## What I Learned

- Commander.js makes argument parsing trivially easy
- Storing data in a JSON file in `$HOME` is a totally valid approach for personal tools
- The `#!/usr/bin/env node` shebang is essential for making the script executable

The [full source is on GitHub](#). Next up: building a React weather dashboard.
