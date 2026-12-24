# TapeRDR Trader

A free trading screen for your own Schwab account. Built for active day traders who are tired of thinkorswim freezing.

- Up to 12 Level 2 / price-ladder boxes, each with its own ticker, that you can pop out to any monitor
- Time & Sales, Quick Quote, watchlists, Top 10 movers, an option chain, a risk graph, a Position Statement and an Orders box
- One-click orders, hotkeys, brackets, **scale-out with 3 targets**, trailing stops, and drag-to-move orders on the ladder
- **📝 Paper trading** against the real market. Fills walk the book, and resting orders wait their turn in line.
- **📓 Trade journal** that fills itself in: every round trip, plus your tags, notes, stats, an equity curve and a calendar
- **🔔 Order alerts**: a different sound and a pop-up card for each fill, partial fill, reject, cancel and stop
- **Schwab health light** with a Flatten everything button
- Share your layout as a file, and use the phone view on the go

Your Schwab keys and sign-in stay on **your** computer. They only ever go to Schwab.

---

## Install (about 5 minutes)

### 1. Get your own Schwab API app (one time)
1. Go to **developer.schwab.com** and click **Register**. This is a separate developer account, not your brokerage login. Use any email, click the link Schwab emails you, and sign in. If it asks what kind of developer you are, pick **Individual**.
2. Ask for API access: sign in there, open **[Trader API – Individual](https://developer.schwab.com/products/trader-api--individual)**, click **Request Access**, and accept the terms. (If you see a Register button instead, you're not signed in yet.) Schwab reviews it, usually within 2 business days, and emails you.
3. Then **Dashboard → Apps → Create App**, and fill it in like this:

   | Field | What to put |
   |---|---|
   | API Product | **Accounts and Trading Production** (add **Market Data Production** too if it lets you) |
   | Order Limit | **120** per minute |
   | App Name | anything, e.g. *My TapeRDR Trader* |
   | Description | *Personal trading app for my own Schwab account* |
   | Callback URL | exactly **`https://127.0.0.1:8182`** (no slash or space at the end) |

4. Click **Create**. It first says **Approved - Pending**: that isn't ready yet. When it says **Ready For Use** (can take a few more days), open it to see your **App Key** and **Secret**. Keep them private.
5. Schwab shows "App Registration Error" or "invalid callback URL"? Email **traderapi@schwab.com**; they fix it on their side.

### 2. Download TapeRDR Trader
From **Releases** on this page, download the one for your computer:

| Your computer | File |
|---|---|
| Windows | `TapeRDR-Trader-windows.exe` |
| Mac with Apple chip (M1 to M4) | `TapeRDR-Trader-mac-apple` |
| Mac with Intel chip | `TapeRDR-Trader-mac-intel` |
| Linux | `TapeRDR-Trader-linux` |

### 3. Open it
- **Windows:** double-click it. If Windows says "Windows protected your PC", click **More info → Run anyway**. (The app isn't code-signed yet.)
- **Mac:** right-click the file → **Open** → **Open**. You only need to do this the first time. If it still won't open, run `chmod +x TapeRDR-Trader-mac-*` in Terminal and try again.

A small black window opens. **Keep it open while you trade.** Closing it stops the app. Your browser opens TapeRDR Trader by itself.

> The first time, the browser says **"Your connection is not private."** That's expected, because the app is talking to your own computer. Click **Advanced → Proceed to 127.0.0.1**. To stop seeing it, click **Trust this app on this computer** on the setup page.

### 4. Setup page
1. Paste your **App Key** and **Secret** from developer.schwab.com, then click **Save**.
2. Click **🔌 Connect Schwab**, sign in on Schwab's own page, and pick your account.
3. You're in. Start in **📝 Paper** to practice. When you're ready, switch to **🔌 Schwab**, open the Schwab button, and turn on **LIVE** to send real orders.

Schwab asks you to sign in again every 7 days. The Schwab button turns amber a day before that.

---

## Good to know
- **Charts:** for charts that link to your boxes, check out **Trade Plan Charts** at tradeplancharts.com.
- **Time & Sales** shows Schwab's trade updates. Schwab's API doesn't offer a true every-print feed, so a few very fast prints may be combined.
- **Where your settings live:**
  - Windows: `%APPDATA%\TapeRDR Trader`
  - Mac: `~/Library/Application Support/TapeRDR Trader`
  - Linux: `~/.config/taperdr-trader`

  Delete that folder to start over.
- **Paper account and journal** are kept in your browser. Use the same browser each time.
- **Different port:** set `TAPERDR_TRADER_PORT` and use the same port in your Schwab callback.

## Safety
- The first time you open it, the app shows a short **Terms & risk** agreement. LIVE can't be turned on until you agree.
- The app only listens on `127.0.0.1`, so no other computer can reach it.
- Real orders are sent only after you turn on LIVE, and each one is a click by you. Limits are under 🔌 Schwab → 🛡 Order limits: max shares, max contracts, max dollars per order, and a daily loss limit that turns LIVE off for the day.

---

© 2026 Tape Reader LLC. TapeRDR Trader is free to use, provided as is. You may not copy, change, rebrand, sell or share its code. It is not financial advice. Trading involves risk, and you are responsible for every order you send. Not affiliated with Charles Schwab & Co. By using it you agree to the **[Terms & risk](TERMS.md)**, which the app also shows the first time you open it.

## Found a bug?
Click **🐞 Report a bug** in TapeRDR Trader (top bar, or the 📖 Help guide). It opens a report on this page's **Issues** tab with your version and recent messages filled in. Your keys, account numbers and balances are never included. No GitHub account? Click **Copy report** and email it to **tapereaderllc@gmail.com**.

When a new version is out, TapeRDR Trader shows a small card with what's new and a Download button (it checks this page's **Releases** once a day).

## Safety
- The first time you open it, the app shows a short **Terms & risk** agreement. LIVE can't be turned on until you agree.
- The app only listens on `127.0.0.1`, so no other computer can reach it.
- Real orders are sent only after you turn on LIVE, and each one is a click by you. Limits are under 🔌 Schwab → 🛡 Order limits: max shares, max contracts, max dollars per order, and a daily loss limit that turns LIVE off for the day.

---

© 2026 Tape Reader LLC. TapeRDR Trader is free to use, provided as is. You may not copy, change, rebrand, sell or share its code. It is not financial advice. Trading involves risk, and you are responsible for every order you send. Not affiliated with Charles Schwab & Co. By using it you agree to the **[Terms & risk](TERMS.md)**, which the app also shows the first time you open it.
