# home-unit-x – Quiz

A live team quiz hosted on the server. Teams join from their phones, you control the questions from your laptop, answers are corrected (mostly) automatically, and you decide when to show the results.

The app's code lives in its own repo, **quiz-app**, cloned next to this one on the server (`~/quiz-app`). This repo only has the `quiz` service in `docker-compose.yml` and this guide.

- [How it works](#how-it-works)
- [First-time setup](#first-time-setup)
- [Quiz night checklist](#quiz-night-checklist)
- [Running a quiz](#running-a-quiz)
- [Creating a quiz](#creating-a-quiz)
- [Game rules in detail](#game-rules-in-detail)
- [Tailscale Funnel](#tailscale-funnel)
- [Security](#security)
- [Updating the app](#updating-the-app)
- [Troubleshooting](#troubleshooting)
- [Developing on the Mac](#developing-on-the-mac)

---

## How it works

```mermaid
flowchart LR
    subgraph Internet
        Phones["Players' phones<br/>(no Tailscale needed)"]
    end
    Relay(["Tailscale Funnel relay<br/>https://home-unit-x.&lt;tailnet&gt;.ts.net"])

    subgraph Server["home-unit-x"]
        TSD["tailscaled<br/>(HTTPS certificate)"]
        subgraph Quiz["quiz container"]
            P["Player app :8083"]
            H["Host app :8084"]
            State[("/data<br/>state.json · results/")]
        end
        Quizzes[("~/quiz-app/quizzes<br/>read-only")]
    end

    Mac["Your laptop<br/>(home Wi-Fi or Tailscale)"]

    Phones -->|HTTPS| Relay -->|encrypted tunnel| TSD --> P
    Mac --> H
    P --- State
    H --- State
    Quiz -->|reads| Quizzes
```

| Part | Port | Who reaches it |
|---|---|---|
| **Player app** | 8083 | Everyone with the link, while Funnel is on. On the home Wi-Fi also `http://home-unit-x.local:8083` |
| **Host app** | 8084 | Only you: home network or Tailscale. **Never funnel this port** |
| **Quiz files** | – | `~/quiz-app/quizzes/<quiz-name>/quiz.yaml` + images, in the quiz-app repo (updated with `git pull`) |
| **Game state** | – | `/opt/home-unit-x/config/quiz/state.json`, saved continuously; survives restarts |
| **Results archive** | – | `/opt/home-unit-x/config/quiz/results/`, one `.json` + `.csv` per closed quiz |

**Answers stay secret from the phones.** Players' phones only ever receive the current question without its answer. The quiz files are not reachable from the player app, and images get anonymous URLs (`/img/<id>/3/q`), so file names can't give answers away. An image is only available to players once its question has been shown.

**But the repo is public.** Quizzes are committed to the quiz-app repo, which is public on GitHub, so anyone who finds the repo can read the answers (and see the images). That's an accepted trade-off for convenience. If it ever matters, make the repo private (the server then needs a deploy key to `git pull`).

**The host page needs no password** because it's on a port that only you can reach. Funnel only forwards port 8083.

---

## First-time setup

On the server (`ssh home-unit-x`):

1. **Get the code** next to this repo. The quizzes come with it, in `~/quiz-app/quizzes/`:
   ```bash
   cd ~ && git clone <quiz-app-repo-url> quiz-app
   ```
2. **Create the state folder** (or re-run `scripts/setup-ubuntu.sh`, which creates it):
   ```bash
   sudo mkdir -p /opt/home-unit-x/config/quiz && sudo chown $USER:$USER /opt/home-unit-x/config/quiz
   ```
3. **Optional, to have something to test with:** copy `examples/example-quiz` into `quizzes/` on the Mac, then commit and push it.
4. **Enable Funnel once** in the Tailscale admin console (login.tailscale.com):
   - **DNS** → make sure **MagicDNS** and **HTTPS Certificates** are enabled.
   - The first time you run `sudo tailscale funnel 8083`, the CLI prints a link to grant the server the Funnel permission (it adds a `funnel` node attribute to your tailnet policy). Open it and approve.
   - Optional: under **DNS**, rename your tailnet to something neutral; the name is part of the public URL.
5. **Find the public address**: run `sudo tailscale funnel 8083` once; it prints `Available on the internet: https://home-unit-x.<tailnet>.ts.net/`. Stop it with `Ctrl+C`.
6. **Add it to `.env`** in `~/home-unit-x`, so the host page can show a QR code:
   ```
   QUIZ_PUBLIC_URL=https://home-unit-x.<tailnet>.ts.net
   ```
7. **Build and start**:
   ```bash
   cd ~/home-unit-x && docker compose --profile quiz up -d --build
   ```
8. **Test**: open `http://home-unit-x:8084` (host) on the Mac and `http://home-unit-x.local:8083` (player) on the phone on Wi-Fi.

The container can keep running all the time. It uses about 50 MB of RAM and nothing is public until you turn Funnel on.

---

## Quiz night checklist

**Before (5 minutes):**

1. Get the latest quizzes: `cd ~/quiz-app && git pull` (see [Creating a quiz](#creating-a-quiz)).
2. Make sure the container runs: `docker compose --profile quiz up -d`.
3. Turn on Funnel in an SSH window and leave it open:
   ```bash
   sudo tailscale funnel 8083
   ```
4. Open the host page `http://home-unit-x:8084` → **Open** your quiz. The lobby shows a QR code and the link.
5. Test the link on your own phone **with Wi-Fi turned off** (mobile data), so you know it works from outside.

**During:** see [Running a quiz](#running-a-quiz).

**After:**

1. **Close quiz** on the host page (results are archived automatically).
2. Stop Funnel: `Ctrl+C` in the SSH window. Check with `tailscale funnel status` that nothing is listed.

---

## Running a quiz

### Host page

| Step | What you do | What players see |
|---|---|---|
| **1. Choose** | The start page lists every quiz in `quiz-app/quizzes`. Broken quizzes show what's wrong. **Open** one | "No quiz right now" until you open one |
| **2. Lobby** | Show the QR code/link. Teams appear in the list as they join. ✕ removes a team | Enter a team name → "You're in! Waiting for the quiz to start…" |
| **3. Start** | **Start quiz**: every team in the lobby is included | Question 1 appears |
| **4. Questions** | **Next →** / **← Previous**, the dropdown, or the arrow keys. The panel shows who has answered (`answered`, or `1/2` parts). The correct answer is shown on your screen | The current question. Answers save automatically |
| **5. Finish** | **Finish quiz** on the last question (or **Finish quiz early**) | "That's it! The host is correcting the answers" |
| **6. Correct** | **Correction** tab: tick **Only show answers that need checking**, then **✓ Pass** / **✗ Fail**. **↺** returns to the automatic result | – |
| **7. Share** | **Scoreboard** tab, then **Share results with players** (and **Hide** again if needed) | Ranking with points per question; their own team highlighted |
| **8. Close** | **Download CSV** if you want, then **Close quiz** | Back to "No quiz right now" |

- **Late teams**: someone who joins after the start shows up with **wants to join**. Click **Let in** and they get the current question.
- **Correct during the quiz**: the **Correction** and **Scoreboard** tabs are available while the quiz runs too, for the questions shown so far.
- **Back to questions** in the finished view reopens the quiz (e.g. if you pressed Finish too early). Sharing is turned off when you do.
- **The host page can be reloaded or opened on another device** at any time; everything is stored on the server.

### Player page

- The page updates by itself; players never need to reload.
- **Choice parts**: tap an alternative; tap it again to clear it. **Written parts**: type, and it saves after a short pause ("Saved ✓").
- The team is remembered on that phone: a reload, a locked screen or a lost connection brings them straight back with their answers.
- A yellow bar shows when the connection is lost; it reconnects automatically.

---

## Creating a quiz

### Folder layout

```
quiz-app/quizzes/
└── christmas-2026/          ← folder name = quiz id (letters, numbers, - _ . and spaces)
    ├── quiz.yaml            ← or quiz.yml / quiz.json
    └── images/              ← any name and sub-folders work
        ├── q1.jpg
        └── santa.png
```

**Workflow:**

1. On the Mac, create the folder in `quiz-app/quizzes/` and write `quiz.yaml` (VS Code is best).
2. Optional: try it locally with `npm run dev` in quiz-app (host page `http://localhost:8084`).
3. Commit and push: `git add quizzes && git commit -m "quiz: christmas-2026" && git push`.
4. On the server: `cd ~/quiz-app && git pull`.
5. Press **Refresh list** on the host page. New or changed quizzes need no rebuild or restart, because the folder is mounted straight into the container.

The quiz is read when you press **Open**, so changing the file during a game has no effect on that game.

### Two ways to write a question

**Short form**, for questions with a single answer field:

```yaml
- title: Geography
  text: What is the capital of Sweden?
  type: choice
  options: [Oslo, Stockholm, Helsinki]
  answer: Stockholm
```

**Long form**, for questions with one or more sub-questions (parts), each with its own type. Parts are shown as a), b), c)…

```yaml
- title: Night sky
  text: Look at the picture.          # optional intro for the whole question
  image: images/stars.jpg
  parts:
    - text: How many stars are there?
      type: choice
      options: [6, 7, 8]
      answer: 7
    - text: Name a winter constellation
      type: text                      # no answer → you correct it with Pass/Fail
```

### Questions you read out loud (bonus questions)

`hostNote` is text that **only you see** on the host page, in a yellow "Only for you" box. Players only see `text` and the answer field. Use it for questions you read out loud, so the phones just say "Bonus":

```yaml
- title: "Del 2 – Låt 1"
  parts:
    - { text: Artist, answer: George Michael }
    - { text: Låt, answer: Freedom }
    - text: Bonus                     # what players see
      hostNote: Vilken jullåt är artisten även känd för?   # only on the host page
      answer: Last Christmas
```

With several bonus fields, give each a short label players can tell apart, e.g. `text: "Bonus 2: Vilket djur?"`. `hostNote` also works on a short-form question and on a whole question in the long form. It's handy for notes to yourself too, e.g. "accept the artists in any order".

### Themes

Set `theme` at the top of the file to change the look of both the player and host pages while the quiz is open:

```yaml
title: Nyårs Quiz
theme: new-year
```

| Theme | Look |
|---|---|
| `new-year` | Midnight blue, champagne gold and slow fireworks in the background (no animation if the phone has "reduce motion" on) |

Without `theme` the default light look is used. A misspelled theme is reported on the host page, with the list of available ones.

**Adding a theme**: create `quiz-app/public/shared/themes/<name>.css` with rules starting with `[data-theme='<name>']`. Overriding the colour variables (`--bg`, `--card`, `--text`, `--accent`, …) on `:root[data-theme='<name>']` gets you most of the way; see `new-year.css`. Then rebuild the container ([Updating the app](#updating-the-app)).

### Complete example

```yaml
title: Christmas Quiz 2026            # shown to players and on the host page
description: Ten rounds of festive fun # optional, only on the host page

questions:
  - title: Warm-up
    text: Which reindeer has a red nose?
    type: choice
    options: [Dasher, Rudolph, Comet]
    answer: Rudolph

  - title: Picture round
    text: Which city is this?
    image: images/city.jpg
    type: text
    answer: [Gothenburg, Göteborg]    # any of these counts as correct
    points: 2

  - title: Music
    parts:
      - text: "Who sang \"Last Christmas\"?"
        type: text
        answer: Wham!
      - text: Which year was it released?
        type: choice
        options: [1982, 1984, 1986]
        answer: 1984
      - text: Hum the chorus to the host
        type: text
        points: 0.5
```

The example quiz in `quiz-app/examples/example-quiz/` shows every type with images.

### Field reference

**Top level**

| Field | Required | Description |
|---|---|---|
| `title` | no | Quiz name. Defaults to the folder name |
| `description` | no | Short note on the host's quiz list |
| `theme` | no | Look of the pages, e.g. `new-year` (see [Themes](#themes)) |
| `questions` | **yes** | List of questions, in order |

**Question**

| Field | Required | Description |
|---|---|---|
| `title` | no | Heading, e.g. "Music". Defaults to "Question 3" |
| `text` | no | The question text (short form) or an intro for all parts (long form) |
| `hostNote` | no | Text only you see on the host page, e.g. a question to read out loud |
| `image` | no | Path relative to the quiz folder, e.g. `images/q1.jpg` |
| `parts` | no | List of parts (long form). Leave it out to use the short form, where `type`, `options`, `answer` and `points` go directly on the question |

**Part** (or a short-form question)

| Field | Required | Description |
|---|---|---|
| `type` | no | `choice` (buttons) or `text` (writing field). Default `text` |
| `text` | no | The sub-question, shown to players (e.g. `Bonus`) |
| `hostNote` | no | Text only you see, e.g. the full bonus question you read out loud |
| `image` | no | An image for just this part |
| `options` | for `choice` | At least 2 unique alternatives. Numbers are fine |
| `answer` | no | `choice`: must match one of the options exactly. `text`: one answer or a list of accepted answers |
| `points` | no | Points for a correct answer. Default `1`. Decimals (`0.5`) and `0` work |

### How answers are corrected

| Part | Player's answer | Result |
|---|---|---|
| `choice` with `answer` | the right alternative | ✓ automatically |
| `choice` with `answer` | another alternative, or none | ✗ automatically |
| `choice` without `answer` | anything | **check** (you decide) |
| `text` with `answer` | matches one of the accepted answers* | ✓ automatically |
| `text` with `answer` | something else | **check** (maybe a spelling variant) |
| `text` without `answer` | anything | **check** |
| any `text` | empty | ✗ automatically |

\* Ignoring upper/lower case, punctuation, apostrophes and extra spaces. "  abba! " matches "ABBA", "Dont stop me now" matches "Don’t Stop Me Now", and "2010 - 2013" matches "2010–2013". Letters are compared as they are, so "Göteborg" does **not** match "Goteborg": list both if you want to accept both.

You can override any result with **Pass** / **Fail**, including automatic ones.

### Images

- Formats: `.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`, `.avif`.
- Images are automatically scaled down to at most 1600 px and converted to WebP for players, and location data (EXIF/GPS) is removed. GIFs are sent as-is, so animations keep working. Your original files are never changed.
- File names are never shown to players, so `images/eiffel-tower.jpg` doesn't give the answer away.
- A missing image is reported on the host page before you can open the quiz.

### YAML tips

- **Indentation matters** and must be spaces, not tabs. Parts are indented under `parts:`.
- **Put text in quotes** if it contains `: ` or `#`, or starts with a special character (`[`, `{`, `*`, `&`, `!`, `@`, `` ` ``, `"`, `'`). Inside double quotes, write `\"` for a quote. Single quotes are also fine: `'Who sang "Last Christmas"?'`.
- `options: [a, b, c]` on one line and a list with `- a` on separate lines mean the same.
- **Checking your quiz**: problems are listed under the quiz on the host page (every problem at once, e.g. `Question 4, part 2: answer "1985" is not one of the options`). Fix and press **Refresh list**.
- Prefer JSON? `quiz.json` with the same structure works too.

---

## Game rules in detail

| Situation | What happens |
|---|---|
| **Joining** | Possible in the lobby and while the quiz runs. Team names must be unique (case doesn't matter), max 30 characters, max 100 teams |
| **Late joiners** | Wait for **Let in**. They can then answer the current question and any question you go back to |
| **One phone per team** | A team is tied to the phone that created it. A second phone can't join the same team name |
| **Moving on** | The new question appears immediately, answered or not. The previous question closes |
| **Going back** | The question opens again, with the team's earlier answers filled in, and they can change them |
| **Last-second typing** | A written answer that's being saved just as you press Next still counts (3 second grace period) |
| **Removing a team** | ✕ removes it and its answers. Their phone returns to the join page |
| **Server or container restart** | State is saved continuously; the quiz continues where it was and phones reconnect by themselves |
| **Finish** | Answers are locked. **Back to questions** reopens them |
| **Close** | Results are archived to `/opt/home-unit-x/config/quiz/results/<date>_<quiz>.json` and `.csv`, then everything is cleared. Closing from the lobby archives nothing |
| **Ranking** | Teams with the same total share a place (1, 2, 2, 4) |

The **CSV** uses semicolons, so Excel with Swedish settings opens it straight away; Numbers handles it too. It has one column per question with that question's points, plus the total.

---

## Tailscale Funnel

### What it does

Funnel makes **one local port** on the server reachable from the whole internet at `https://home-unit-x.<tailnet>.ts.net`, without opening any port in the router.

1. The public name points to Tailscale's relay servers, not your home IP.
2. A phone connects with HTTPS. The relay can't read the traffic; it only sees which name it's for and passes the encrypted stream on.
3. `tailscaled` on the server keeps an **outgoing** connection to Tailscale, so no router ports are needed and players never see your home IP.
4. `tailscaled` decrypts the traffic with an automatic Let's Encrypt certificate and forwards it to `http://127.0.0.1:8083`.

Everything else on the server (Jellyfin, SSH, Samba, the host page on 8084) stays exactly as private as before.

### Commands

| Command | Effect |
|---|---|
| `sudo tailscale funnel 8083` | Public while the command runs; `Ctrl+C` stops it. **Recommended for quiz nights** |
| `sudo tailscale funnel --bg 8083` | Public in the background, and stays on after a reboot |
| `tailscale funnel status` | Shows what's public right now |
| `sudo tailscale funnel reset` | Turns everything off (needed after `--bg`) |
| `tailscale serve status` | Shows tailnet-only shares (separate from Funnel) |

`tailscale serve` shares something **inside** your tailnet; `tailscale funnel` shares it with **the internet**.

### Limits and things to know

- Funnel can only listen publicly on 443, 8443 or 10000, and only for HTTPS. The commands above use 443, so the URL has no port number.
- Tailscale applies bandwidth limits it doesn't publish. Plenty for a quiz; don't stream Jellyfin through it.
- WebSockets (the live connection the quiz uses) work through Funnel.
- **The address can be discovered.** Every HTTPS certificate is published in public "certificate transparency" logs, so bots learn your `.ts.net` name and may probe it while Funnel is on. Another reason to only run it during the quiz.
- It's free on Tailscale's personal plan.

---

## Security

- **Exposure**: only port 8083 (player app), only while Funnel runs. The host app on 8084 is never exposed.
- **Isolation**: the app runs in its own container as your normal user (not root), reads quizzes read-only, and can only write to `/opt/home-unit-x/config/quiz`.
- **What a visitor can do**: join as a team and answer the current question. They can't see answers, upcoming questions or images, other teams' answers (until you share the totals), or any host control.
- **Abuse limits**: messages limited to 8 KB, team names to 30 characters, answers to 500 characters, max 100 teams, about 10 actions per second per phone. Unwanted teams can be removed with ✕.
- **Browser hardening**: strict Content-Security-Policy (only the app's own scripts run), all text is inserted as plain text (a team called `<script>` is just a funny name).
- **Your home IP** is never revealed to players; they only talk to Tailscale's relay.

---

## Updating the app

```bash
cd ~/quiz-app && git pull
cd ~/home-unit-x && docker compose --profile quiz up -d --build
docker image prune   # optional: remove the old image
```

Don't update in the middle of a quiz. If you have to, the game continues after the restart (phones reconnect within a few seconds).

---

## Troubleshooting

| Problem | Check / fix |
|---|---|
| Host page doesn't load | `docker compose --profile quiz ps`; `docker compose logs -f quiz`. Away from home: is Tailscale on on the Mac? |
| My quiz isn't listed | Did you push on the Mac and `git pull` in `~/quiz-app` on the server? Is it at `quizzes/<name>/quiz.yaml`? Press **Refresh list**. Folder names starting with `.` are ignored |
| Quiz listed with red text | Fix the listed problems in the file, then **Refresh list** |
| Players get "can't connect" with the link | Is `sudo tailscale funnel 8083` running? `tailscale funnel status`. Test on mobile data, not Wi-Fi |
| Funnel says it's not enabled | Approve the link the CLI prints, and check MagicDNS + HTTPS Certificates in the admin console |
| No QR code in the lobby | Set `QUIZ_PUBLIC_URL` in `.env`, then `docker compose --profile quiz up -d` |
| Phone stuck on "Connection lost" | Usually a flaky network; it retries by itself. Reloading the page is safe, the team is remembered |
| Team lost on a phone | Private browsing or cleared site data forgets the team. Remove the old team and let them join again |
| Image doesn't show | Check spelling and case of the path (`Images/Q1.JPG` ≠ `images/q1.jpg` on Linux) |
| Permission denied in logs | `sudo chown -R $USER:$USER /opt/home-unit-x/config/quiz` |
| Start over completely | `docker compose stop quiz`, delete `/opt/home-unit-x/config/quiz/state.json`, start again |

---

## Developing on the Mac

In the quiz-app repo:

```bash
npm install
npm run dev    # players http://localhost:8083, host http://localhost:8084, uses examples/
npm test       # unit + end-to-end tests
```

`npm run dev` uses `quizzes/` as the quizzes folder and `.data/` for state, and restarts on code changes. Settings for the container (all have defaults):

| Variable | Default | Meaning |
|---|---|---|
| `QUIZ_DIR` | `/quizzes` | Folder with quiz folders |
| `DATA_DIR` | `/data` | State and results archive |
| `PLAYER_PORT` | `8083` | Player app |
| `HOST_PORT` | `8084` | Host app |
| `PUBLIC_URL` | empty | Link and QR code shown in the lobby |
