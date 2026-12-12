# Address label maker

A single web page that turns a Google Contacts CSV export into printable mailing labels: one address per label, centered, with a page break after each. Built for 4 × 2 in labels on a label printer; the size is adjustable.

**Your contacts never leave your computer.** The page reads the CSV in your browser. This repo and the GitHub Pages site contain only code, no addresses. Don't commit a real contacts export to the repo.

## Use it

1. Export your contacts: go to [contacts.google.com](https://contacts.google.com), click the label you want (e.g. *Christmas Cards 2026*), then **Export → Google CSV**.
2. Open the site and drop the CSV onto the page.
3. Read the checklist above the labels (see below) and fix anything in Google Contacts, or click a label to correct it just for this print.
4. Click **Print labels**. In Chrome's print dialog choose the label printer, set the paper to the label size (4 × 2 in), margins **None**, scale **100%**.

**Download HTML file** saves the finished labels as a plain HTML file you can email to someone. They open it in Chrome and press Ctrl+P (Cmd+P on Mac); it prints the same way, no site needed.

## What it does with each contact

- **Name:** uses a custom field named `Card Name` if the contact has one (e.g. "Adam and Melissa Goldberg"); otherwise First Name + Last Name.
- **Address:** Address 1, falling back to Address 2. Contacts with no address are left out and listed.
- **Cleanup:**
  - drops the `US` / `United States` line on domestic addresses
  - writes out country codes in capitals on international mail (`FR` → `FRANCE`, `CA` → `CANADA`)
  - joins city, state and ZIP that were split across lines
  - moves `Apt` / `Unit` / `#` numbers from the city line to the end of the street line
  - joins a Canadian postal code onto the city line and adds `CANADA` if it was missing
  - capitalizes lowercase state codes
- **Text size:** starts at the size you pick (default 15 pt) and shrinks a label only if its longest line or total height wouldn't fit.

## The checklist

Shown above the labels after you load a file:

| Section | Meaning |
|---|---|
| No address, left out | Contacts with no address; add one or ignore. |
| Check before printing | Missing comma or state, a street and city run together on one line, names that look like nicknames. |
| Same street address on more than one label | Possible duplicates (same house number, street and ZIP). |
| Text made smaller to fit | Labels printed below your chosen size. |
| Fixed automatically | What the cleanup changed, so you can fix it at the source if you like. |

Typos it can't catch (a misspelled city, a wrong ZIP) still need a look.

## Put it on GitHub Pages

1. Create a repo (e.g. `address-labels`) and add `index.html`, `README.md` and `sample-contacts.csv`.
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`, **Save**.
3. After a minute the site is at `https://<your-username>.github.io/address-labels/`.

Free GitHub accounts can only publish Pages from public repos. That's fine here because the repo holds no contact data.

## Try it without real data

Load `sample-contacts.csv`. It has fake contacts covering each case: a Card Name, a unit on the city line, a split city/state/ZIP, international addresses, a nickname, a missing address and a second contact group.

## Why not print from a preview?

Print from the page opened directly (the GitHub Pages URL or the downloaded file). Viewers that show a page inside a frame (Claude's artifact viewer, some file previewers) ignore the label size and page breaks, and everything runs together on letter paper.
