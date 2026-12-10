# Deploy backend changes to Vercel

This guide covers deploying the backend from a local checkout to your own Vercel project. A CLI deployment uploads the current working tree directly; it does not push commits to GitHub. For project creation, environment variables, and hosting boundaries, see [the backend README](README.md#optional-vercel-deployment).

## Before the first deployment

1. Install a supported Node.js release and use the official Vercel CLI through `npx`:

   ```sh
   npx vercel@latest --version
   ```

2. From the repository root, sign in and link this checkout to your own Vercel project:

   ```sh
   npx vercel@latest login
   npx vercel@latest link
   ```

   Select the correct Vercel account/team and project. The resulting `.vercel/` directory is local project metadata and must stay ignored. Do not link or deploy to another person's project.

3. Configure the required environment variables for **Production** in your Vercel project's Settings → Environment Variables. Use Vercel's private value input; never put values in command arguments, source files, chat, or logs.

   - `FANTASY_FEED_TOKEN`: a fresh 32–256 character URL-safe bearer token.
   - `FANTASY_LEAGUES_JSON`: the JSON array of your league settings.
   - `ESPN_S2` and `SWID`: only when using a private ESPN league.

   Do not add account credentials to Preview unless you deliberately trust every source that can create a Preview deployment. The renderer needs only the feed token, not provider cookies.

4. For Sleeper, prepare the public player catalog from the repository root:

   ```sh
   python3 tools/cache_sleeper_players.py
   ```

   This writes ignored `runtime-data/sleeper-players.json`. The Vercel function configuration includes `runtime-data/**` in the function bundle. Refresh the catalog at most once daily as directed by the script. It contains public player metadata, not league settings or credentials.

## Deploy an update

From the repository root, review what will be included and run the offline checks first:

```sh
git status --short
python3 tools/verify.py
```

Confirm that the diff contains only intended changes and that private files, local environment files, build output, and account data are not included. The deployment uses the current local checkout, including intended uncommitted changes; it is not limited to the last Git commit.

For Sleeper, refresh or confirm the daily catalog is available, then deploy to Production:

```sh
python3 tools/cache_sleeper_players.py
npx vercel@latest deploy --prod
```

Answer any CLI prompts only after confirming the linked account and project. The root `pyproject.toml` selects `api.scores:handler`; keep it in the deployment. Do not use `--env` with secret values. If environment variables were changed in Vercel, a new deployment is needed for the function to receive them.

The CLI upload and a GitHub push are separate operations. If you also want the source on your fork, review the exact Git diff and commit/push only the intended source and documentation. Do not commit `.private/`, `.env*`, `.vercel/`, or `runtime-data/*.json`. A Git-connected Vercel deployment does not automatically receive the Git-ignored Sleeper catalog; use a deliberate catalog preparation process before relying on that route.

## Verify the deployment

Use the production URL shown by the CLI and the local private config created by the setup wizard:

```sh
python3 tools/check_feed.py --endpoint https://YOUR-PRODUCTION-DOMAIN/api/scores
```

The checker reads the bearer token from `.private/config.json` and prints only the number of matchups and starter rows. It does not print the token or account details. Confirm privately that the returned matchup, week, teams, actual totals, and starting players match your provider.

Also confirm that an unauthenticated request is rejected (HTTP 401) and that an authenticated response has `Cache-Control: private, no-store`. Never paste an authenticated request, token, private response, or deployment logs containing account data into a public issue or chat. Configure the TV with the production `/api/scores` URL and its feed token through the TV's private setup screen.

## Notes

- Vercel hosts the feed only. The Android overlay service must still be started on the Android playback device; a Samsung renderer or other local companion must still run where documented.
- Keep Vercel Deployment Protection configured deliberately. Do not disable account-wide or Preview protection just to make a TV request work. Production aliases may be reachable while the authenticated feed still rejects requests without its bearer token.
- The Vercel CLI may need a recent Node.js runtime. If the machine's system Node is too old, install a supported Node release using its official distribution rather than changing project dependencies solely for deployment.
