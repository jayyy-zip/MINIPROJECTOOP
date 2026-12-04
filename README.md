[techabuzz_readme.md](https://github.com/user-attachments/files/35853050/techabuzz_readme.md)
# 🚀 TechABuzz — Breaking Tech News & AI Intelligence

**TechABuzz** is a fast, lightweight, single-file web application that gathers the latest news from across the tech world into one clean dashboard. It works right out of the box—no backend server, build tools, or installation required!

---

## ✨ Key Features (In Simple Words)

* **📡 Live Auto-Updating News:** Automatically pulls fresh stories every **60 seconds** from top tech sources.
* **🛡️ Offline Fallback Mode:** If your internet drops or an API fails, it seamlessly displays built-in backup articles (`SNAPSHOT` mode) so the page is never empty.
* **🗂️ Smart Category Filters:** Quickly browse news by **All**, **AI & ML**, **Technology**, **Cybersecurity**, **Programming**, or **Space & Hardware**.
* **🔍 Instant Search:** Type any keyword in the search bar to filter headlines, descriptions, sources, or categories in real time.
* **🖼️ Smart Sorting:** Sort articles by **Newest (Photo First)**—which puts articles with cover images at the top—or **Oldest**.
* **🌍 16-Language Live Translation:** Translate the entire page into 16 languages (including Hindi, Marathi, Spanish, French, Arabic, Chinese, Japanese, etc.) with automatic Right-to-Left (`RTL`) support for Arabic and Urdu.
* **🌓 Dark & Light Modes:** Switch easily between Dark Mode and White (Light) Mode. Your preference is saved automatically in your browser.
* **📊 Timeline Tracker:** Displays a quick summary box showing the exact timestamp of the **Latest** and **Oldest** articles currently loaded.

---

## 📰 Where Does the News Come From?

TechABuzz fetches live data from five free, public APIs simultaneously:

1. **DEV.to API** — Fetches articles tagged under `ai` (**AI & ML**) and `cybersecurity` (**Cybersecurity**).
2. **Spaceflight News API** — Fetches space and aerospace stories (**Space & Hardware**).
3. **Hacker News (Algolia API)** — Fetches trending developer links and point counts (**Programming**).
4. **TechCrunch RSS (via RSS2JSON)** — Fetches mainstream tech headlines (**Technology**).

---

## 🛠️ How It Works Under the Hood

Everything is built inside **one single HTML file** using vanilla web technologies:

* **HTML5:** Provides the semantic structure (sticky header, toolbar, summary box, and news grid).
* **CSS3 (Variables & Grid):** Uses CSS custom properties (`--bg`, `--tx`, `--ac`, etc.) for instant theme switching and a responsive CSS Grid layout that adapts to mobile, tablet, and desktop screens.
* **Vanilla JavaScript:**
  * **State Management (`S`):** Keeps track of current articles, active category, search query, sort order, language, and live/offline status.
  * **Security Helpers (`esc` & `safe`):** Prevents XSS (Cross-Site Scripting) attacks by sanitizing text and ensuring external links only use `http://` or `https://`.
  * **DOM TreeWalker Translator (`txPage`):** Scans visible text nodes on the page, translates them via Google Translate's public endpoint, and caches results in memory so switching back and forth is instant.

---

## 🚀 How to Run & Use

1. **Save the File:** Save the code as `index.html`.
2. **Open in Browser:** Double-click `index.html` to open it in Chrome, Edge, Firefox, or Safari.
3. **Optional URL Parameter:** You can force a theme on load by adding `?theme=light` or `?theme=dark` to the URL (e.g., `index.html?theme=light`).

---

## 📂 Project Structure

```text
techabuzz/
└── index.html    # Contains all HTML, CSS styles, and JavaScript logic in one file
```

---

## 💡 Quick Tips

* **Manual Refresh:** Click the **Refresh** button in the top-right corner anytime to force-fetch the newest stories immediately.
* **Broken Images:** If a news site's image fails to load, the card automatically hides the broken image and cleanly displays the publisher's name instead.
