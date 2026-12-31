# From Doubters To Believers's Club

A static GitHub Pages website for From Doubters To Believers's Club, with automatically refreshed Liverpool FC fixtures and results.

## Data provider

This project uses [football-data.org](https://www.football-data.org/). Its free plan includes fixtures, delayed scores/schedules, league tables, 12 competitions and 10 API calls per minute. Live scores are **not** included in the free plan. Competition availability can vary by coverage.

## Publish it on GitHub (free)

1. Create a **public** repository on [GitHub](https://github.com/new), for example `from-doubters-to-believers-club`.
2. Upload all files and folders from this project, keeping the `.github/workflows/` folder.
3. Create a free account at [football-data.org](https://www.football-data.org/client/register) and copy your API token.
4. In your GitHub repository, open **Settings → Secrets and variables → Actions → New repository secret**.
   - Name: `FOOTBALL_DATA_TOKEN`
   - Value: paste your football-data.org token
5. Open **Settings → Pages** and set the publishing source to **GitHub Actions**.
6. Open **Actions** and run **Update Liverpool fixtures and results** once using **Run workflow**. Then run **Deploy From Doubters To Believers Club to GitHub Pages** if it has not deployed automatically.
7. Your site address will be `https://YOUR-GITHUB-USERNAME.github.io/from-doubters-to-believers-club/`.

The updater runs hourly and commits `data/fixtures.json`. The website reads that file and refreshes its display every 10 minutes. GitHub Actions scheduled jobs can start a little later than the exact scheduled minute.

## Important notes

- The API token is stored as a GitHub Actions secret and is never placed in the website JavaScript.
- The free plan has delayed scores/schedules, not live in-play scores.
- The API's free coverage is limited. The site automatically displays all Liverpool matches returned for team ID 64; competitions unavailable on your plan will not appear.
- Existing manual competitions and personal customisations are retained. Competitions returned by the automatic feed are updated from the API.
- If the API request fails, the previous JSON feed remains in place and the website continues showing saved data.
- The original manual editor and backup tools remain available.

## Run locally

Open `index.html` in a browser to inspect the site. Automatic data updates require the generated `data/fixtures.json` file and a published feed; the GitHub workflow handles that once configured.
