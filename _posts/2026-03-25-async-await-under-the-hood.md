---
layout: post
title: "Async/Await Under the Hood in JavaScript"
date: 2026-03-25
categories: [javascript, deep-dive]
tags: [javascript, async, promises, event-loop]
---

`async/await` is one of the most used patterns in modern JavaScript. But when I first learned it, I treated it like magic — type `await`, the code pauses, result comes back. Done.

That works until it doesn't. When things go wrong with async code, not understanding what's happening beneath the surface makes debugging a nightmare.

Here's what's actually going on.

## Promises First

`async/await` is syntactic sugar over **Promises**. You can't understand `async/await` without understanding Promises first.

A Promise is an object representing the eventual completion (or failure) of an asynchronous operation:

```js
const fetchUser = (id) => {
  return new Promise((resolve, reject) => {
    // simulate an API call
    setTimeout(() => {
      if (id === 1) resolve({ id: 1, name: "Noella" });
      else reject(new Error("User not found"));
    }, 500);
  });
};
```

The `.then()` / `.catch()` API works, but nesting multiple async operations creates "callback hell" — just with promises instead of callbacks.

## Enter async/await

`async/await` lets you write async code that *reads* like synchronous code:

```js
const getUser = async (id) => {
  try {
    const user = await fetchUser(id);
    console.log(user.name); // "Noella"
  } catch (err) {
    console.error(err.message);
  }
};
```

The `await` keyword **suspends execution of the current `async` function** until the Promise resolves. The function returns control to the caller in the meantime — the thread is never blocked.

## The Event Loop Connection

This is where it gets interesting. JavaScript is single-threaded. So how does it "pause" a function without blocking everything else?

The answer: the **Event Loop** and the **microtask queue**.

When you `await` a Promise:

1. The async function is suspended and its continuation is scheduled as a **microtask**.
2. Control returns to the caller (and up the call stack).
3. The event loop processes other work.
4. When the awaited Promise resolves, the continuation (the rest of the function after `await`) is pushed onto the microtask queue.
5. Microtasks are processed before the next event loop tick — so your code resumes quickly.

```js
console.log("1 - synchronous");

const run = async () => {
  console.log("2 - before await");
  await Promise.resolve();
  console.log("4 - after await (microtask)");
};

run();
console.log("3 - also synchronous");

// Output: 1, 2, 3, 4
```

## Common Mistake: Forgetting await is Sequential

This is slow — each fetch waits for the previous one:

```js
// ❌ Sequential (total time = sum of all fetch times)
const a = await fetch("/api/a");
const b = await fetch("/api/b");
const c = await fetch("/api/c");
```

This is fast — all three run in parallel:

```js
// ✅ Parallel (total time = slowest fetch)
const [a, b, c] = await Promise.all([
  fetch("/api/a"),
  fetch("/api/b"),
  fetch("/api/c"),
]);
```

Use `Promise.all` whenever your async operations are independent.

## Wrapping Up

`async/await` doesn't pause JavaScript. It suspends a function, yields control, and resumes via the microtask queue when the awaited value is ready. Understanding this makes you a better debugger and a better writer of concurrent code.

Next up: [Building a CLI tool in Node.js](#).
