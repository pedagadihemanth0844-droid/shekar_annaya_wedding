# Wedding Invitation Website

A bilingual (Telugu / English) digital wedding invitation for **Shekar Annaya** and **Peru Teliyani Vadhina**.
It is a plain static website: HTML, CSS and JavaScript only. There is nothing to install or build.

## Features

- Opening gate animation, with the couple's monogram and a language toggle (Telugu / English)
- Couple cards, family and parents sections, and "Our Story" timeline
- Event schedule with tap-to-open meanings of each ritual
- Terasala curtain, garland exchange and mandapam sections
- Scratch card that reveals a message from the couple
- Venue, reception, travel and dress colour suggestions
- "Add to calendar" button, live stream and photo album links
- Music (your own file or a built-in tune) and an optional video invitation
- Blessings Wall for guests (optional, uses Google Sheets)
- Personal greeting for each guest (see below)

## Project structure

```
wedding-invitation/
├── index.html           Page structure
├── css/style.css        All styling
├── js/script.js         All content and behaviour (edit your details here)
├── photos/              Couple, parents, story and gallery pictures
├── music/               Put your music file here (optional)
├── video/               Put your video invitation here (optional)
├── blessings-wall.gs    Google Apps Script for the Blessings Wall (optional)
└── README.md
```

## Run it locally

Open `index.html` in a browser. For the most reliable result, use a small local server:

```
cd wedding-invitation
python -m http.server 8000
```

Then visit `http://localhost:8000`.

The page loads three.js from the internet (cdnjs), so it needs a connection to show the 3D parts.

## Edit your details

All wedding details are in the `CONFIG` block at the top of `js/script.js`, between the lines marked
`EDIT YOUR DETAILS HERE`. Most fields have both Telugu (`te`) and English (`en`) versions. Update both.

| What to change | Where in `CONFIG` |
| --- | --- |
| Wedding date and time | `dateISO` (format `2027-02-14T09:18:00+05:30`) |
| Names of the couple | `te.groom`, `te.bride`, `en.groom`, `en.bride` |
| Parents' names | `parents`, `te.groomParents`, `en.groomParents` and the bride equivalents |
| Groom's family name (intro screen) | `surname` |
| Venue, address, muhurtham time | `te` and `en` (`venue`, `address`, `time`) |
| Venue map link | `mapUrl` |
| Reception details | `reception` |
| Grandparents and hosts | `family` |
| Scratch card message | `secret` (Telugu and English) |
| Our Story entries | `story` |
| Events and timings | `events` |
| Travel information | `travel` |
| Dress colours | `dress` |
| Contact numbers | `contacts` (fill in `phone`) |
| Live stream / photo album | `liveUrl`, `albumUrl` |
| Music file | `music`, for example `"music/nadaswaram.mp3"` |
| Video invitation | `video`, for example `"video/invite.mp4"` |
| Blessings Wall link | `wallUrl` |

Fields that still show `___` are placeholders waiting for real names and addresses.

**Remove the "sample" label:** set `isSample: false` once your real details are in.

## Photos

Replace the files in `photos/` with your own, keeping the same file names, or change the paths in `CONFIG.photos`,
`CONFIG.parents` and `CONFIG.story`.

- `groom.jpg`, `bride.jpg`: couple cards
- `parentsG.jpg`, `parentsB.jpg`: parents' photos
- `story1.jpg` to `story3.jpg`: Our Story timeline
- `couple.jpg` and the other images: gallery

Tip: resize photos to about 1200 px wide before adding them so the page loads quickly on mobile data.

## Personal greeting for each guest

Add the guest's name to the link and the invitation greets them by name:

- `https://your-site/?to=Ramesh` shows "Dear Ramesh" (on your own hosting)
- `https://your-site/#to-Ramesh-Garu` also works (use hyphens for spaces)

## Blessings Wall (optional)

Without setup, blessings are saved only on the visitor's own device. To share them with everyone:

1. Create a Google Sheet with columns: **Time | Name | Blessing | Approved**.
2. Open Extensions → Apps Script, paste the contents of `blessings-wall.gs`, and save.
3. Choose Deploy → New deployment → Web app. Run as **Me**, and set access to **Anyone**.
4. Copy the web app URL into `wallUrl` in `js/script.js`.
5. New blessings appear in the sheet. Type `yes` in the **Approved** column to show a blessing on the site.

## Publish it

Upload the whole folder (with `index.html` at the top level) to any static host. Free options:

- GitHub Pages
- Cloudflare Pages
- Firebase Hosting
- Vercel
- Surge.sh

Keep each file under about 25 MB. For a large video, upload it to YouTube and share the link instead.

**After updating the site:** browsers cache old files. If changes do not show, hard refresh (Ctrl+Shift+R), open a private
window, or change the `?v=3` number on the CSS and JS links in `index.html`.

## Troubleshooting

- **Old content still showing:** see the cache note above, and make sure every changed file was uploaded.
- **No music:** leave `music` blank to use the built-in tune, or check the file path and name.
- **Telugu text looks wrong:** make sure the page can load Google Fonts (Mandali, Suranna).
- **Blessings not shared:** check that the Apps Script is deployed with access set to "Anyone" and that `wallUrl` is set.
