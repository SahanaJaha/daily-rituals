# Daily Rituals

A gothic-romantic daily planner: quest log with daily archive, master lists, a study timer with candle rewards, habits, meals, water, medication, mood journal, thought dump, spending and a calendar that syncs with Google Calendar.

It runs on GitHub Pages. Firebase stores your data and keeps your laptop and phone in sync. Google sign-in connects your calendar.

Until you finish steps 2 and 3, the site still works but saves on one device only.

Throughout this guide, replace `YOUR-USERNAME` with your GitHub username, and `daily-rituals` with your repository name if you chose another.

---

## 1. Put the site on GitHub Pages

1. Push this folder to a GitHub repository (Claude can do this for you).
2. On GitHub, open the repository › **Settings** › **Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/daily-rituals/`.

## 2. Firebase: sign-in and sync (about 10 minutes)

1. Go to <https://console.firebase.google.com> and click **Create a project**. Name it `daily-rituals`. You can turn Google Analytics off.
2. **Sign-in:** in the left menu, open **Build › Authentication** › **Get started**.
   - Under **Sign-in method**, choose **Google**, switch it on, pick your email as the support email and **Save**.
   - Under **Settings › Authorized domains**, click **Add domain** and add `YOUR-USERNAME.github.io`.
3. **Database:** open **Build › Firestore Database** › **Create database**.
   - Choose a location near you (for India, `asia-south1 (Mumbai)`), then **Start in production mode**.
   - Open the **Rules** tab, replace everything with the contents of `firestore.rules` from this folder, and click **Publish**.
4. **Web app keys:** click the gear icon › **Project settings**. Under **Your apps**, click the web icon `</>`, name it `daily-rituals` and register it (skip Firebase Hosting).
5. Firebase shows a `firebaseConfig = { ... }` block. Copy each value into the matching line of `config.js`.

## 3. Google Calendar (about 5–10 minutes)

Firebase made a Google Cloud project with the same name. You'll use it here.

1. Go to <https://console.cloud.google.com> and select your `daily-rituals` project at the top.
2. **Turn on the Calendar API:** open **APIs & Services › Library**, search for **Google Calendar API** and click **Enable**.
3. **Consent screen:** open **APIs & Services › OAuth consent screen** (Google may call this **Google Auth Platform**).
   - Fill in **App name** (`Daily Rituals`) and your email as the support and contact email.
   - For **Audience**, choose **External**, and leave the app in **Testing**.
   - Under **Test users**, add your own Gmail address.
   - Under **Data access**, click **Add or remove scopes** and tick `.../auth/calendar.events`.
4. **Client ID:** open **Clients** (or **Credentials › Create credentials › OAuth client ID**).
   - Application type: **Web application**.
   - Under **Authorized JavaScript origins**, add `https://YOUR-USERNAME.github.io`. Use no path and no trailing slash.
   - Click **Create**, then copy the **Client ID** into `googleClientId` in `config.js`.
5. Commit and push `config.js`. These values are safe to publish: your data is protected by sign-in and the security rules, not by keeping the keys secret.

## 4. Use it

1. Open `https://YOUR-USERNAME.github.io/daily-rituals/` and **Sign in with Google**.
2. Go to **Setup** or the calendar, and press **Connect Google Calendar**. Google warns that the app isn't verified, because it's your own app in testing mode. Choose **Continue**.
3. **On your phone:** open the same address, sign in, then use **Share › Add to Home Screen** (iPhone) or **⋮ › Add to Home screen** (Android).

### Quick Log and iPhone widget

- **Quick Log** (the **Log** tab on a phone) has big buttons for water, meds, habits, meals, sleep, spending, mood and thoughts. The home-screen app opens straight onto it.
- **One-tap links** log something without opening a page first:

  | Link ending | What it does |
  |---|---|
  | `#quick/water` | +1 glass of water |
  | `#quick/meds` | marks the meds due now (morning, afternoon or night) as taken |
  | `#quick/snack` | logs a snack at the current time |
  | `#quick/breakfast`, `#quick/lunch`, `#quick/dinner` | logs that meal now |
  | `#quick/bed`, `#quick/awake` | Night Watch: going to bed, I'm awake |
  | `#quick/thought`, `#quick/spend`, `#quick/mood` | opens Quick Log at that box |

  Each one shows what it logged with an **Undo** button. The full links are in **Setup › iPhone shortcuts & widget**, with Copy buttons.
- **Widget that logs without opening the planner:**
  1. Paste the current `firestore.rules` into Firebase › Firestore › Rules and press **Publish** (needed once).
  2. In the planner, open **Setup › iPhone widget**, press **Make my widget link**, then **Copy my widget link**.
  3. On your iPhone, tap a shortcut there to add it, and paste the link when it asks.
  4. Long-press the home screen › **Edit › Add Widget › Shortcuts**.

  **Meds** asks morning, afternoon or night, and marks all of that time's meds as taken. **Meals** asks breakfast, lunch, dinner or snack.

  Entries wait in a private inbox and are filed under the time you tapped, the next time the planner is open. The link can add entries but can't read anything. **Replace link** turns off the old one.

### To-Do Lists and Extracurriculars

- Each task is one line. **⋯** holds the rest: make it a priority, add it to today, or remove it.
- Start typing in an add line to see its options, such as a due date.
- Finished tasks fold away under **Show done**.

### Bookshelf

- Keeps all your book lists, including the **Immediate reading list** from Extracurriculars, with the formats you own of each book.
- Each list is a scroll: closed, it shows only its title; tap it to open it.
- The wheel draws an unread book from the list and format you choose. Tap **Spin** in its centre.
- **⋯** beside a book changes its title, author, formats or list, or deletes it.
- **Add or swap several books at once** takes one book per line, as `Title - Author`. A line like `Old title => New title - Author` swaps a book in place.

### Good to know

- **Calendar sign-in:** Google's calendar permission lasts about an hour. When it runs out, the app tries to renew it. If your browser blocks that, a **Connect Google Calendar** button appears: one tap reconnects.
- **Synced events:** only events that look like classes, meetings, deadlines, appointments or exams are shown, judged by words such as *lecture, exam, due, dentist, meeting*. You can show the rest in **Setup**.
- **Timer:** the study timer runs on the device you start it on.
- **Moving data:** **Setup › Download my data** saves everything as a file. **Import** loads that file on another account or device.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `config.js` | Your Firebase and Google keys (fill in) |
| `shortcuts/` | Ready-made iPhone shortcuts for the widget (they contain no keys) |
| `firestore.rules` | Database security rules to paste into Firebase |
| `manifest.webmanifest`, `icon.svg`, `apple-touch-icon.png` | Home-screen app icon and name |
