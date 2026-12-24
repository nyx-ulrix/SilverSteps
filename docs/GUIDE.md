# User guide

How to use the site. To run or rebuild it, read [Development](DEVELOPMENT.md).

## Tutorial: find the most useful fix in your town

1. Open the site and pick a town from the picker (or click it on the map).
2. The **Hotspots** tab lists areas where many senior trips meet barriers. Click one to fly to it.
3. Switch to **Fixes**. The list is sorted by biggest impact (senior trips × severity). Try **Quick wins** to see cheap fixes first.
4. Use **Who it's for** to show only barriers that matter for people with mobility aids, or for people with low vision.
5. Click a fix: you get the barrier, the rule it fails, the suggested fix, likely owner, effort, how many trips use that path, and a Street View link to check it.
6. Copy the URL to share exactly this view (for example `#ang-mo-kio/fixes/mobility`).

## Tutorial: correct the model

1. Open a fix and choose **Correct** or **Wrong**, with an optional note. Wrong findings drop out of the ranking for everyone.
2. To add a barrier the model missed, click a path segment, choose **There's a barrier you missed**, pick the barrier and save.
3. To show how you really walk, open **Draw my route**, click along the path from your block to where you go, pick the destination type and save. The app shows how much of your route the model also predicted.

## Tutorial: report a problem as a resident

1. Open [`/report`](https://silversteps.liewjiaen.com/report) on your phone.
2. Choose what's wrong (steps, no shelter, no seat, broken path, crossing, dark, blocked, slope, other).
3. Say where: allow location, drop a pin on the map, or type your postal code.
4. Add a photo and a few words if you like, then send. Your draft is kept if you close the page.
5. The report appears on the main site's **Reports** tab within seconds.

## How to turn on AI summaries (bring your own key)

AI summaries of report clusters use **your** Anthropic key. The site has no key of its own.

1. Get a key at [console.anthropic.com](https://console.anthropic.com/settings/keys) (`sk-ant-…`).
2. On the main site, pick a town, open the **Reports** tab and click a cluster of reports.
3. Click **Summarise with AI**. If you have no key saved yet, a popup asks for one: paste it and press Enter (or **Save and summarise**). Esc cancels.
4. The summary starts straight away (title, issue, severity, suggested fix). Each summary is one small Claude call charged to your key, and is then cached for everyone. With a key saved, new clusters are summarised automatically.
5. To change or remove the key later, open **AI summaries** at the bottom of the report list.

The key is stored only in your browser's `localStorage` and sent with each cluster request in the `X-Anthropic-Key` header. The server uses it for that call only and never stores or logs it.
