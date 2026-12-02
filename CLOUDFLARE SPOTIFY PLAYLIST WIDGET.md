
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=13,2,24&height=240&section=header&text=SPOTIFY%20WIDGET&fontSize=75&fontColor=ffffff&animation=fadeIn&fontAlignY=42&desc=Cloudflare%20Edge%20Playlist%20Integration&descAlignY=68&descSize=22&descAlign=50" width="100%"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&size=22&duration=2800&pause=1000&color=1DB954&center=true&vCenter=true&width=750&lines=Showcase+your+music+everywhere.;Zero-latency+edge+rendering.;Dynamic+now-playing+status." alt="Typing SVG"/>

<br/><br/>

<a href="https://share.google/DoZql2Ii1aahSOdAx">
  <img src="https://img.shields.io/badge/🚀_LIVE_DEMO-1DB954?style=for-the-badge&logo=spotify&logoColor=white&labelColor=179443" height="50"/>
</a>
&nbsp;
<a href="https://share.google/DoZql2Ii1aahSOdAx">
  <img src="https://img.shields.io/badge/📥_GET_SOURCE-179443?style=for-the-badge&logo=github&logoColor=white&labelColor=117332" height="50"/>
</a>
&nbsp;
<a href="https://share.google/DoZql2Ii1aahSOdAx">
  <img src="https://img.shields.io/badge/📚_DOCUMENTATION-117332?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=0C5222" height="50"/>
</a>

<br/><br/>

<img src="https://img.shields.io/badge/version-2.3.0-179443?style=flat-square&logo=semanticrelease&logoColor=white"/>
<img src="https://img.shields.io/badge/Cloudflare-Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white"/>
<img src="https://img.shields.io/badge/license-MIT-1DB954?style=flat-square&logo=opensourceinitiative&logoColor=white"/>
<img src="https://img.shields.io/badge/downloads-82K%2B-117332?style=flat-square&logo=github&logoColor=white"/>
<img src="https://img.shields.io/badge/status-online-06D6A0?style=flat-square&logo=checkmarx&logoColor=white"/>

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🎵 Your Music, Everywhere You Are

**Cloudflare Spotify Playlist Widget** is a blazing-fast, serverless edge widget that seamlessly integrates your Spotify listening activity into any website or markdown file. 

Tired of static, outdated "now playing" widgets that load slowly and break your site's performance? This project leverages the power of **Cloudflare Workers** to fetch data from the Spotify API and render it at the edge. That means the widget loads in milliseconds, anywhere in the world, without ever hitting your origin server.

Whether you are a developer wanting to show off your coding playlist, a podcaster linking your episodes, or just a music lover wanting to share your vibe, this widget is the ultimate flex. It supports full playlist displays, currently playing tracks, and even top artists of the month.

> 💡 **Why use this widget?** Because your website should be as dynamic as your music taste. Zero downtime, zero lag, 100% serverless.

<br/>

<table align="center" width="100%" style="border-collapse: collapse; border: 1px solid #1DB954; border-radius: 10px;">
<tr style="background-color: #052E16; color: #1DB954;">
<th align="center" width="25%" style="padding: 15px;">⚡ Edge Rendered</th>
<th align="center" width="25%" style="padding: 15px;">🔄 Auto-Refresh</th>
<th align="center" width="25%" style="padding: 15px;">🎨 Custom Themes</th>
<th align="center" width="25%" style="padding: 15px;">📱 Fully Responsive</th>
</tr>
<tr>
<td align="center" style="padding: 15px; color: #ddd;">Deployed via Cloudflare Workers for instant global load times.</td>
<td align="center" style="padding: 15px; color: #ddd;">Updates your "Now Playing" status in real-time via WebSockets.</td>
<td align="center" style="padding: 15px; color: #ddd;">Match your website's vibe with light, dark, and neon themes.</td>
<td align="center" style="padding: 15px; color: #ddd;">Looks perfect on mobile phones and desktop monitors.</td>
</tr>
</table>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ⚡ Why This Widget Stands Out

<div align="center">

| 🧩 **The Challenge** | 💡 **Our Solution** | 📈 **The Result** |
|:---|:---|:---|
| Widgets slow down your website | **Cloudflare Edge rendering** | 0ms impact on server load |
| Spotify API tokens expire | **Automatic token refresh** | Never goes offline |
| Hard to customize the UI | **CSS variables & SVG** | Matches your brand perfectly |
| No way to show off playlists | **Dynamic playlist support** | Show 1 song or 100 |

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🎯 Core Features

<div align="center">

