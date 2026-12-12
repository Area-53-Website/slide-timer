# Slide Timer: a PowerPoint add-in

A countdown timer that sits on a slide, both while you edit and during Slide Show. At zero it plays a soft chime. It chimes again every 5 seconds, each time louder than the last, until someone presses **Stop**.

## What's in this folder

| File | What it is |
|---|---|
| `timer.html` | The timer itself: one web page that PowerPoint shows inside the slide |
| `assets/` | Icons PowerPoint shows in its add-in menu |
| `manifest.xml` | The small file that tells PowerPoint where the timer lives online |

PowerPoint add-ins are web pages, so `timer.html` and `assets/` have to be online at an `https://` address. The `manifest.xml` file stays with you; it's what you load into PowerPoint.

---

## Step 1: Put the timer online (free, about 10 minutes)

These steps use **GitHub Pages**, which is free. Any website that serves files over `https://` also works.

1. Create a free account at github.com, or sign in.
2. Click **+** → **New repository**. Name it `slide-timer`, set it to **Public**, and click **Create repository**.
3. Click **uploading an existing file**. Drag in `timer.html` and the whole `assets` folder, then click **Commit changes**.
4. Open **Settings** → **Pages**. Under *Build and deployment*, pick **Deploy from a branch**, choose branch **main** and folder **/ (root)**, then click **Save**.
5. After a minute or two, open `https://area-53-website.github.io/slide-timer/timer.html` in your browser. You should see the timer. (If you used a different account or repository name, the address changes to match.)

## Step 2: Point the manifest at your copy

`manifest.xml` is already set to `https://area-53-website.github.io/slide-timer/timer.html`. If you host the timer anywhere else, open `manifest.xml` in Notepad (Windows) or TextEdit (Mac) and use Find and Replace to change that address. It appears 4 times.

## Step 3: Add it to PowerPoint

**PowerPoint on the web** (quickest way to try it)
1. Open a presentation at office.com.
2. **Home** → **Add-ins** → **More Add-ins** → **My Add-ins** → **Upload My Add-in** → choose `manifest.xml`.

**PowerPoint for Windows**
1. Make a folder, for example `C:\SlideTimer`, and copy `manifest.xml` into it.
2. Right-click the folder → **Properties** → **Sharing** → **Share…** → **Share**. Note the network path it shows, such as `\\YOUR-PC\SlideTimer`.
3. In PowerPoint: **File** → **Options** → **Trust Center** → **Trust Center Settings…** → **Trusted Add-in Catalogs**.
4. Paste the network path into **Catalog Url**, click **Add catalog**, tick **Show in Menu**, click **OK**, then restart PowerPoint.
5. **Home** (or **Insert**) → **Add-ins** → **More Add-ins** → **Shared Folder** → **Slide Timer** → **Add**.

**PowerPoint for Mac**
1. In Finder, press **Cmd+Shift+G** and go to `~/Library/Containers/com.microsoft.Powerpoint/Data/Documents/`
2. Create a folder named `wef` there if there isn't one, and copy `manifest.xml` into it.
3. Restart PowerPoint, then go to **Insert** → **Add-ins** → **My Add-ins**. Slide Timer is under *Developer Add-ins*.

**Your whole team** (Microsoft 365 admin)
In the Microsoft 365 admin center, go to **Settings** → **Integrated apps** → **Upload custom apps** and upload `manifest.xml`. It then shows up for everyone under **Add-ins** → **Admin Managed**.

---

## Using it

- **Place it:** insert the add-in, then drag and resize the box like a picture. A top corner works well. The numbers scale to fit the box.
- **Set it up:** click the sliders button to choose the time, sound, starting volume, how much louder each chime is, how often it rings, and the colours. Settings are saved in the presentation.
- **Show it on several slides:** copy the timer box (Ctrl+C / Cmd+C) and paste it onto other slides. All the copies show the same countdown, so it keeps running as you change slides, and only one copy rings.
- **During Slide Show:** point at the timer to see its buttons. Click the numbers to start or pause.
- **When time is up:** click anywhere on the timer, press **Stop**, or press Space. **+1 min** snoozes it for a minute.

### Default alarm

The first chime plays at 20% volume. Every 5 seconds it chimes again, 15% louder, and it reaches full volume after 30 seconds. All of this can be changed in settings.

The chimes keep going until you stop them. As a safety net, they stop on their own after 10 minutes, in case the room is empty. You can set that to **Never** in settings.

### Good to know

- **Sound has to be switched on once.** PowerPoint, like web browsers, may not play sound from an add-in until you have clicked inside it. Pressing play counts as that click. If the timer shows *Click to turn on sound*, click it once.
- **Click back on the slide before using the arrow keys.** After you click the timer, the keyboard talks to the timer, not PowerPoint. Click once on the slide outside the timer, and the arrow keys and clicker move slides again.
- **It needs an internet connection** when the presentation opens, because PowerPoint loads the timer from your web address.
- **Sound comes from the computer's speakers** at the computer's volume. "Full volume" in the timer means as loud as the system volume allows.

### Testing without PowerPoint

Open your `https://…/timer.html` address in Chrome, Edge or Safari. It works the same way there, so you can try the sounds and settings.
