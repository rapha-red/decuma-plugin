---
name: decuma-setup
description: Set up a self-hosted Decuma (OpenDecuma) instance with Docker Compose end to end - machine check, deploy/setup.sh, health check, the one-time Einrichtungslink for the first account, the first Mandant, its master data (Steuernummer, Finanzamt, Besteuerungsart, Voranmeldungszeitraum) and the API-Schlüssel an agent works with - and repair or upgrade an existing install. Use when someone wants to install, reinstall, repair or upgrade Decuma on their own machine or server, or when a fresh instance has no account, no Mandant or no API-Schlüssel yet.
---

# Set up a self-hosted Decuma

Done when `curl -fsS <url>/health` answers `{"status":"ok"}`, the person has signed in to their account with the second factor on, the Mandant exists with `mandant.readiness` reporting nothing missing (or only what the person still has to find out), and the agent holds an API-Schlüssel the person created.

Read `operate-decuma` first (how to call, refusals, limits). Command reference: `../operate-decuma/references/befehle.md`. Source: `docs/self-hosting.md` of the open-decuma repository.

## Preconditions

- A Linux machine (or macOS, or Windows with WSL 2) with Docker and Compose 2.23 or later, `curl`, 3 GB of free memory and 6 GB of free disk. Nothing else; no account anywhere.
- The person's answers to the four questions (the defaults in brackets): way in (`lokal`: only this machine; `heimnetz`: the home network over plain http; `domain`: a domain behind an HTTPS reverse proxy the person runs), Zeitzone (`Europe/Berlin`), Belegablage (`ordner` on a Docker volume, or `s3`), SMTP (`skip`, or host, port, encryption, user, sender). Ask; do not choose for the person.
- The first account and the API-Schlüssel are created by the person, not by you (steps 4 and 6).

## 1. Check the machine

```sh
git clone https://github.com/rapha-red/open-decuma decuma && cd decuma
sh deploy/setup.sh --check
docker compose ls
```

`--check` changes nothing; each problem is one line starting with `FIX` that says what to do. Fix those (or tell the person) and run it again until every line is `ok` or `note`.

**One Compose project per name.** `compose.yaml` names the project `decuma`. If `docker compose ls` already lists a project `decuma` from another folder, a second install would take over its containers and its database volume. Then either work in that folder (it is the existing install: repair it, step 8), or give the new one its own name and port for every command of this skill:

```sh
export COMPOSE_PROJECT_NAME=decuma2
sh deploy/setup.sh --check --port 8081
```

The setup looks for the volume `decuma_db` whatever the project name, so under another name `--check` still reports "The database of an earlier install is here (Docker volume decuma_db)": that volume belongs to the other install. Every other line must be `ok`; then go on with step 2 (its first command does not run that check), with the same `COMPOSE_PROJECT_NAME` exported and `--port 8081` added to both setup commands. Its closing line names `decuma_db` and `decuma_ablage` too; the volumes of this install are `<project>_db` and `<project>_ablage`.

## 2. Install

With the person's answers, for example "only this machine, no SMTP":

```sh
sh deploy/setup.sh --ohne-start --ja --zugang lokal --smtp skip
```

This writes `.env` (readable only by the owner; it holds the database passwords and the key for stored secrets, `DECUMA_SECRET_KEY`) and starts nothing. On a machine that also does other work, limit the first build before starting it: `echo DECUMA_BUILD_JOBS=2 >> .env` (lines you add are kept). Then:

```sh
sh deploy/setup.sh --ja --zugang lokal --smtp skip
```

The first build compiles from source and takes 10 to 30 minutes; run it as a tracked background job and wait for it. It ends with "Decuma is running at <address>" or a line that says what failed (with `docker compose logs decuma --tail 50`). Tell the person to keep `.env` with the backups: without it the database cannot be opened.

## 3. Verify

```sh
curl -fsS http://127.0.0.1:8080/health          # {"status":"ok","time":"..."}
docker compose ps                                # db, decuma: running; migrate: exited (0)
```

Use the port given with `--port` if any. `installation.links` (public query) tells whether the install still waits for its first account: `"eingerichtet": false`.

```sh
docker compose exec decuma decuma installation.links --output json
```

## 4. The first account (the person)

The one-time Einrichtungslink creates the first account. Whoever has it can use it, so it must not land in your log: the setup prints it only to a terminal, and so does the command. Ask the person to run it in their own terminal in the install folder (the person runs this line, never you): `docker compose exec decuma decuma setup-link`. Then the person opens the link (it works once, for 10 minutes; running the command again makes a new one). The page creates the account (e-mail, password; no confirmation mail), then offers the second factor: the person should set it up now (an authenticator app); it is needed for every API-Schlüssel and every Freigabe. Then the page continues with the first Mandant (the next step).

Verify: `installation.links` now says `"eingerichtet": true`.

## 5. The first Mandant (the person)

