# Kore · קורא

**A live board of open calls for artists and photographers, refreshed every morning by an AI agent.**

[**Open the site →**](https://open-calls-kappa.vercel.app)

Residencies, prizes, grants and exhibitions are scattered across dozens of sites, and deadlines are easy to miss. Kore collects the ones open to artists living in Israel into one Hebrew list, sorted by what closes next. (*Kol kore*, קול קורא, is Hebrew for "open call".)

![The board: calls sorted by deadline, with search and filters](docs/board.png)

## What it does

- **Find:** search, and filter by deadline, type, location and entry fee.
- **Stay honest:** a detail that was not confirmed on the organizer's page is labelled "לוודא" (check this).
- **Plan ahead:** calls that return every year move to their own tab, with the last known deadline.
- **Make it yours:** sign in with Google to pick topics, save calls, mark what you submitted and see which friends applied. Browsing needs no account.

![Calls matched to your topics, with a saved call and the friends who applied](docs/signed-in.png)

| Pick your topics | On a phone |
|---|---|
| <img src="docs/topics.png" alt="Topic picker" width="560"> | <img src="docs/mobile.png" alt="The board on a phone" width="220"> |

<sub>Screenshots use a demo account; the people shown are made up.</sub>

## How it updates itself

Every day at 07:12 Israel time, a scheduled Claude agent runs in the cloud. It doesn't depend on anyone's computer being on.

```mermaid
flowchart LR
    A["07:12<br>agent starts"] --> B["Search the web<br>Hebrew + English"]
    B --> C["Open each page<br>deadline, fee, eligibility"]
    C --> D["Update calls.json<br>and validate it"]
    D --> E["Commit to main"]
    E --> F["Vercel redeploys<br>the site"]
```

1. **Search.** It looks for new calls in Hebrew and English.
2. **Check.** It opens each result and looks for the deadline, the fee, what is offered and whether someone living in Israel can apply. What it can't confirm is added with `verified: false`, not guessed.
3. **Tidy up.** Yearly calls that closed become `recurring`, and reopen when a new edition is announced. One-off calls are deleted 30 days after their deadline.
4. **Publish.** It commits [`data/calls.json`](data/calls.json), and Vercel redeploys. It commits even when nothing new was found, so the "updated" time on the site shows that the scan really ran. The dot beside it changes if the last update is more than 36 hours old.

Between scans, the page hides calls whose deadline has passed by comparing dates in the browser. The [commit history](https://github.com/yuvalezrati/open-calls/commits/main) doubles as a log: look for `Daily scan`.

**In progress:** a separate checker that revisits calls already on the board. It keeps page history in MongoDB, detects changes, and has an LLM extract the deadline and fee with a quote that plain code then verifies against the page. Its first full run found two deadlines that had been extended.

## Built with

Plain HTML, CSS and JavaScript with no framework or build step, on Vercel serverless functions, with Google sign-in and Vercel Blob storage.

| Path | Role |
|---|---|
| `index.html`, `app.js` | The page: list, filters, sign-in, marks |
| `data/calls.json` | The calls, updated by the daily scan |
| `api/calls.js` | Serves the list (public) |
| `api/marks.js` | Saved and submitted marks, topics. Verifies the Google token on every request |
| `api/config.js` | Gives the page the Google client ID |
| `lib/auth.js` | Google ID token verification, with an optional allow list |

<details>
<summary><b>Setup and data format</b></summary>

### Environment variables

Set in Vercel → Project → Settings → Environment Variables.

| Name | Value |
|---|---|
| `GOOGLE_CLIENT_ID` | OAuth client ID from Google Cloud (Web application) |
| `BLOB_READ_WRITE_TOKEN` | Added automatically when you connect a Blob store |
| `ALLOWED_EMAILS` | Optional, comma-separated. When set, only these accounts can sign in |

### A call in `data/calls.json`

| Field | Values |
|---|---|
| `id` | Unique and permanent: users' marks point to it |
| `title`, `org`, `url`, `place`, `desc`, `tags[]` | Text |
| `deadline` | `YYYY-MM-DD` or `null` |
| `region` | `il`, `abroad`, `online` |
| `type` | `exhibition`, `residency`, `grant`, `prize`, `festival`, `publication`, `other` |
| `fee`, `feeNote` | `free`, `paid`, `unknown`, and a short note |
| `status`, `lastDeadline` | `open` or `recurring`, and when it last closed |
| `topics[]` | `photo`, `video`, `sound`, `painting`, `sculpture`, `newmedia`, `performance`, `public`, `social`, `text`, or `any` |
| `verified` | `true` only if confirmed on the organizer's page |
| `addedAt` | `YYYY-MM-DD` |

</details>

---

Built by [Yuval Ezrati](https://yuval-ezrati.vercel.app/)
