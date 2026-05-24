# 📺 miniforgedad OBS Ticker

A customizable live news ticker overlay for OBS Studio. Displays your stream info, social links, Warhammer news headlines, live weather, and current time — all in one sleek bottom bar.

-----

## ✨ Features

- 🔴 **Live ticker bar** with smooth scrolling text
- 📰 **Auto-fetching Warhammer news** from Warhammer Community, Bell of Lost Souls, and Tale of Painters
- 🌤 **Live weather** for Central Texas (Austin area), updated every 10 minutes
- 🕐 **Live clock** in Central Time
- 📅 **Stream schedule** and current topic display
- 🎲 **Randomized order** — messages and headlines shuffle every 30 minutes
- ⚙️ **Easy config** — edit one section in Notepad, no coding needed

-----

## 📁 Files

|File             |Purpose                                           |
|-----------------|--------------------------------------------------|
|`obs-ticker.html`|The overlay — load this in OBS as a Browser Source|

-----

## 🚀 Setup in OBS

1. Download `obs-ticker.html`
1. In OBS, click **+** in the Sources panel → **Browser**
1. Check **Local file** and browse to the downloaded file
1. Set **Width** to `1920` and **Height** to `60`
1. Click **OK** and drag the source to the bottom of your scene

> Make sure **“Shutdown source when not visible”** is unchecked so the weather and news keep loading.

-----

## ⚙️ Configuration

Open `obs-ticker.html` in any text editor (Notepad works fine). Near the bottom you’ll find a clearly marked config block:

```js
const TICKER_CONFIG = {
  currentTopic: "Today's project: painting Space Marines",
  schedule: "Live every Tue & Thu at 7PM CT",
  messages: [ ... ],
  twitch:    "miniforgedad",
  youtube:   "@miniforgedad",
  instagram: "@miniforgedad",
  patreon:   "patreon.com/miniforgedad",
  scrollSpeed: 30,
  newsFeeds: [ ... ],
  headlinesPerFeed: 3,
};
```

### Config options

|Option            |Description                                           |
|------------------|------------------------------------------------------|
|`currentTopic`    |What you’re working on today. Set to `""` to hide.    |
|`schedule`        |Your stream schedule. Set to `""` to hide.            |
|`messages`        |Array of custom messages. Add or remove lines freely. |
|`twitch`          |Your Twitch username. Set to `""` to hide.            |
|`youtube`         |Your YouTube handle. Set to `""` to hide.             |
|`instagram`       |Your Instagram handle. Set to `""` to hide.           |
|`patreon`         |Your Patreon URL. Set to `""` to hide.                |
|`scrollSpeed`     |Seconds per full loop. Higher = slower. Default: `30`.|
|`headlinesPerFeed`|How many headlines to pull from each news site.       |

### Enabling/disabling news feeds

Inside `newsFeeds`, set `enabled: false` on any feed to turn it off:

```js
newsFeeds: [
  { name: 'WarCom',             enabled: true,  url: '...' },
  { name: 'Bell of Lost Souls', enabled: false, url: '...' }, // disabled
  { name: 'Tale of Painters',   enabled: true,  url: '...' },
],
```

After editing, **right-click the Browser Source in OBS → Refresh**.

-----

## 📰 News Sources

|Source             |Site                                                          |
|-------------------|--------------------------------------------------------------|
|Warhammer Community|[warhammer-community.com](https://www.warhammer-community.com)|
|Bell of Lost Souls |[belloflostsouls.net](https://www.belloflostsouls.net)        |
|Tale of Painters   |[taleofpainters.com](https://taleofpainters.com)              |

News is fetched via [rss2json.com](https://rss2json.com) to work around browser CORS restrictions.

-----

## 🌐 Socials

- YouTube: [@miniforgedad](https://youtube.com/@miniforgedad)
- Instagram: [@miniforgedad](https://instagram.com/miniforgedad)
- Patreon: [patreon.com/miniforgedad](https://patreon.com/miniforgedad)

-----

## 📄 License

MIT — free to use, modify, and share.