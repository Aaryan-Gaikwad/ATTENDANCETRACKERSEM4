# Setup — sync the tracker between PC and phone

You need **one** thing done once: put the HTML on a real web address, then connect both devices to the same private gist.

Total time: about 10 minutes.

---

## Step 1 · Put the file online (5 min, free)

Why: Android Chrome often refuses to save data for local `file://` pages, and iPhones can't run them from Drive at all.

1. Open **github.com** → sign in (create a free account if needed).
2. **+ → New repository**
   - Name: `attendance`
   - Visibility: **Private** (recommended)
   - Tick **Add a README** → **Create repository**
3. In the repo: **Add file → Upload files**
4. Rename your file to **`index.html`** before uploading, then upload it → **Commit changes**
5. Go to **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: **main**, folder **/ (root)** → **Save**
6. Wait ~1 minute, refresh the page. You'll see:
   `https://<your-username>.github.io/attendance/`

Open that link on your PC and phone. Bookmark it / add to home screen.

> GitHub Pages on a free plan serves from public repos. Your marks are **not** in the file —
> they live in your browser and in a private gist — so the page itself shows nothing personal.

---

## Step 2 · Create the key (2 min)

1. github.com → click your avatar → **Settings**
2. Scroll down → **Developer settings**
3. **Personal access tokens → Tokens (classic)**
4. **Generate new token (classic)**
   - Note: `attendance tracker`
   - Expiration: **No expiration** (or 1 year — you'll reconnect after it ends)
   - Scopes: tick **only `gist`**
5. **Generate token** → copy it (`ghp_…`). You can't see it again.

---

## Step 3 · Connect the PC (1 min)

1. Open your tracker link.
2. Tap the **cloud icon** (top right).
3. Paste the token → **Connect & sync**.
4. It creates a **private gist** and shows something like `Gist 8f3c…`.
   **Copy that gist ID.**
5. Tick **Auto-sync (send changes + check for new ones every 45 s)**.

---

## Step 4 · Connect the phone (30 seconds)

1. Open the **same link** on the phone.
2. Cloud icon.
3. Paste the **same token**.
4. Leave the gist box **empty**.
5. **Connect & sync**.

The app looks through the token's account, finds the attendance cloud the PC created, and joins it. You do **not** need to copy the gist ID by hand any more. It only creates a new gist if that account has none.

Both devices now show the same data.

---

## The PIN lock (one PIN, every device)

On first open the tracker asks you to **create a 4-digit PIN**. Choose it once.

- The **same PIN** then unlocks the tracker on your phone, your PC, and any other device — because the PIN record travels with your synced data.
- Change it any time: footer → **Change PIN**. The change reaches the other device on the next sync.
- The header **lock icon** locks immediately.
- After 30 minutes, or in a fresh browser tab, you'll be asked again.
- Forgot it? **Forgot PIN** on the lock screen resets the lock on all your devices. Your attendance marks are kept.

**What the PIN is and isn't**

| | |
|---|---|
| Stops someone who opens the link or picks up your phone | ✅ |
| PIN written anywhere as plain text | ❌ never |
| Stored as | a salted PBKDF2 hash (120,000 rounds), in your browser and your private gist |
| Encrypts your attendance data | ❌ it's a screen lock, not encryption |

So: the PIN hides the tracker, but your marks are still stored unencrypted in your browser and in the private gist. The gist is unlisted and needs your token through the API — but anyone holding the gist link could read it. Don't post that link anywhere.

---

## How "same time" actually works

| Action | What happens |
|---|---|
| You mark a class | Saves instantly on that device, uploads ~3 s later |
| Other device, app open | Pulls the change within ~45 s automatically |
| You switch back to the tab/app | Pulls immediately |
| Tap **Sync now** | Pull + push right away |
| App closed | Nothing happens until you open it again |

There's no live push (that would need a server), so expect **up to ~45 seconds**, not instant.

The tracker decides what to upload by comparing a **fingerprint of your data** against the fingerprint of the last upload — not by comparing clock times. So a failed upload, a reload in the middle, or a phone whose clock is wrong can never make a change look "already sent". Anything that differs is uploaded on the next sync automatically.

**Never lose a mark:** every class is merged individually using the time it was marked.
If the PC marks `Cloud Computing` present at 10:02 and the phone marks `Automata Theory` absent
at 10:03, both survive. If both edit *the same class*, the later tap wins.

---

## Troubleshooting

First, check the footer of the page says **build v4** — if it doesn't, you're still running an old file and no amount of syncing will work.

Then open the cloud panel and tap **Run check**. It prints a report:

```
build..................... v4
page...................... aaryan-gaikwad.github.io
data saving in browser.... YES
classes marked here....... 12
waiting to upload......... no
token..................... valid - account Aaryan-Gaikwad
gist id here.............. 8f3c2a1b9d7e
cloud holds............... 12 classes
cloud last written........ 2 min ago
after sync - cloud........ 12 classes
after sync - this device.. 12 classes
match..................... YES
```

That report names the exact problem:

| Line says | Meaning / fix |
|---|---|
| `data saving in browser... NO` | The browser is blocking storage (private mode, or opened inside Instagram/Google app). Open the link in Chrome or Safari directly. Nothing can sync until this is fixed. |
| `token... REJECTED` | Token lacks the `gist` scope or expired → make a new one |
| `token... network error` | No internet, or a firewall blocking api.github.com |
| `cloud holds... 0 classes` | The cloud is empty → on the device that has your marks, tap **Cloud ← this device** |
| `match... NO` | The two sides differ → tap the direction that should win |
| `gist id here` differs between the two devices | Different clouds. On the wrong device: cloud panel → **Different gist ID?** → paste the correct ID → **Join** |
| `auto-sync... OFF` | Tick the Auto-sync box |

Other symptoms:

| Symptom | Fix |
|---|---|
| "Token rejected" | Token missing the `gist` scope, or expired → make a new one |
| Sync failed: 404 | Wrong gist ID, or token belongs to a different GitHub account |
| Both say Connected, nothing moves | Tap **Run check** on both and compare `gist id here` — if they differ, use **Join** |
| "This device has no marks but the cloud has N" | A safety stop so an empty device can't wipe your data. Tap **This device ← cloud** |
| Says synced but phone shows old data | Phone is on a different gist ID, or auto-sync is off → tap **Sync now** |
| Nothing saves on the phone | You opened a local file, not the GitHub Pages link |
| Data vanished after clearing browser data | Expected — restore with **Import** from your exported backup |

---

## One safety habit

Once a week: **Export backup** → keep the JSON in Google Drive.
Cloud sync is reliable, but a token-less JSON file is the thing that saves you if you ever
lose the GitHub account or a browser profile.

---

## Without any of this (offline mode)

The tracker works fully offline. To move data:
**Export backup** on one device → put the JSON in Drive → **Import** on the other.
You just have to remember to do it — nothing syncs by itself.
