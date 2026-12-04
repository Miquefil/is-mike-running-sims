# Is Mike running Monte Carlos?

Static site for GitHub Pages. Shows whether the server is busy, lets visitors request a slot (emailed to you), and lets you flip the status from the page itself.

## Setup (about 10 minutes)

1. **Create a public repo** (e.g. `is-mike-running-montecarlos`) and upload `index.html`, `status.json`, `README.md`.
2. **Enable Pages**: Settings → Pages → Deploy from branch → `main` / root.
3. **Email requests**: get a free access key at https://web3forms.com (enter your email, the key arrives there).
4. **Edit the CONFIG block** in `index.html`: your GitHub username, repo name, branch, and the Web3Forms key.
5. **Admin token**: GitHub → Settings → Developer settings → Fine-grained tokens → new token.
   Repository access: *only this repo*. Permission: *Contents → Read and write*. Set a long expiry.
6. Open your site, click **Admin** in the footer, paste the token (saved only in your browser's localStorage), and use the two buttons.

## How it works

- `status.json` in the repo is the source of truth. Each toggle is a commit made through the GitHub API.
- Visitors read it from the GitHub API (no rebuild wait) and refresh every 90 s.
- The animated Monte Carlo π estimate runs while the status is "busy" and freezes when free.

## Optional: automatic status

Instead of clicking, have the server update itself when a job starts/ends. Use the same API call with a token, for example from your job wrapper:

    SHA=$(curl -s -H "Authorization: Bearer $TOKEN" https://api.github.com/repos/USER/REPO/contents/status.json | jq -r .sha)
    CONTENT=$(printf '{"running":true,"message":"","until":null,"updated":"%s"}' "$(date -u +%FT%TZ)" | base64 -w0)
    curl -X PUT -H "Authorization: Bearer $TOKEN" https://api.github.com/repos/USER/REPO/contents/status.json \
      -d "{\"message\":\"Server busy\",\"sha\":\"$SHA\",\"content\":\"$CONTENT\"}"

## Limits

- Unauthenticated GitHub API reads are 60/hour per visitor IP; the page falls back to the deployed `status.json` if exceeded.
- The token only has rights on this one repo. Don't share it.
