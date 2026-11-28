# Running Scriptly.ai on your own computer (Ubuntu)

This guide takes a fresh Ubuntu 22.04/24.04 machine to a running copy of Scriptly.ai at http://localhost:3000. Every
command is meant to be copied into a terminal (open one with **Ctrl+Alt+T**).

You don't need any production credentials. Without them, the app runs in development mode with these fallbacks:

| Service | Without credentials, locally |
| --- | --- |
| **SMTP** (email) | Verification and sign-in codes are printed in the terminal running `npm run dev`. Signup, login, password reset and email change all work. |
| **OpenAI** | Generation shows "AI generation is not configured" and refunds the credits. To try the editor and generation flow without a key, run the bundled mock model ([step 7](#7-optional-try-generation-without-an-openai-key)): it returns placeholder text, not real content. |
| **Razorpay** | The Billing page loads, but buying credits is disabled with a clear message. Grant yourself credits with `npm run credits:grant` instead. |
| **Cloudflare Turnstile** | No bot check is shown; signup and login work without it. |
| **Google OAuth** | The "Continue with Google" button is hidden. |

Only `MONGODB_URI`, `NEXTAUTH_URL` and `NEXTAUTH_SECRET` are required.

---

## 1. Prerequisites

| Tool | Version | Why |
| --- | --- | --- |
| Node.js | **22.x** (22.12 or newer) | The app and the test suite (Vitest 5 needs 22.12+). `.nvmrc` pins 22. |
| npm | 10+ (ships with Node 22) | Installs dependencies |
| Git | any recent | Gets the code |
| Docker Engine + Compose v2 | any recent | Runs MongoDB locally (or use MongoDB Atlas instead, see [step 4b](#4b-or-use-mongodb-atlas)) |

### Check what you already have

```bash
node -v
```

```bash
npm -v
```

```bash
docker --version && docker compose version
```

You want `v22.x.x` from the first command. If Node is missing or a different major version, install it with nvm:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

Close and reopen the terminal, then:

```bash
nvm install 22 && nvm use 22
```

If Docker is missing:

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-v2 git
```

```bash
sudo usermod -aG docker "$USER"
```

Log out and back in (or reboot) so the group change applies, then check that `docker ps` works without `sudo`.

## 2. Get the code

```bash
git clone https://github.com/Archi-shaw/Scriptly.ai.git ~/Scriptly.ai
```

```bash
cd ~/Scriptly.ai
```

If you already have a copy, `cd` into it and run `git pull` instead.

## 3. Install dependencies

```bash
npm ci
```

`npm ci` installs exactly what `package-lock.json` lists. It takes a minute or two and should end with
`found 0 vulnerabilities`.

## 4a. Start MongoDB with Docker

```bash
docker compose up -d
```

This starts MongoDB 8 on `127.0.0.1:27017` as a single-node replica set (so credit operations use transactions, like
Atlas does), with data kept in a Docker volume. Wait until it reports **healthy**:

```bash
docker compose ps
```

The first start downloads the `mongo:8.0` image (a few hundred MB). The database only listens on `127.0.0.1`.

## 4b. Or use MongoDB Atlas

If you'd rather not run Docker, create a free cluster at https://cloud.mongodb.com, add a database user, add your IP
under *Network Access*, and copy the connection string. Use a database name **just for development**, such as
`scriptly_dev`. Never point your local copy at the production database.

## 5. Create `.env.local`

```bash
cp .env.example .env.local
```

Generate a session secret:

```bash
openssl rand -base64 32
```

Open the file (`nano .env.local`, or your editor) and set these three lines, pasting the generated value as the secret:

```bash
MONGODB_URI=mongodb://127.0.0.1:27017/scriptly?replicaSet=rs0
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=<paste the value from openssl here>
```

(For Atlas, use your `mongodb+srv://…/scriptly_dev?retryWrites=true&w=majority` string instead.)

Leave everything else empty or as it is. `.env.local` is git-ignored, so it is never committed.

### What each variable does

| Variable | Needed locally? | Meaning |
| --- | --- | --- |
| `MONGODB_URI` | **Yes** | Where data is stored. |
| `NEXTAUTH_URL` | **Yes** | The address you open the app at. Keep `http://localhost:3000`. |
| `NEXTAUTH_SECRET` | **Yes** | Encrypts sessions and hashes one-time codes. Any long random value; changing it signs you out. |
| `OPENAI_API_KEY` | No | Real content generation. Use a development key with a low spending limit. |
| `OPENAI_MODEL`, `OPENAI_REASONING_EFFORT` | No | Defaults `gpt-6-luna` and `none`. |
| `OPENAI_BASE_URL` | No | Points the app at another OpenAI-compatible server (used for the mock in step 7). |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` | No | Real email. Leave `SMTP_HOST` empty to get codes in the terminal. |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET` | No | Purchases. Only ever use `rzp_test_…` keys locally. Webhooks can't reach localhost. |
| `TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY` | No | Bot check. Set both or neither. |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | No | Google sign-in. Needs `http://localhost:3000/api/auth/callback/google` as a redirect URI on your OAuth client. |
| `SIGNUP_BONUS_CREDITS` | No | Free credits for new accounts (default 25). |
| `NEXT_PUBLIC_SUPPORT_EMAIL` | No | Support address shown in the footer and legal pages. |

[DEPLOYMENT.md §1](DEPLOYMENT.md#1-environment-variables) documents every variable in full.

## 6. Prepare the database and start the app

Create indexes and the default credit packages (safe to run again at any time):

```bash
npm run db:seed
```

It prints `Connected to "scriptly"`, a line per collection, and `Done.`

Start the development server:

```bash
npm run dev
```

Open **http://localhost:3000**. To create an account, go to **Sign up**. The 6-digit code is printed in the terminal
running `npm run dev`, in a block that starts with `[dev email] SMTP not configured`. Logging in also asks for a code,
which appears in the same place.

Need more credits to try things out?

```bash
npm run credits:grant -- you@example.com 200 "Local testing"
```

## 7. Optional: try generation without an OpenAI key

The repository includes the small OpenAI-compatible mock server the end-to-end tests use. It returns placeholder text,
which is useful for working on the UI, credits and history without spending money.

In a **second** terminal, in the project folder:

```bash
npm run mock:openai
```

Then add these lines to `.env.local` and restart `npm run dev` (Ctrl+C, then `npm run dev` again):

```bash
OPENAI_API_KEY=test-openai-key
OPENAI_BASE_URL=http://127.0.0.1:4107/v1
OPENAI_MODEL=mock-model
```

Remove the three lines again when you add a real `OPENAI_API_KEY`.

## 8. Stop and restart

| To… | Do this |
| --- | --- |
| Stop the app | Press **Ctrl+C** in the terminal running `npm run dev` |
| Stop MongoDB | `docker compose down` (your data is kept) |
| Start again later | `cd ~/Scriptly.ai`, then `docker compose up -d`, then `npm run dev` |
| Wipe local data completely | `docker compose down -v` (deletes the volume and every account and document in it) |
| Update the code | `git pull && npm ci && npm run db:seed` |

## 9. Run the checks

```bash
npm run lint
```

```bash
npm run typecheck
```

Unit tests only (no database needed):

```bash
npm test
```

Unit **and** integration tests. They need a database whose name contains `test`, which they wipe:

```bash
TEST_MONGODB_URI="mongodb://127.0.0.1:27017/scriptly_test?replicaSet=rs0" npm test
```

Production build:

```bash
npm run build
```

End-to-end tests: they start the production build with a mock OpenAI server and a local SMTP sink, against a database
whose name contains `e2e`, which they drop. Stop `npm run dev` first. Run `npm run build` again after changing code,
because the runner reuses an existing build.

```bash
E2E_MONGODB_URI="mongodb://127.0.0.1:27017/scriptly_e2e?replicaSet=rs0" npm run test:e2e
```

Run the production build locally the way the host runs it:

```bash
npm run build && npm start
```

Never point `TEST_MONGODB_URI` or `E2E_MONGODB_URI` at a database with data you want to keep.

## 10. Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `We're having trouble reaching the database` or `MongooseServerSelectionError` | MongoDB isn't running. Run `docker compose ps`; if it isn't *healthy*, `docker compose up -d` and check `docker compose logs mongo`. |
| `Server selection timed out` with `replicaSet=rs0` | The replica set hasn't been initiated yet. Wait for the container to report *healthy* (up to a minute on first start). |
| `Bind for 127.0.0.1:27017 failed: port is already allocated` | Another MongoDB is using the port, often the system service. Run `sudo systemctl stop mongod` (and `sudo systemctl disable mongod` to keep it off), or use that server instead by removing `?replicaSet=rs0` from `MONGODB_URI`. |
| `Port 3000 is in use` | Another process holds the port. Find it with `sudo lsof -i :3000`, or run on another port: `npm run dev -- -p 3001` and set `NEXTAUTH_URL=http://localhost:3001`. |
| `The service is not configured yet` | `MONGODB_URI` is empty or `.env.local` is missing. The file must be named exactly `.env.local`, in the project root. |
| `NEXTAUTH_SECRET is not configured` | Set it in `.env.local` and restart `npm run dev`. |
| Signed out after every restart, or "session expired" | `NEXTAUTH_SECRET` changed, or `NEXTAUTH_URL` doesn't match the address in your browser bar (`localhost` vs `127.0.0.1` counts as different). |
| No verification code anywhere | With `SMTP_HOST` empty, the code is in the `npm run dev` terminal, not the browser. With `SMTP_HOST` set, it was sent by email (check spam). |
| "Too many codes" or "Too many requests" | The per-address and per-IP limits apply locally too. Wait for the stated time, or use another address. |
| `AI generation is not configured on this server yet` | No `OPENAI_API_KEY`. Add one, or use the mock server (step 7). |
| `npm ci` fails with `EBADENGINE` or odd syntax errors | You're on the wrong Node version. Run `nvm use 22` (or install it as in step 1). |
| `npm ci` fails with `ERESOLVE` or a corrupt cache | `npm cache verify`, then `rm -rf node_modules` and `npm ci` again. |
| `Port 3107 is already in use` during `test:e2e` | A previous E2E run is still running. `pkill -f "next start -p 3107"` and retry. |
| Pages look unstyled or stale after switching branches | Stop the server, `rm -rf .next`, and start it again. |
| `permission denied while trying to connect to the Docker daemon` | You're not in the `docker` group yet. Run the `usermod` command from step 1 and log out and back in. |
