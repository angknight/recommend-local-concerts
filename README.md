# Spotify Concert Recommender

Reads your recent Spotify listening, then ranks nearby concerts (Ticketmaster) by genre similarity —
including artists you don't already listen to.

## Setup

**Requirements:**
- **Python 3.11 or newer** (developed on 3.14). Check with `python3 --version`. macOS ships Python 3.9, which is
  too old: install a newer one from https://www.python.org/downloads/ or with `brew install python`, then open a
  new terminal and check again.
- A Spotify account. The Spotify account that owns the app needs Premium (Spotify's rule for dev-mode apps).
- A free Ticketmaster developer account (step 3).

### 1. Get the code and install

```
git clone https://github.com/angknight/recommend-local-concerts.git
cd recommend-local-concerts
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

`source .venv/bin/activate` only lasts for that terminal window. Your prompt shows `(.venv)` while it's active.
Run it again (from the project folder) every time you open a new terminal, or commands like `streamlit` and
`pytest` won't be found.

### 2. Get a Spotify Client ID and Secret

1. Log in at https://developer.spotify.com/dashboard and click **Create app**.
2. Enter any name and description. Under **Redirect URIs**, add `http://127.0.0.1:8501` exactly (no trailing
   slash; `localhost` is not allowed) and click **Add**. Under **APIs used**, tick **Web API**. Save.
3. Open the app, then **Settings**. Copy the **Client ID**, and click **View client secret** to copy the secret.
4. Dev-mode apps allow 5 users. To log in with an account other than the owner's, add it under **User Management**.

### 3. Get a Ticketmaster API key

1. Sign up at https://developer.ticketmaster.com.
2. Open **My Apps**, then your app, and copy the **Consumer Key**. The Consumer Secret isn't used.

### 4. Configure

```
cp .env.example .env
```

Fill in `.env`:

| Variable | Value |
| :-- | :-- |
| `SPOTIFY_CLIENT_ID` | Spotify Client ID |
| `SPOTIFY_CLIENT_SECRET` | Spotify Client Secret |
| `SPOTIFY_REDIRECT_URI` | `http://127.0.0.1:8501` (must match the dashboard exactly) |
| `TICKETMASTER_API_KEY` | Ticketmaster Consumer Key |

`.env` is git-ignored. Never commit it.

### 5. Run

Each time you want to run the app, open a terminal and run:

```
cd path/to/recommend-local-concerts
source .venv/bin/activate
streamlit run app.py --server.port 8501
```

Replace `path/to/recommend-local-concerts` with wherever the project folder is on your computer. The folder is
named `recommend-local-concerts` if you used `git clone`, or `recommend-local-concerts-main` if you downloaded the
ZIP from GitHub. Tip: type `cd ` (with a space), drag the folder from Finder into the terminal window, and press
Enter. If you type a path that contains spaces, put it in quotes.

To run the tests (optional), use `pytest` in place of the `streamlit` line. To stop the app, press **Ctrl+C** in
the terminal.

Open **http://127.0.0.1:8501**. Streamlit may open `localhost:8501` on its own; the app then shows a button to switch, because the Spotify login only works at the redirect address. The port must stay
8501 to match the redirect URI.

### 6. Use it

1. Click **Log in with Spotify** and approve access to your recently played tracks.
2. Enter a city name or a 5-digit US zip code. If you entered a city, optionally pick a state to tell cities with
   the same name apart (for example Portland, OR vs. Portland, ME); a zip code ignores the state. Set the radius,
   optionally choose how many concerts to show, and optionally tick **Include Only Concerts For New Artists I Have Not Listened To Recently**.
3. Click **Find Concerts**. Results are ranked by **Match %** against your recent listening. Concerts whose
   artist Ticketmaster has no genre for appear under **Concerts We Couldn't Match To Your Taste**, with no score.

## Deploying (Streamlit Community Cloud)

Hosting gives you a link to share, but Spotify still limits a dev-mode app to **5 accounts** (including yours).
Each person must be added under **User Management** in the Spotify dashboard, using the email on their Spotify
account. Anyone else can clone the repo and run their own copy with their own keys.

