# Slide Timer for PowerPoint

A countdown timer that sits on a slide, both while you edit and during Slide Show. When time runs out it plays a soft chime. It chimes again every 5 seconds, louder each time, until someone presses **Stop**.

**Try it in your browser first:** [area-53-website.github.io/slide-timer/timer.html](https://area-53-website.github.io/slide-timer/timer.html)

---

## Add it to your PowerPoint

You only need one file, **`manifest.xml`**. It tells PowerPoint where the timer lives online. There's nothing to install and nothing to pay for.

### Step 1: Download `manifest.xml`

Right-click this link and choose **Save link as…** (or **Download linked file** on a Mac):

**[manifest.xml](https://area-53-website.github.io/slide-timer/manifest.xml)**

Keep the name `manifest.xml`. If you click the link instead, your browser just shows the file's text. That's fine too: press **Ctrl+S** (or **Cmd+S** on a Mac) to save it.

### Step 2: Load it into PowerPoint

Pick the version of PowerPoint you use.

#### PowerPoint for Windows

About 5 minutes, one time only. PowerPoint for Windows loads custom add-ins from a shared folder, so you'll make a folder on your own computer and share it with yourself.

**A. Make and share a folder**

1. Create a folder, for example `C:\SlideTimer`, and move `manifest.xml` into it. Put it straight into that folder, not inside another folder.
2. Right-click the folder → **Properties** → **Sharing** tab → **Share…**
3. Your own account is already listed. Click **Share**.
   - If Windows asks about *network discovery and file sharing*, choose **No, make the network that I am connected to a private network**.
4. Windows shows a path such as `\\YOUR-PC-NAME\SlideTimer`. Click **copy**, then click **Done**.

**B. Tell PowerPoint about the folder**

1. In PowerPoint: **File** → **Options** → **Trust Center** (in the left column) → **Trust Center Settings…**
2. Click **Trusted Add-in Catalogs** in the left column.
3. Paste the path into **Catalog Url**. It must start with `\\`, because a `C:\…` path won't work here.
4. Click **Add catalog**, then tick **Show in Menu** on the new row.
5. Click **OK**, then **OK** again.
6. **Close PowerPoint completely and reopen it.**

> Skip the **Add-ins** page and its **Manage** dropdown in PowerPoint Options. Those are for a different, older kind of add-in, and Slide Timer never appears there.

**C. Insert the timer**

1. Open a presentation. On the **Home** tab, click **Add-ins** at the far right of the ribbon, then **More Add-ins**.
   - You might instead see **Insert** → **Get Add-ins** or **My Add-ins**. Or type `add-ins` into PowerPoint's search box at the top. Any of these opens the same window.
2. Click the **SHARED FOLDER** tab → **Slide Timer** → **Add**.

#### PowerPoint for Mac

1. In Finder, press **Cmd+Shift+G**, paste the path below, and press Return:
   `~/Library/Containers/com.microsoft.Powerpoint/Data/Documents/`
2. If there's no folder named `wef`, create one. Move `manifest.xml` into the `wef` folder.
3. Quit PowerPoint completely (**Cmd+Q**) and reopen it.
4. **Insert** → **Add-ins** → **My Add-ins**. Slide Timer is listed under *Developer Add-ins*.

#### PowerPoint on the web (office.com)

1. Open a presentation in PowerPoint on the web.
2. **Home** → **Add-ins** → **More Add-ins**.
3. Click the **MY ADD-INS** tab → **Upload My Add-in** (top right) → **Browse…** → choose `manifest.xml` → **Upload**.

Your browser remembers it. If you clear your browser data or use a different browser, upload it again.

#### Everyone in your organization at once (Microsoft 365 admins)

With this option nobody has to do the steps above, and shared presentations keep working on every assigned PC.

1. Open the Microsoft 365 admin center → **Settings** → **Integrated apps** → **Upload custom apps**.
2. Choose **Office Add-in**, then either **Provide link to manifest file** and paste `https://area-53-website.github.io/slide-timer/manifest.xml`, or upload the file.
3. Choose who gets it (everyone, or specific people or groups) and finish the wizard.

It can take a few hours to appear. People then find it under **Home** → **Add-ins** → **More Add-ins** → **ADMIN MANAGED**.

---

## Using the timer

- **Place it:** after you insert it, drag the box where you want it and resize it like a picture. A top corner works well. The numbers grow and shrink to fit.
- **Set it up:** click the **sliders** button to set the time and choose the sound, starting volume, how much louder each chime gets, how often it rings, and the colours. Your choices are saved in the presentation.
- **Start and pause:** click the numbers or the ▶ button. **+1** and **−1** add or remove a minute, and ⟲ resets.
- **Show it on several slides:** copy the timer (Ctrl+C / Cmd+C) and paste it onto other slides. All the copies show the same countdown and only one copy rings.
- **In Slide Show:** the buttons appear when you point at the timer.
- **Show it big:** click the **⤢** button (four corner arrows) to open the timer in a large, near full-screen window that stays in step with the one on the slide. Click **⤡** or press **Esc** to go back to small.
- **Go big automatically:** in settings, tick **Go big while it runs**. The big window then opens when you press start and closes after you stop the alarm or reset.
- **Big window size:** by default the big window is 70% of the screen's height, centred, which leaves the top and bottom of the screen clear for PowerPoint's subtitles. In settings you can switch it to **Medium** if subtitles are still covered, or to **Full screen** if you don't use subtitles.
- **When time is up:** click anywhere on the timer, press **Stop**, or press Space. **+1 min** snoozes it.

**Default alarm:** the first chime plays at 20% volume. It chimes again every 5 seconds, 15% louder each time, and reaches full volume after 30 seconds. It keeps going until stopped, but as a safety net it stops on its own after 10 minutes. You can change all of this, including setting it to never stop on its own.

---

## Good to know

- **Click inside the timer once to switch sound on.** PowerPoint, like web browsers, won't play sound from an add-in until you've clicked inside it. Pressing play counts. If the timer shows *Click to turn on sound*, click it once.
- **Click back on the slide before using the arrow keys.** After you click the timer, the keyboard talks to the timer, not PowerPoint. Click once on the slide outside the timer, and the arrow keys and clicker move slides again.
- **It needs internet** when the presentation opens, because the timer loads from this website.
- **Full volume** means as loud as the computer's own volume is set.
- **The big window is its own window, separate from the slide,** so it covers whatever is behind it, including subtitles. That's why the default size leaves the top and bottom clear. PowerPoint always centres it, and it can't be placed elsewhere. If you present on a second screen or projector, check before your talk which screen it opens on. When you open the timer in a web browser instead of PowerPoint, the same button switches the page to full screen.

### Sharing presentations that have a timer

A saved presentation contains a link to the add-in, not the add-in itself. On a computer that doesn't have Slide Timer set up, the slide shows a still picture of the timer. Everything else in the presentation works normally.

To get a working timer there, set up Slide Timer on that computer using the steps above, or have your admin deploy it to everyone. If the timer still shows as a picture afterwards, delete it and insert a fresh one from that computer's **Add-ins** window.

---

## Troubleshooting

| What you see | What to do |
|---|---|
| No **SHARED FOLDER** tab, or it's empty (Windows) | Check that the catalog path starts with `\\` and that **Show in Menu** is ticked. Then restart PowerPoint completely, and click **Refresh** in the Add-ins window. |
| Slide Timer still isn't listed | Make sure `manifest.xml` is directly inside the shared folder and isn't named `manifest.xml.txt`. In File Explorer, turn on **View** → **Show** → **File name extensions** to check. |
| The timer box is blank or shows an error | Check your internet connection, then open [the timer page](https://area-53-website.github.io/slide-timer/timer.html) in a browser to confirm the site is up. |
| No sound | Click inside the timer once, check the computer's volume, and try **Play loudest** in the timer's settings. |
| The arrow keys stopped changing slides | Click once on the slide, outside the timer. |

---

## For whoever looks after this repository

- **Hosting:** the timer runs from GitHub Pages (**Settings** → **Pages**, deploying from the `main` branch, `/ (root)` folder). That's what makes it available at `https://area-53-website.github.io/slide-timer/`.
- **Updates:** edit `timer.html` and commit to `main`. The change goes live for everyone within a few minutes, and nobody has to reinstall.
- **Keep the address and the ID the same.** If the repository is renamed or moved, the web address changes. Then update the 4 addresses in `manifest.xml`, and everyone has to load the new manifest. Never change the `<Id>` in `manifest.xml`, or existing presentations lose their timer.
- **Public repository:** GitHub Pages is free for public repositories, and nothing in these files is private.

| File | What it is |
|---|---|
| `timer.html` | The timer: one web page that PowerPoint shows inside the slide |
| `manifest.xml` | Tells PowerPoint the add-in's name, icon and web address |
| `assets/` | Icons for PowerPoint's add-in menus |