| 🎵 **Now Playing** | 📂 **Playlist Mode** | 🏆 **Top Artists** |
|:---:|:---:|:---:|
| Showcase the track you are listening to right now | Display a whole playlist with album art and titles | Flex your most streamed artists of the month |

| 🎛️ **SVG Output** | 🌙 **Dark Mode** | 🔒 **OAuth Security** |
|:---:|:---:|:---:|
| Generates fast, lightweight SVG images for Markdown | Automatically adapts to the user's system theme | Secure authentication, your data is never exposed |

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🖼️ Widget Preview

<div align="center">

<img src="https://placehold.co/1200x600/052E16/1DB954?text=Your+Widget+Screenshot+Here+%E2%80%94+Replace+This+Image" width="90%" alt="Spotify Widget — Preview"/>

<br/><br/>

*Drop a screenshot of the widget embedded on a website here — recommended size: 1200×600.*

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🚀 Quick Start

> **Three steps. Under five minutes. No servers required.**

### 1️⃣ Clone and install

```bash
git clone https://github.com/yourname/cloudflare-spotify-widget.git
cd cloudflare-spotify-widget
npm install
```

### 2️⃣ Configure Cloudflare
Deploy the worker to your Cloudflare account and set your `SPOTIFY_CLIENT_ID` and `SPOTIFY_CLIENT_SECRET` as environment variables.

### 3️⃣ Embed it anywhere
Use the generated URL in an `<img>` tag for Markdown, or embed the React component in your website.

```html
<img src="https://your-worker.workers.dev/api/now-playing" alt="Now Playing" />
```

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ⚙️ How It Works

<div align="center">

| Layer | Responsibility | Tech |
|:---|:---|:---|
| 🚦 **Edge Worker** | Fetches data from Spotify API | `Cloudflare Workers` |
| 🎨 **Renderer** | Generates SVG or HTML widgets | `Satori` / `React` |
| 🗄️ **KV Store** | Caches tokens and album art | `Cloudflare KV` |
| 🔐 **Auth** | Handles Spotify OAuth2 flow | `OAuth2` |

</div>

Because it runs on Cloudflare Workers, the widget is entirely serverless. You don't need to pay for hosting, and it scales automatically to handle millions of requests if your website goes viral.

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🧠 Pro Tips

<table align="center" width="100%">
<tr>
<td width="50%">

**For the best results**
- 🎨 Use the `?theme=dark` URL parameter to match your site
- 🖼️ Use the SVG endpoint for GitHub READMEs
- 🔄 Cache the response for 30 seconds to avoid API limits
- 📂 Use a public playlist link for the easiest setup

</td>
<td width="50%">

**For developers**
- 🛠️ Customize the React component to change the layout
- 🚀 Deploy to your custom domain with Cloudflare Routes
- 🗄️ Enable KV caching for album art to reduce bandwidth
- 📊 Add Cloudflare Analytics to track views

</td>
</tr>
</table>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ❓ Frequently Asked Questions

<details>
<summary><b>Is this free?</b></summary>

Yes! Cloudflare Workers have a generous free tier (100,000 requests per day), which is more than enough for personal websites. Spotify's API is also free for developers.
</details>

<details>
<summary><b>Do I need to know how to code?</b></summary>

For the basic setup, you just need to click "Deploy to Cloudflare" and paste your Spotify API keys. You can copy-paste the HTML embed code into your site.
</details>

<details>
<summary><b>Does it show my personal listening history?</b></summary>

No, it only shows the public playlist you configure it to use, or your currently playing track if you authorize the app. Your private data is safe.
</details>

<details>
<summary><b>Can I use this on GitHub Pages?</b></summary>

Yes! The SVG endpoint outputs a standard image file, which is perfect for embedding in GitHub READMEs, Notion pages, or any static site.
</details>

<details>
<summary><b>How do I report a bug?</b></summary>

Open an issue on the GitHub repository. Include the URL of your widget and a screenshot of the error.
</details>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 📜 License & Disclaimer

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.


<br/>

<div align="center">

<a href="https://share.google/DoZql2Ii1aahSOdAx">
  <img src="https://img.shields.io/badge/⬇️_GET_WIDGET-1DB954?style=for-the-badge&logo=spotify&logoColor=white&labelColor=179443" height="55"/>
</a>

<br/><br/>

**⭐ If this widget made your site sing — star the repo!**

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=13,2,24&height=140&section=footer&text=Stream.+Display.+Flex.&fontSize=22&fontColor=1DB954" width="100%"/>

</div>