The person creates the Mandant in the onboarding of the app (name, Mandantenart: `juristische_person`, `personengesellschaft` or `natuerliche_person`). An agent cannot do this step: `mandant.create` acts for an account, and an API-Schlüssel belongs to a Mandant that already exists.

## 6. The API-Schlüssel (the person)

As `operate-decuma` says: the second factor is on (step 4), then Konto > Automatisierung > Schnittstellen > Schlüssel, Freigabeklassen `ledger_write` (and `filing` only for `decuma-voranmeldung`), the person sets `DECUMA_API_KEY` in your environment as `operate-decuma` describes (you never type or see the key). Then pick how you call the instance (`operate-decuma`, "How to reach the instance"); on this install for example:

```sh
docker compose cp decuma:/usr/local/bin/decuma ./decuma     # the host binary, Linux on the same architecture
export DECUMA_URL=http://127.0.0.1:8080
test -n "$DECUMA_API_KEY" && echo "key is set"
./decuma mandant.get --output json
```

Confirm with the person that `anzeigename` is the Mandant meant.

## 7. Master data

Ask the person for the values; they come from the letters of the Finanzamt and the register, never from you. What the Voranmeldungszeitraum and the Besteuerungsart mean and which applies: `tax-domain-knowledge` (`kb/umsatzsteuer/`). If the person does not know what the Finanzamt set, `voranmeldungszeitraum.proposal` gives what the law says for the year from `steuer`: the tax of the previous year (converted to a full year when the activity began in it), or the expected tax of the year when the activity begins in it; the person gives that amount and decides.

Worked example (synthetic Muster GmbH, monthly, Soll, no Dauerfristverlängerung, Finanzamt in Nordrhein-Westfalen, from 1 January 2026):

```sh
./decuma master_data.set --steuernummer "<Steuernummer from the Finanzamt letter>" \
  --finanzamt "Finanzamt Musterstadt" --rationale "Stammdaten laut Schreiben des Finanzamts" --output json
./decuma master_data.set_from --rationale "Steuerliche Angaben laut Finanzamt" --output json --payload \
  '{"valid_from":"2026-01-01","besteuerungsart":"soll","voranmeldungszeitraum":"monat","kleinunternehmer":false,"dauerfristverlaengerung":false,"finanzamt_land":"NW","wirtschaftsjahr_beginn_monat":1}'
```

A boolean flag on the CLI only switches to true (`--kleinunternehmer` alone means true, `--kleinunternehmer false` is a usage error), so a false value goes in `--payload`. Allowed values of every field: the reference (`finanzamt_land` is a two-letter Land code).

Verify:

```sh
./decuma mandant.readiness --output json      # bereit: true, fehlend: []
./decuma master_data.valid --date 2026-01-01 --output json
./decuma frist.list --year 2026 --output json  # one Frist per period; feiertagspruefung "landesfeiertage"
```

`fehlend` lists each missing field with one sentence; ask the person for exactly that. The Organkreis question ("Gehört das Unternehmen zu einem Organkreis?", `organkreis.answer`) is the person's answer; it is a legal judgment (kb `legal/organschaft-umsatzsteuer.md`), never yours.

## 8. Repair and upgrade

- Repair: `sh deploy/setup.sh` again in the same folder (with the same `COMPOSE_PROJECT_NAME` if one was set). It keeps the answers as defaults, the passwords and the data.
- Upgrade: back up first (the person; `docs/self-hosting.md`, "Backups": the database and the Belegablage, at the same time), then `git pull && docker compose up -d --build`. Migrations run before the server starts; they only go forward.
- A forgotten password without SMTP: the person (never you) runs `docker compose exec decuma decuma reset-access <e-mail>` in their own terminal; the link is printed only there.

## Refusals and failures

| What | Do |
|---|---|
| `FIX` line from the setup | Do what it says; run the setup again. |
| Health check fails after the build | `docker compose logs decuma --tail 50`; a `DECUMA_PUBLIC_URL` with plain http on a public address is refused by the server: use `--zugang domain` with HTTPS. |
| `second_factor_required` on the key | The person sets up the second factor (Konto > Du > Sicherheit), then creates the key. |
| `not_allowed` "E-Mail-Adresse bestätigen" | Without SMTP an Einrichtungslink account counts as confirmed; with SMTP the person confirms the mail. |
| `validation` on `master_data.set_from` | `detail` names the field; check the allowed values in the reference. |
| `conflict` on `master_data.set_from` | A value from that date exists already: read `master_data.history` and ask the person whether it changes from another date. |

## Never

- Never run `setup-link` or `reset-access` where the output lands in your log, and never pass such a link on to anyone but the person.
- Never create the account, the Mandant or the API-Schlüssel yourself, and never ask for the person's password or a code.
- Never print, copy or commit `.env`; never run two installs under the same Compose project name; never `docker compose down -v` (it deletes the database and the Belege).
- Never enter a Steuernummer, Voranmeldungszeitraum or Besteuerungsart the person has not confirmed.
