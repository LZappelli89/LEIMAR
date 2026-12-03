# Home Hub – setup guide

A fridge-screen dashboard for the family: clock, weather, shared Google calendars, one shared list (shopping and to-dos) with reminders for the people you choose, and a photo slideshow from Google Drive. It runs on phones too.

It costs nothing per month:

- **GitHub Pages** hosts the app (free).
- **Google Apps Script and a Google Sheet** run the back end (free).
- **Open-Meteo** supplies the weather (free, no account needed).

Allow about 30–45 minutes the first time.

---

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png` | Let phones and tablets install it like an app |
| `config.js` | Your back end web app URL, so phones can connect with just the PIN |
| `Code.gs` | The Google back end. It goes into Apps Script, **not** GitHub |
| `README.md` | This guide |

---

## Step 1 – Make a household Google account (recommended)

Create a new Gmail account just for the house, e.g. `smithfamilyhome@gmail.com`. It will:

- own the list (a Google Sheet)
- send the reminder invites and emails
- see everyone's shared calendars and photo folders

Using a shared account means the setup doesn't stop working if one person changes their own account. Do **steps 2–3 while signed in as this account.**

## Step 2 – Set up the Google back end

1. Go to <https://sheets.new> and create a blank Google Sheet. Name it **Home Hub**.
2. Open **Extensions › Apps Script**.
3. Delete the sample code, paste in **all of `Code.gs`**, and click **Save**. Name the project **Home Hub**.
4. Click the **gear icon (Project Settings)** and set **Time zone** to **(GMT+10:00) Brisbane**.
5. Go back to the **Editor**. In the function dropdown at the top, choose **`setup`** and click **Run**.
6. Google asks for permission. Click **Review permissions** and choose the household account. You'll see *"Google hasn't verified this app"*. That's normal for your own script: click **Advanced › Go to Home Hub (unsafe) › Allow**.
7. When it finishes, the **Execution log** shows your **Household key**. Copy it somewhere safe.
   - Need it again later? Run `showKey`.
8. Click **Deploy › New deployment**:
   - Click the gear next to "Select type" and choose **Web app**.
   - **Execute as:** Me
   - **Who has access:** Anyone. The app still needs the household key, so strangers can't use it.
   - Click **Deploy** and copy the **Web app URL** (ends in `/exec`).

`setup` creates three things:

- an **Items** tab in the sheet. You can watch the list there, but don't edit it by hand while the app is running.
- a calendar called **Home Hub Reminders**
- a 5-minute timer that sends reminder emails

## Step 3 – Put the app on GitHub Pages

1. Sign in at <https://github.com> (any account) and click **New repository**. Name it `home-hub`, make it **Public**, and create it.
2. Click **Add file › Upload files**. Drag in `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png` and `icon-512.png`, then **Commit**.
   - **Do not** upload `Code.gs` or anything containing your household key.
3. Go to **Settings › Pages**. Under *Branch*, choose **main** and **/ (root)**, then **Save**.
4. After a minute or two the app is live at `https://YOUR-USERNAME.github.io/home-hub/`.

The repository is public, but it only contains the app's code. Your list, calendars, emails and photos stay in Google and need the household key to reach.

## Step 4 – Connect the fridge screen

1. On the tablet, open the GitHub Pages address.
2. Paste the **Web app URL** and **Household key**, then tap **Connect**.
3. Open **Settings** (gear icon):
   - **This device:** turn on **Fridge mode**. This keeps the screen awake and starts the photo slideshow after a few idle minutes.
   - **Unlock with PIN:** the starting PIN is `1234`. Then:
     - **People:** add everyone's name and the email address of their Google account.
     - **Household PIN:** set a new PIN.
     - Tap **Save changes**.

### Making the tablet behave like a fridge display (Android)

- Install **Fully Kiosk Browser** (free version is fine). Set its Start URL to your app address and turn on full screen.
- In Android settings, set the screen timeout to the maximum. Fully Kiosk can also keep the screen on and dim it at night.
- Mount it near a power point and leave it plugged in.

## Step 4b – Let phones connect with just the PIN

1. Open `config.js` and paste your **Web app URL** between the quotes after `api:`. Then upload `config.js` to GitHub with the other files.
2. On a connected device, change the household PIN from 1234: **Settings › Unlock › Household PIN**. Use 6 digits or more if you can. The PIN now lets a device join the household, and phones refuse to connect while it's still 1234.
3. Any new device now just shows **Enter your household PIN**.
   - After 8 wrong tries, connecting is locked for 30 minutes.

The URL in `config.js` is public on GitHub, but it's useless on its own. Nothing can be read without the PIN or the household key.

## Step 5 – Add the phones

1. On the fridge: **Settings › Connection › Add a phone** shows a QR code. Scan it with each phone's camera.
2. **iPhone:** add it to the Home Screen *first*, then open it from the Home Screen and enter the PIN. iPhone Home Screen apps keep their own separate storage, so a connection made in Safari doesn't carry over.
3. Install it on the home screen:
   - **iPhone:** in Safari, tap **Share › Add to Home Screen**.
   - **Android:** in Chrome, tap **⋮ › Add to Home screen** (or **Install app**).
4. On each phone, set **Settings › Who uses this device?** to that person.

Treat the QR code and link like a password. Anyone with them can see and change the list.

## Step 6 – Bring in everyone's calendars

For each person whose calendar should show on the fridge:

