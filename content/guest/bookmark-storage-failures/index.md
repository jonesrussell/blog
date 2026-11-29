---
title: "When a bookmark button should say no"
date: 2026-11-30
categories: [guest]
tags: [javascript, testing, accessibility]
summary: "Use explicit results and small tests to keep browser-storage failures from looking like successful saves."
slug: "bookmark-storage-failures"
draft: true
author:
  name: "Jake Tao"
  bio: "Jake helps operate a Chinese learning-resource catalog and works on practical web interfaces."
  url: "https://resources.packscena.com/"
  github: "JonathanOwenTJ"
---

A bookmark button has a deceptively simple contract: when the interface says “saved”, the item should be available on the next visit. Browser storage can refuse access or reject a write, and a malformed old value can make a later read fail. If the UI updates first and catches errors later, a user can receive a success message for data that was never saved.

The following is a standalone example, not the production implementation of a particular site. It keeps storage behind an injected dependency so the failure cases can be exercised without changing the browser's global storage. It returns results; the caller decides what to display.

```js
const KEY = 'bookmarks.v1';
function readBookmarks(storage) {
  let raw;
  try { raw = storage.getItem(KEY); } catch { return { ok: false, reason: 'storage_unavailable' }; }
  if (raw === null) return { ok: true, ids: [] };
  try {
    const ids = JSON.parse(raw);
    if (!Array.isArray(ids) || ids.some(id => typeof id !== 'string')) return { ok: false, reason: 'invalid_data' };
    return { ok: true, ids: [...new Set(ids)] };
  } catch { return { ok: false, reason: 'invalid_data' }; }
}
function toggleBookmark(storage, id) {
  if (typeof id !== 'string' || !id.trim()) return { ok: false, reason: 'invalid_id' };
  const existing = readBookmarks(storage);
  if (!existing.ok) return existing;
  const present = existing.ids.includes(id);
  const ids = present ? existing.ids.filter(x => x !== id) : [...existing.ids, id];
  try { storage.setItem(KEY, JSON.stringify(ids)); } catch { return { ok: false, reason: 'storage_unavailable' }; }
  return { ok: true, saved: !present, count: ids.length };
}
export { KEY, readBookmarks, toggleBookmark };
```

The key decision is to update the visible count **only after** `setItem` succeeds. When reading fails, the function returns without writing. If previously saved JSON has the wrong shape, it also returns an error instead of replacing the old value with an empty list. That is a conservative choice: a real application can add an explicit recovery or export action, but silently overwriting data is a poor default.

Pass a storage object that implements `getItem` and `setItem`. In a browser, obtaining `window.localStorage` itself can throw in restricted contexts, so the integration layer must catch that access as well; passing a storage object is not a guarantee that the browser permits it. For `invalid_data`, show a distinct recovery message rather than telling the user to change their browser settings. When a write is rejected, show a failure and leave the visible state unchanged.

## Test the observable contract

With Node.js 22, put the module in `bookmarks.js` inside a folder whose `package.json` contains `{ "type": "module" }`. Put this test file beside it and run `node --test bookmarks.test.js`:

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import { KEY, readBookmarks, toggleBookmark } from './bookmarks.js';
function memoryStorage(initial = {}) {
  const data = new Map(Object.entries(initial));
  return { getItem(k) { return data.has(k) ? data.get(k) : null; }, setItem(k, v) { data.set(k, v); } };
}
test('save and remove report only persisted values', () => {
  const s = memoryStorage();
  assert.deepEqual(toggleBookmark(s, 'a'), { ok: true, saved: true, count: 1 });
  assert.deepEqual(toggleBookmark(s, 'a'), { ok: true, saved: false, count: 0 });
  assert.deepEqual(readBookmarks(s), { ok: true, ids: [] });
});
test('a rejected write cannot be reported as success', () => {
  const s = { getItem() { return null; }, setItem() { throw Error('quota'); } };
  assert.deepEqual(toggleBookmark(s, 'a'), { ok: false, reason: 'storage_unavailable' });
});
test('unavailable reads fail before any write', () => {
  let writes = 0;
  const s = { getItem() { throw Error('denied'); }, setItem() { writes++; } };
  assert.deepEqual(toggleBookmark(s, 'a'), { ok: false, reason: 'storage_unavailable' });
  assert.equal(writes, 0);
});
test('malformed or wrong-shaped data is not overwritten', () => {
  for (const value of ['broken-json', '{"a":1}', '[1]']) {
    const s = memoryStorage({ [KEY]: value });
    assert.deepEqual(toggleBookmark(s, 'a'), { ok: false, reason: 'invalid_data' });
    assert.equal(s.getItem(KEY), value);
  }
});
test('duplicate stored ids normalize without altering the original until a write', () => {
  const s = memoryStorage({ [KEY]: '["a","a","b"]' });
  assert.deepEqual(readBookmarks(s), { ok: true, ids: ['a','b'] });
  assert.deepEqual(toggleBookmark(s, 'b'), { ok: true, saved: false, count: 1 });
});
```

The two injected failures are deliberate: one throws while reading, and the other allows a read but throws while writing. The tests also cover malformed stored data and duplicate IDs. They establish the module's behavior in a small in-memory fixture. They do **not** establish that a real browser's private mode, quota handling, keyboard focus, or assistive technology behaves correctly. Those need browser-level checks with the actual application and a way to reproduce the storage restriction.

One useful manual check is to save an item, reload, and confirm it remains saved. For a failure-path check, use a test environment in which the storage dependency is deliberately configured to reject writes, then verify that the user sees the failure. Keeping a known working path next to an explicit failure path makes it harder for a green test suite to hide a false success message.

*Disclosure: AI assisted in writing the article, example code, and tests. The tests were executed locally; the production site's complete interaction was not tested for this article.*
