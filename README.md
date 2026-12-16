# BLOCKSCOPE — Free starter
A responsive, single-page cryptocurrency market research dashboard designed for free static hosting.

## Included
- CoinGecko-powered global market overview and top 100 coin list
- Search, USD/INR/EUR selector, trending and exchange rankings
- Gainers/losers, coin detail pages and 7-day price chart
- Local watchlist, portfolio tracker and simulated paper trading
- News source links, AI-research brief template and halal due-diligence checklist
- Mobile-responsive dark UI

## Important limitations
- This is a working starter, not a full CoinMarketCap-scale data platform.
- CoinGecko API availability, rate limits and endpoint access depend on your API plan and region.
- You may need a free CoinGecko Demo API key. In this GitHub Pages version it is stored in local browser storage and sent from the browser. Do not enter a paid/private key on a public static site.
- Watchlist, portfolio and paper-trading data are stored only in the current browser/device. There is no login, cloud sync or server database.
- News are external links, not a licensed aggregated feed.
- The AI Research section is a data summary and research checklist, not a connected generative AI service.
- Halal screening is a due-diligence checklist, not a religious certification or fatwa.
- Paper trading is simulated and does not model fees, slippage, spread or order-book execution.

## Deploy free with GitHub Pages (iPhone)
1. Open https://github.com in Safari and sign in.
2. Tap **+** → **New repository**.
3. Repository name: `blockscope`. Choose **Public**, then **Create repository**.
4. Open the repository. Choose **Add file** → **Upload files**.
5. Extract the downloaded `BLOCKSCOPE-source.zip` in the iPhone Files app. Open the extracted `BLOCKSCOPE` folder.
6. Upload `index.html` and `README.md` from that folder to the repository root. If the iOS picker does not allow selecting both, upload each file separately.
7. Tap **Commit changes**.
8. In the repository, open **Settings** → **Pages**.
9. Under **Build and deployment**, choose **Deploy from a branch**. Branch: `main`; folder: `/ (root)`. Tap **Save**.
10. Wait a few minutes. Your site will appear at `https://YOUR-GITHUB-USERNAME.github.io/blockscope/`.

## Add CoinGecko Demo API key
1. Create/sign in to a CoinGecko account and generate a Demo API key from its API dashboard.
2. Open your deployed BLOCKSCOPE site → Settings.
3. Paste the Demo key and tap **Save key on this device**.
4. Refresh the market overview.

For a public production deployment, do not expose a private API key in client-side code. Move API requests to a server-side proxy with caching, rate limits and abuse protection. GitHub Pages cannot host that backend.

## Updating the site
Edit `index.html` in GitHub using **Edit this file**, then commit changes. GitHub Pages will redeploy automatically.
