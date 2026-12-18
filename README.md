# BharatNaukri – setup (free, about 10 minutes)

1. Create a free account at github.com, then click **New repository**. Name it `bharatnaukri`, set it to **Public**, and create it.
2. Click **Add file > Upload files**. Upload everything from this folder, including the `collector` and `.github` folders, and the files `index.html` and `jobs.json`. Click **Commit changes**.
   (If the web page will not take the hidden `.github` folder, use **Add file > Create new file**, type `.github/workflows/update.yml` as the name and paste in the file contents.)
3. Go to **Settings > Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**. Your site goes live at `https://YOUR-USERNAME.github.io/bharatnaukri/` in a minute or two.
4. Go to the **Actions** tab, open **Update jobs**, click **Run workflow**. After it finishes, refresh your site. It then repeats automatically every 6 hours.

## Adding or fixing sources
Edit `collector/sources.json`. Each source needs a name and the page that lists its latest notices. Open each URL in your browser first. Some government sites change addresses or block bots, and the collector skips any site that fails.

## Adding details to a post (optional, recommended)
Open `jobs.json`, find the item, and add any of these fields: `"vacancies"`, `"last_date"`, `"qualification"`, `"age"`, `"fee"`, `"summary"`. Add `"pinned": true` to keep an item longer than 90 days. The collector never overwrites your edits.
