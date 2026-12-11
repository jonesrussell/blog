---
title: "A screenshot is not a print test: check the PDF Playwright actually produces"
date: 2026-12-11
categories: [guest]
tags: [playwright, testing, css]
summary: "A tiny booking-confirmation fixture shows how a screen-media override can survive into PDF export, and how to assert the emitted document."
slug: "playwright-print-media-pdf-check"
draft: true
author:
  name: "Cloudbrowser team"
  bio: "Developers working on persistent remote Chromium workspaces and browser QA."
---

An HTML screenshot and a PDF can both look polished while only one contains what the person needs. The problem is especially easy to miss when the same Playwright page is used for a screen capture and a download.

Consider a booking confirmation with two acceptance criteria:

- On screen, a visitor can change the booking or return to the schedule.
- In the printed document, those controls disappear and the instruction to bring the confirmation is present.

These are two different outputs. Testing the screen alone cannot establish the second criterion.

## A small fixture

Save this as `print-test.cjs` and run it with Node.js, Playwright, and a locally installed Google Chrome. The page is entirely synthetic: no server, customer record, external URL, or sign-in is needed.

```sh
npm init -y
npm install playwright
node print-test.cjs
```

```js
const { chromium } = require('playwright');
const fs = require('node:fs/promises');

const html = `<!doctype html>
<html lang="en">
<meta charset="utf-8">
<title>Booking confirmation (synthetic)</title>
<style>
  body { font: 16px system-ui; margin: 2rem; }
  .controls { display: flex; gap: 1rem; }
  .print-details { display: none; }
  @media print {
    body { margin: 0; }
    .controls { display: none; }
    .print-details { display: block; }
  }
</style>
<main>
  <h1>Workshop booking confirmation</h1>
  <p>Reference QA-041</p>
  <div class="controls">
    <button>CHANGE BOOKING</button>
    <button>BACK TO SCHEDULE</button>
  </div>
  <p class="print-details">BRING THIS CONFIRMATION TO THE DEMO DESK</p>
</main>
</html>`;

(async () => {
  const browser = await chromium.launch({ channel: 'chrome' });
  try {
    const context = await browser.newContext();
    try {
      const page = await context.newPage();
      await page.setContent(html);
      for (const [name, media] of [
        ['default', null],
        ['screen', 'screen'],
        ['print', 'print'],
        ['cleared', null],
      ]) {
        await page.emulateMedia({ media });
        const printMatches = await page.evaluate(
          () => matchMedia('print').matches
        );
        await page.screenshot({ path: name + '.png' });
        const pdf = await page.pdf({ format: 'A4' });
        await fs.writeFile(name + '.pdf', pdf);
        console.log(name, { printMatches, pdfBytes: pdf.length });
      }
      console.log('Chrome:', browser.version());
    } finally {
      await context.close();
    }
  } finally {
    await browser.close();
  }
})().catch(error => {
  console.error(error.message);
  process.exitCode = 1;
});
```

The four captures use the same context and page. We explicitly set or clear the media override before each output. The first and fourth cases both clear the override, but the fourth occurs after both forced values have been exercised.

`matchMedia("print").matches` describes the page **before** export. A screenshot uses its current media state. A PDF has different semantics: Playwright's PDF API normally uses print CSS, but an explicit screen-media emulation requests screen CSS instead. See [the Playwright PDF documentation](https://playwright.dev/docs/api/class-page#page-pdf).

## Check the artifact, not just the page

The reference alone is not a sufficient assertion: it appears in both versions. The important question is which instruction and controls made it into the exported PDF.

Install a PDF parser in an isolated Python environment, or use one you already have:

```sh
python3 -m venv .venv
. .venv/bin/activate
pip install pypdf
```

Save the following as `assert-pdf.py` and run it from the directory containing the PDFs:

```python
from pypdf import PdfReader

for name in ("default", "screen", "print", "cleared"):
    reader = PdfReader(name + ".pdf")
    text = " ".join(" ".join(page.extract_text().split())
                    for page in reader.pages)
    reference = "QA-041" in text
    instruction = "BRING THIS CONFIRMATION TO THE DEMO DESK" in text
    controls = "CHANGE BOOKING" in text or "BACK TO SCHEDULE" in text
    assert reference and len(reader.pages) == 1, name
    assert instruction == (name != "screen"), name
    assert controls == (name == "screen"), name
    print(name, reference, instruction, controls)
```

The checks operate on the generated PDF text, not the HTML source. On 11 December 2026, using Playwright 1.65.2, Chrome 158.0.8127.108 and pypdf 6.21.4, we observed:

| Media override | Print match before export | Reference | Print instruction | Screen-only controls |
| --- | --- | --- | --- | --- |
| Default / cleared | false | present | present | absent |
| Forced screen | false | present | absent | present |
| Forced print | true | present | present | absent |
| Cleared again | false | present | present | absent |

All four PDFs had one page. The screen override was the only one that retained the two buttons and omitted the instruction. Clearing it restored normal export behavior.

That result matters more than the screenshots. In the default case, `matchMedia("print")` is false at the moment we inspect the page, yet the PDF uses the intended print styles. Conversely, after a forced screen capture, a correct-looking screen screenshot tells us nothing about the exported confirmation.

## The check also matters when the browser is elsewhere

We observed the same missing-instruction/retained-controls pattern in one separate experiment using a disposable, network-blocked hosted Chrome 158.0.8127.88 and the CDP `Page.printToPDF` command after forcing screen media. That used an owned, explicitly connected [virtual browser](https://cloudbrowser.tv/virtual-browser), not its temporary guest mode. The browser and its temporary control grant were removed after the test.

That single observation is not a full four-condition remote comparison. The table above comes from the local Chrome run. You do not need any hosted service to reproduce it.

If your capture worker attaches to an already-running browser, do not assume the tab has pristine media settings at the beginning of the job. Set the media mode explicitly before the capture, and restore your own override when the work is finished. Prefer a separate page or context for independent capture jobs rather than changing a tab another user or process is using.

## What the check does and does not prove

The text check finds a missing reference, wrong instruction, or unwanted buttons. It does not establish pagination in a multipage document, clipping at a paper margin, font rendering, accessible PDF tagging, or what a printer driver will do. Those need their own acceptance checks. No physical printer or actual booking was involved here.

For a real release, keep separate evidence: a screen screenshot, the exported PDF, and assertions about the document's required content. A PDF generated after a media override is a different artifact from a screenshot of the page.

*Disclosure: the authors work on Cloudbrowser; AI assistance was used to prepare this article and test code. The examples and assertions were run as described.*