1. Have the code in a GitHub repo you own: the original owner uses this repo; anyone else forks it first
   (**Fork** on the repo's GitHub page). `.env` is git-ignored, so keys stay local.
2. Sign in at https://share.streamlit.io with GitHub and click **Create app**. Pick the repo, branch `main` and
   main file `app.py`. Under **Advanced settings**, choose Python 3.12 or newer.
3. Note the app's URL (for example `https://your-app.streamlit.app`).
4. In **Advanced settings → Secrets** (or later under the app's **Settings → Secrets**), paste:
   ```toml
   SPOTIFY_CLIENT_ID = "..."
   SPOTIFY_CLIENT_SECRET = "..."
   SPOTIFY_REDIRECT_URI = "https://your-app.streamlit.app"
   TICKETMASTER_API_KEY = "..."
   ```
5. In the Spotify dashboard, open your app's **Settings** and add the same URL under **Redirect URIs** (no trailing
   slash). Keep `http://127.0.0.1:8501` too if you still run it locally. Click **Save**.
6. Add your friends under **User Management**, then send them the link.

Other hosts that run a long-lived Python server (Render, Railway, Fly.io) also work: set the four values as
environment variables and run `streamlit run app.py --server.port $PORT --server.address 0.0.0.0`. Serverless hosts
such as Vercel don't support Streamlit.

### Troubleshooting

- **`zsh: command not found: streamlit` (or `pytest`):** the environment isn't active in this terminal. Run
  `source .venv/bin/activate` from the project folder. If that doesn't help, the install in step 1 failed; check
  `python3 --version` is 3.11 or newer, delete the `.venv` folder and repeat step 1.
- **`pip install` fails with "No matching distribution found" or "Requires-Python":** your Python is older than
  3.11. Install a newer one (see Requirements), delete `.venv` and repeat step 1.
- **"Missing environment variables" when the app opens:** `.env` doesn't exist in the project folder or a value
  is blank (step 4). When hosted, a value is missing from the app's Secrets.
- **"Spotify login couldn't be verified":** the login started at a different address than the one Spotify
  returns to (for example `localhost:8501` instead of `127.0.0.1:8501`), took longer than 10 minutes, or the
  browser blocked cookies. Open the exact `SPOTIFY_REDIRECT_URI` address and log in again.
- **"redirect_uri: Not matching configuration" on Spotify:** the URI in the dashboard doesn't match `.env`
  exactly, or you didn't click Save after adding it.
- **A friend gets an error after logging in to Spotify:** their account isn't listed under **User Management**,
  or the email you added doesn't match their Spotify account.
- **"Spotify login failed" and `CERTIFICATE_VERIFY_FAILED` in the terminal:** you're behind a corporate TLS proxy
  that re-signs HTTPS traffic with a private root CA, which Python doesn't trust. Export your organization's root
  CA certificate to a PEM file, append it to Python's default certificates, and point `REQUESTS_CA_BUNDLE` at the
  result (macOS example, substitute your CA's name):
  ```
  security find-certificate -a -p -c "YOUR ROOT CA NAME" /Library/Keychains/System.keychain > root-ca.pem
  cat "$(python -c 'import certifi; print(certifi.where())')" root-ca.pem > ca-bundle.pem
  REQUESTS_CA_BUNDLE=$PWD/ca-bundle.pem streamlit run app.py --server.port 8501
  ```
  Don't disable certificate verification.

## Known limitations

- Ticketmaster skews toward arenas, theaters and larger clubs; small local shows are often absent.
  Future work: SeatGeek or JamBase behind the same event-dict shape.
- Results are capped at the first 200 events in the ~90-day window (the docs state no max `size`; verify).
- Spotify returns empty `genres` for most artists (verified, incl. Beyoncé and Noah Kahan), so Spotify is used only for
  listening history. Genres for both your artists and the concerts come from Ticketmaster's coarse genre/subGenre tags,
  looked up by exact normalized artist name. Artists Ticketmaster doesn't tag are listed under "Concerts We Couldn't Match To Your Taste".
- Spotify's batch `/artists` endpoint was removed for new apps (Feb 2026); the app doesn't need it.
- Genre similarity is a heuristic content-based model, not trained ML; no labeled feedback data exists.
- Tokens live in the Streamlit session only. The OAuth `state` is kept in a 10-minute browser cookie (the redirect starts a new Streamlit session) and checked on return.
