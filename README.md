# Opus 5.6 Starter Kit

Four small apps built with Claude Opus 5.6, and the prompts to make your own. Each app is one HTML file: download it, double-click it, and it runs in your browser. No install, no account, no internet needed.

## The apps

| App | What it does | File |
|---|---|---|
| Subscription Finder | Reads a CSV export from your bank and lists what repeats, the cost per year and price rises | [subscription-finder.html](tools/subscription-finder.html) |
| Room Planner | Shows if furniture fits in your room, to scale | [room-planner.html](tools/room-planner.html) |
| Invoice Maker | Fill in an invoice and save it as a PDF | [invoice-maker.html](tools/invoice-maker.html) |
| Meeting Cost | Shows what a meeting costs while it runs | [meeting-cost.html](tools/meeting-cost.html) |

To download one: open the file here, then press the download button at the top right of the code.

**Privacy:** the apps contain no network code. The room planner and the invoice maker remember your last layout or invoice in your own browser.

**Limits:** tested on made-up data in Chromium-based browsers. Check important numbers yourself. Invoice rules differ by country.

## The 5-line prompt

```
GOAL     what I can do when this is finished
INPUT    what I will put in (a file, numbers, a photo)
OUTPUT   one HTML file that works offline, on a phone and a laptop
LIMITS   what must never happen
CHECK    the exact cases you must test before you say it's done
```

## App prompts

These are cleaned-up versions, with the checks added after testing. Your result will look different.

### Subscription finder

```
GOAL: Build me a page that finds every subscription in my bank payments.
INPUT: A CSV file I choose on the page. Banks use different column names,
date styles and number formats (1,234.56 and 1.234,56), so handle those.
OUTPUT: One HTML file that works offline. Show the total per year in big
numbers, then a table: name, how often, last price, cost per year, last paid.
Mark subscriptions that got more expensive and ones that already stopped.
Add a button that loads made-up sample data.
LIMITS: My file must never leave the page. No outside libraries, no network.
Don't count groceries or other irregular shopping as subscriptions.
CHECK: Test it with a price rise, a cancelled subscription, weekly shopping
at one store, two subscriptions with the same company name, and a file with
the wrong columns. Fix what fails, then tell me what you couldn't test.
```

### Room planner

```
GOAL: Build me a room planner so I know if furniture fits before I buy it.
INPUT: Room width and depth in cm. Furniture with a name, width and depth.
OUTPUT: One HTML file that works offline. Show the room from above, to scale.
I can drag, rotate and remove pieces, and use the arrow keys for 1 cm steps.
Show the distance from the selected piece to all four walls.
LIMITS: Nothing can leave the room. Keep my layout after I close the page.
CHECK: Try a sofa wider than the room, two pieces touching but not
overlapping, rotating a piece in a corner, and making the room smaller after
I've placed everything. Look at the page yourself and fix what looks wrong.
```

Add this line if you attach a photo of a sketch:

```
Here is my sketch. Use the sizes written on it. Before you build anything,
tell me which sizes are missing or don't add up.
```

### Invoice maker

```
GOAL: Build me an invoice page I can fill in and save as a PDF.
INPUT: My details, client details, lines with quantity and price, tax %.
OUTPUT: One HTML file that works offline. It should look like a clean paper
invoice and print on one A4 page without buttons or empty hints.
Remember my details. Add a "next invoice" button that raises the number by 1
and clears the client.
LIMITS: Money must be exact to the cent. Never invent tax rules for me.
CHECK: 2.5 hours at 39.99 plus 450.00, with 20% tax, must give 549.98,
110.00 and 659.98. Try prices typed as 1200.50, 1,200.50, 1.200,50 and 39,99.
Print it to PDF and look at the result.
```

## Follow-up prompts

### Try to break it

```
Treat this as a first draft. Now try to break it.
1. List 10 things a real person might type, click or upload that you did not
   plan for: other number formats, empty fields, very long names, a phone.
2. Test each one for real. Don't just read the code.
3. Fix what failed and run all 10 again.
4. Show me a short list: what you tried, what broke, what you fixed, and what
   you could not test.
```

### Change one thing

```
Change only this: [one thing].
Everything I didn't mention stays exactly as it is.
Check that one change once, then stop. If you notice other problems, list them
and don't fix them yet.
```

## CLAUDE.md for Claude Code (optional)

```
# My small apps
- One HTML file per app. Works offline. No outside libraries.
- Before you start, tell me your plan in two sentences.
- Test in a real browser, on a phone-sized screen too.
- Money is counted in whole cents.
- Never send my data anywhere.
- When you finish, list what you could not test.
```

## Useful links

- [Claude Opus 5.6 and Sonnet 5.6 launch post](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)
- [Prompting Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)

Made by [Flindar on X](https://x.com/8Flindar8). MIT licence. Not affiliated with Anthropic.