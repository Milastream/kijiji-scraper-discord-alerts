[Kijiji Scraper Discord Alerts](https://apify.com/futurafree/kijiji-scraper-discord-alerts?fpr=data)

# 🚀 Kijiji Scraper

Easily discover and collect the latest Kijiji listings that match your needs — delivered straight to you, with powerful filtering and instant notifications!

---

## ✨ Features

- **🔍 Multi-Keyword Search:** Find multiple products or categories at once.
- **💸 Price Filtering:** Set your own minimum and maximum prices for each search.
- **📍 Location Targeting:** Get results tailored to your exact latitude and longitude with a specified radius.
- **🗝️ Keyword Filtering:** Only get listings that match your chosen keywords in the title or description.
- **🛡️ Duplicate Prevention:** Never see the same listing twice — only fresh results!
- **📢 Discord Alerts:** Get instant notifications for new listings via your Discord webhook.
- **🌐 Proxy Support:** Use Apify Proxy or your own custom proxy for reliable access.

---

## ⚡ Pro Tip: Maximize Your Coverage

**Want to catch every listing and ensure nothing slips past?** Schedule this Actor to run frequently! The more often it runs, the less likely you are to miss new listings as they appear.

---

## 📝 Input Options

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `searchTerms` | `array` | ✅ | List of keywords to search for (e.g., `["iPhone", "PS5"]`) |
| `minPrices` | `array` | ✅ | List the minimum prices for your search terms, matching the order exactly. For example, if your search terms are 'iPhone', 'PS5', and you want $50 for iPhone and $100 for PS5, enter '50', '100'. ⚠️ The first price is for the first search term, the second price is for the second, and so on. |
| `maxPrices` | `array` | ✅ | List the maximum prices for your search terms, matching the order exactly. For example, if your search terms are 'iPhone', 'PS5', and you want $50 for iPhone and $100 for PS5, enter '50', '100'. ⚠️ The first price is for the first search term, the second price is for the second, and so on. |
| `filterKeywords` | `array` | ❌ | (Optional) Only listings containing one or more of these keywords in the title or description will be saved and/or sent to Discord. |
| `discordWebhook` | `string` | ❌ | (Optional) Paste your Discord webhook URL here to receive notifications for each found listing. Notifications are already designed for you. May cost the Actor more to send listings. |
| `listingsPerSearch` | `integer` | ✅ | Maximum number of listings to scrape per search term. (default: 5) |
| `useDeduplication` | `boolean` | ❌ | (Optional) Enable deduplication using Apify Key-Value Store. Never process a listing that's been found before across runs. (default: true) |
| `proxyConfiguration` | `object` | ✅ | Select proxies to use for the scraper. Apify Proxy (Residential) is highly recommended. Please select a Residential Proxy, then the country you're scraping from. Do NOT select datacenter proxies. |
| `latitude` | `string` | ✅ | The latitude coordinate for the search location (e.g., `'43.653225'` for Toronto, ON). Can be negative. You can find it with a quick Google search or at [latlong.net](https://www.latlong.net/). |
| `longitude` | `string` | ✅ | The longitude coordinate for the search location (e.g., `'-79.383186'` for Toronto, ON). Can be negative. You can find it with a quick Google search or at [latlong.net](https://www.latlong.net/). |
| `radiusKm` | `integer` | ✅ | The radius in kilometers around the provided latitude and longitude to search for listings. |

---

## 📦 Output Example

Each result includes:

```
{
  "id": "123456789",
  "title": "iPhone 13 Pro Max",
  "description": "...",
  "price": "CA$800",
  "location": "Toronto, ON",
  "address": "...",
  "url": "https://www.kijiji.ca/v-something-something/toronto/iphone-13-pro-max/123456789",
  "activation_date": "2023-10-26T14:30:00.000Z",
  "sorting_date": "2023-10-26T14:30:00.000Z",
  "image_count": 3,
  "image_urls": ["https://...", "https://..."],
  "latitude": 43.653225,
  "longitude": -79.383186
}
```

---

## ⏰ Real-Time Alerts

Want to be the first to know about new listings?
**Use Apify's built-in scheduling system** to run this actor automatically every 1 minute, 2 minutes, or any interval you choose.
Get real-time alerts and never miss a deal!

---

## 💡 Get Started

1. **Set your search terms, corresponding minimum and maximum prices, latitude, longitude, and search radius.**
2. **Add filter keywords** (optional) to only see listings that matter to you.
3. **Add your Discord webhook** (optional) for instant notifications.
4. **Choose your proxy settings** (Apify Residential Proxy is highly recommended, select the country you want to scrape from).
5. **Schedule the actor** for continuous, real-time results!

---

**Stay ahead of the crowd and let the Kijiji Scraper do the searching for you!**

---

## 🔒 Data Collection & Privacy

This actor collects only **publicly available** Kijiji listing data. All information gathered comes from marketplace listings that are visible to **any user** browsing Kijiji.
No private or personally identifiable Kijiji user data is collected. The data extracted is limited to:

- Item titles and descriptions
- Listed prices and general locations/addresses
- Publicly visible listing images
- Kijiji listing URLs
- Activation and sorting dates
- Geographical coordinates (latitude, longitude)

This tool **does not** access private user profiles, messages, or any non-public information.
Legal and ethical use is your responsibility. While this actor is designed to respect privacy and only process public data, you are responsible for ensuring your use complies with all relevant laws, regulations (such as GDPR, PIPEDA, or CCPA), and the terms of service of the websites you access.
If you are unsure about your obligations or the legality of your use case, please consult a qualified legal professional.