1. **They** open Google Calendar on a computer.
2. Under **My calendars**, they click **⋮** next to their calendar and choose **Settings and sharing**.
3. Under **Share with specific people**, they add the **household account**. Choose **See all event details** to view only, or **Make changes to events** to add and edit from the fridge.
4. **You**, on the fridge: **Settings › Unlock › Calendars**. Paste their calendar address (usually their Gmail) and tap **Add**.
5. Use the switches to choose which calendars show, then **Save changes**.

Shared family calendars and *Holidays in Australia* work the same way. Anything already in the household account's own calendar list shows up automatically.

## Step 7 – Photos

1. Anyone creates a folder in **their own Google Drive** (e.g. "Fridge photos") and adds photos. iPhone HEIC photos are fine.
2. They share the folder with the **household account** as **Viewer**.
3. They copy the folder's link (Share › Copy link).
4. On the fridge: **Settings › Unlock › Photos**. Paste the link, tap **Add**, then **Save changes**.

**Short videos work too.** Drop them in the same folder and they play muted in the slideshow, each for its full length up to 60 seconds. MP4 files under 25 MB work best. iPhone videos usually play fine, but if one won't play on the tablet, the slideshow simply skips it.

You can add several folders and switch each one on or off. To switch to someone else's photos, add their folder and turn the old one off. Nobody has to log in on the fridge. New photos dropped into a folder appear within about 30 minutes.

---

## Getting around

**On the fridge (tablet)**
- The **dashboard** is home: clock, weather, the next two weeks, photos and the list.
- **Tap the calendar** to open the full calendar.
  - **Month** view: flick left or right (or use the arrows) to change months. Tap a day to open it.
  - **Day** view: flick to move a day at a time. Tap **Add** to put an event on that day, or tap an event to change or delete it.
- **Tap the list's title** to open the full list. The ← button goes back.
- **Tap the photo** to start the slideshow straight away. One tap anywhere ends it.
- In fridge mode, the screen drifts back to the dashboard after 2 minutes untouched, then the slideshow starts.

**On phones**
- Phones get a simpler layout with three tabs: **List** (the main screen), **Calendar** and **Settings**. There's no weather or photos.
- In Calendar, tap a day in the month to see it underneath, or switch to **Day** and flick through the days.

**Adding events**
- Choose **Event** when adding, pick the calendar, and set the time or tick **All day**.
- Tick people under **Invite** to send them a Google Calendar invite.
- Repeating events (e.g. weekly swimming) show on the screen but can only be changed in Google Calendar.
- Events can only be added to calendars the household account can **edit**. When someone shares their calendar, they should choose **Make changes to events** if you want to add to it from the fridge.
- The simplest setup is to create one shared **Family** calendar in the household account and set it under **Settings › Calendars › New events go to**.

## How the list works

- **Add:**
  - **Shopping** items have a type (**Groceries** or **Supplies**) and an optional shop (Woolworths, Bunnings, etc.). The list groups them by shop.
  - **To do** items have a title and details.
- **When?** Give any item a date (and optional time) to make it a reminder. Tick the people it's for:
  - Only they get a **Google Calendar invite**, so their phone alerts them using their usual calendar notification settings.
  - At the due time they also get an **email**.
  - Items with no time are reminded at 8 am (changeable in Settings).
  - You can switch to invite-only or email-only under **Settings › Reminders**.
- **Tick off:** tap the circle. You get a few seconds to **Undo**, then the item is deleted for good, along with its calendar invite. There's no history, as requested.
- **Edit:** tap the item's text.
- **Sync:** the fridge and phones check for changes every 20 seconds.

## Live weather scenes

Between photos, the slideshow (and the photo tile) shows an animated picture of what the weather is doing right now in your suburb:

- moving sun rays on a clear day
- drifting clouds
- falling rain (angled by the wind)
- lightning on storm days
- fog
- stars and the moon at night

By default it appears after every 2 photos. Change this under **Settings › Unlock › Photos › Live weather scene**, or turn it off. **Settings › This device › Preview a weather scene** lets you see each one.

The app re-checks the weather every 10 minutes, and again just before each weather scene if the data is older than that. Open-Meteo updates its "current conditions" roughly every 15 minutes. They're model-based, not a radar feed, so a short sharp shower can occasionally be missed.

## Changing location

**Settings › Unlock › Weather location.** Search for the new suburb, pick it, and tap **Save changes**. Every screen updates.

## Updating the app later

- **App (`index.html` etc.):** upload the new file to GitHub and it updates within a few minutes. Pull down to refresh, or restart Fully Kiosk.
- **Back end (`Code.gs`):** paste the new code, then go to **Deploy › Manage deployments**, click the pencil, set **Version: New version**, and click **Deploy**. The URL stays the same. **Don't** create a brand-new deployment, because that changes the URL.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Wrong household key" | Run `showKey` in Apps Script and reconnect. |
| "The back end did not reply properly" | Check the URL ends in `/exec` and the deployment's access is **Anyone**. |
| Forgot the PIN | In Apps Script, run `resetPin`. It goes back to 1234. |
| A calendar won't add | It hasn't been shared with the household account yet, or the share invite hasn't been accepted. |
| Photos don't show | The folder isn't shared with the household account, or it's switched off in Settings. |
| No reminder emails | Check **Settings › Reminders** isn't set to "Calendar invite only". In Apps Script, check **Triggers** (clock icon) shows `checkReminders`. If not, run `setup` again. |
| Times are an hour/zone out | Check the Apps Script project time zone is Brisbane (step 2.4). |

## Limits worth knowing (all generous for a family)

- Google lets a free account email about **100 recipients a day**.
- Apps Script's free daily quotas comfortably cover a fridge and a handful of phones checking in every 20 seconds.
- Weather comes from **Open-Meteo**, free for personal, non-commercial use.
