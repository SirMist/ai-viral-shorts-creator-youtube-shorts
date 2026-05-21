[AI Viral Shorts Creator Youtube Shorts](https://apify.com/kjernekode/ai-viral-shorts-creator-youtube-shorts?fpr=data)

# YouTube Viral Short Creator: AI Video Highlights & Shorts Scraper with GPT-4o Analysis 🎬⚡

## Raiding the YouTube Vaults: Extract Viral Gold with AI!

Long-form content is a goldmine, but mining it manually is slower than a snail on a salt flat. **Viral Short Creator** is your high-powered, AI-driven drill that tunnels through long videos and extracts the most valuable "hooks" and "value bombs" automatically.

Stop wasting hours in video editors. Our **no-code AI Scraper** handles the transcription, analysis, clipping, and vertical cropping in one seamless sweep. Whether it's podcasts, educational videos, or high-energy vlogs, we allow you to **scrape**, **extract**, and **export to JSON/CSV** the viral treasures ready for TikTok, Reels, and YouTube Shorts. Our **API** integration makes it easy to automate your entire content pipeline.

### The Viking Forge (Key Technical Features)

Our forge is built for high-scale raids and maximum efficiency:

- **Residential Proxy Rotation:** Sail past detection with built-in **Apify Residential Proxies**, ensuring your raid is never blocked.
- **Anti-Bot Bypass:** Armed with mobile client spoofing and **Netscape Cookie** integration to breach the strictest YouTube defenses.
- **Surgical AI Extraction:** We don't download the whole mountain—only the gold! Our tool identifies segments via **GPT-4o**, saving bandwidth and time.
- **Auto-Vertical Cropping (9:16):** Transforms standard 16:9 cinematic shots into battle-ready vertical formats for mobile consumption.
- **Scalable Content Raids:** Designed for high-volume extraction, allowing you to process entire channels efficiently.
- **Multithreaded FFmpeg Rendering:** Blazing fast processing for high-resolution output up to **4K (2160p)**.

---

## Technical Saga (The Navigator's Guide)

Set your coordinates and let the AI forge do the heavy lifting.

### Input Parameters

| Field | Requirement | Description |
| --- | --- | --- |
| **`youtube_url`** | **Required** | The URL of the YouTube video to process. |
| **`openai_api_key`** | **Required** | Your OpenAI key for transcription (Whisper) and analysis (GPT-4o). |
| **`max_clips_count`** | Optional | How many viral moments to extract (Default: 3). |
| **`video_resolution`** | Optional | Choose your resolution: 360p to **4K (2160p)**. |
| **`proxy_configuration`** | Optional | Use **Residential Proxies** for highest success rates. |
| **`youtube_cookies`** | Optional | Paste Netscape cookies to bypass "Sign in" errors. |

### Battle Plan (JSON Example)

```
{
  "youtube_url": "https://www.youtube.com/watch?v=lb6-QgsRUAM",
  "openai_api_key": "sk-...",
  "max_clips_count": 3,
  "video_resolution": "1080",
  "total_clips_duration": 60,
  "merge_clips": true,
  "proxy_configuration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"]
  }
}
```

---

## Spoils of War (Data Output)

Your extracted treasures are stored in a structured format, easy to integrate into any workflow.

### Extracted Data Sample

| Title | Viral Score | Start Time | Duration | Key-Value Store Link |
| --- | --- | --- | --- | --- |
| AI Efficiency in Healthcare | 9/10 | 38.56s | 16.8s | [Download MP4](https://api.apify.com/...) |
| The Future of AI Industries | 8/10 | 60.20s | 13.1s | [Download MP4](https://api.apify.com/...) |

### Full JSON Output Detail

```
{
  "youtube_url": "https://www.youtube.com/watch?v=lb6-QgsRUAM",
  "clips": [
    {
      "title": "AI Revolutionizes Healthcare Efficiency",
      "description": "Imagine automating 90% of hospital tasks with AI! #AI #Healthcare",
      "kv_url": "https://api.apify.com/v2/key-value-stores/...",
      "viral_score": 9,
      "reasoning": "Strong hook about automation, high-value insight."
    }
  ]
}
```

---

## Why Kjernekode? (The Jarl’s Promise)

We don't just build scrapers; we build legends. Our tools are rugged, reliable, and designed to conquer the digital wasteland. When you choose Kjernekode, you're not just getting a tool—you're joining the great content raid.

### Related Viking Tools (Expand Your Territory)

- [Scrape More Sound: **SoundCloud Scraper**](https://apify.com/kjernecode/soundcloud-scraper) – Raid the music charts.
- [Find Your Stronghold: **Rightmove Scraper**](https://apify.com/kjernecode/rightmove-scraper) – Target the housing market.
- [Conquer the Feed: **TikTok Shop Scraper**](https://apify.com/kjernecode/tiktok-shop-scraper) – Extract trending products.

### Bugs, Fixes, and Skål! 🍻

Even the best AI needs a tune-up. If you encounter a Ragnarök (error), open an issue in our hall of records.

**Contact the Clan:**
📧 [kjernecode@gmail.com](mailto:kjernecode@gmail.com)

Lykke til with your viral hunt! **Skål!**