# WarGameBot

A study in browser automation: two headless Firefox instances, driven with Selenium, play a match against each other in a browser game on their own.

**Status: study, not maintained.** I wrote it in 2023 to see how far Selenium could go on a real interface: waits, dynamic buttons, two processes that have to agree on the same match. It automates a game, so it violates that game's terms of service: it is published as an experiment, not as a tool to use.

## What it does

- Opens two headless Firefox instances and logs each one into a different account.
- Creates a match with the first bot, joins it with the second.
- Coordinates the two processes over a TCP socket on `localhost`.
- Drives the match to the end, waiting for each screen to be ready before clicking.
- Restarts the run when something gets stuck, up to a bounded number of retries.

## How it works

`main.py` starts `BotManager`, which reads the account list and builds one `Bot` per account. Each `Bot` owns a WebDriver and knows how to log in, create a match and finish it. The first bot also opens a socket server on port 9099; the others connect to it, so the two instances can tell each other when the match exists and when to join.

Waits are explicit: every click waits for the element to exist and to be enabled, and a click that keeps failing raises `tooManyRetriesException`, which aborts the run and lets the manager start again instead of hanging forever.

## Setup

```bash
pip install -r requirements.txt
python main.py
```

Requires Firefox and geckodriver. `accounts.json` is a placeholder: put two test accounts there, and never commit real credentials.

## Note

This repository exists as a study of UI automation. Automating a game breaks its rules, so don't run it on an account you care about.
