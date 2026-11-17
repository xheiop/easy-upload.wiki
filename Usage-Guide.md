How to install and use easy-upload 7.x.

> **Warning:** No script fits every site perfectly. Check every field on the upload page before you publish, and make sure the upload follows the target site's rules.

## Installation

### 1. Install a userscript manager

Use [Tampermonkey](https://www.tampermonkey.net/) or [Violentmonkey](https://violentmonkey.github.io/), in Chrome, Edge, Firefox or Safari. Greasemonkey is not supported: its API differs too much from the other two.

In Chrome, Edge and other Chromium browsers, Tampermonkey also needs permission to run user scripts. Open Tampermonkey's details on the extensions page and turn on "Allow User Scripts". Older browser versions have no such switch; turn on "Developer mode" at the top right of the extensions page instead.

### 2. Install the script

Open either link and click "Install" on the page your script manager shows:

- [Greasy Fork](https://greasyfork.org/en/scripts/423199)
- [GitHub](https://github.com/xheiop/easy-upload/raw/master/dist/easy-upload.user.js)

The script manager checks for updates by itself from then on.

### 3. Allow cross-origin requests

Downloading torrents, quick search and the image hosts all reach other domains. The first time the script contacts a domain it has not declared, Tampermonkey asks for permission. Choose "Always allow domain", or "Always allow all domains" if you would rather not be asked again. If you deny it, that feature fails.

## Transferring from a torrent page

### Where the panel appears

Open a torrent's detail page on a source site and easy-upload adds its panel to the page. The Source column of [SUPPORTED.md](https://github.com/xheiop/easy-upload/blob/master/SUPPORTED.md) lists the sites that can be a source.

- Gazelle-style sites (PTP, RED, ANT, BTN, GPW, DicMusic, MTV, Orpheus, UHDBits) list several torrents on one page. Open the permalink of a single torrent (the "PL" link, with `torrentid=` in the URL); the panel appears inside that torrent's details.
- The panel does not appear on search pages or upload pages.
- TTG loads its images lazily. Wait until the page has fully loaded before transferring, or some screenshots will be missing.

The panel has three parts:

| Part | Contents |
| --- | --- |
| One-click transfer | The target sites, followed by the "Batch transfer" button. The gear icon next to the title opens the settings |
| Quick actions | "Fetch Douban info", "Convert to thumbnails" and "Rehost screenshots" |
| Quick search | Search other sites for the same title, or check whether they already have this torrent |

The interface follows your browser's language. Chinese, English and Korean are available; other languages get English.

### One-click transfer

Click a site name and easy-upload opens that site's upload page in a new tab and fills it in (see "Publishing on the upload page" below).

- easy-upload first downloads the torrent's .torrent file and cleans it: it removes the comment and source fields, and replaces the announce URL with the target site's when the target's config has one. If the download fails you get a message; download the torrent yourself and select it on the upload page.
- If the source site marks the torrent as not allowed to be transferred, you are asked to confirm first.
- Some sites open the upload page of the matching category. For PTP and GPW, if the movie already exists there, the upload page of that movie group opens.

"Batch transfer" opens the upload pages of several sites at once. Pick the sites first under "Enable sites for batch transfer" in the settings.

### Fetch Douban info

Chinese trackers usually want Douban info in the description. Before transferring from an international site to a Chinese one, click "Fetch Douban info":

1. easy-upload finds the Douban entry from the IMDb link, or from the title when there is no IMDb link. For TV shows it picks the season that matches the torrent title.
2. Once found, the Douban description, Douban link, subtitle and area are carried over to the target site.
3. If nothing is found, or the wrong entry is, enter the correct Douban link in the box next to the button and click again.

The button always shows on international sites; on Chinese sites it shows only when the torrent has no Douban link. To hide it, tick "Hide Douban button and link field" in the settings.

On SoulVoice the button is "Fetch Douban book info" and needs a Douban Books link in the box first.

### Convert to thumbnails

Some sites only allow thumbnails in descriptions. Pick an image host and click "Convert to thumbnails": the screenshots and comparison images are uploaded, and the description gets thumbnails that link to the full images (`[url=full][img]thumbnail[/img][/url]`).

Image hosts: imgbox (default), imgbb, gifyu, pixhost and HDB. HDB requires that you are signed in to HDBits in this browser.

### Rehost screenshots

When the source site's screenshots do not display on the target site (for example because of hotlink protection), click "Rehost screenshots". The full images are copied to gifyu and the description uses the new addresses. A "Copy" button then copies the new screenshots as BBCode.

Neither image button is shown on BTN.

> **Note:** Rehosting to ptpimg has been removed, so a ptpimg API key is no longer needed.

### Quick search

- Click a site name to open that site's search results in a new tab. The search uses the IMDb ID when there is one, otherwise the title.
- Click the "Quick search" label to check in the background whether each site already has the same torrent (same title, similar size). Sites that have it turn green, and clicking them opens that torrent; the others turn red. Only sites whose config describes their search results take part, mostly NexusPHP sites.
- "Batch search" opens the search pages of all search sites at once.
- Subtitle sites are listed on a second line.

## Settings

Click the gear icon next to the panel title. Saving reloads the page. Settings live in your script manager, so set them again after switching browsers or reinstalling the script manager.

| Setting | What it does |
| --- | --- |
| Enable sites for transfer | Which sites "One-click transfer" lists. With none ticked, all are listed; tick only the sites you have accounts on |
| Enable sites for search | Which sites "Quick search" lists. With none ticked, all are listed |
| Enable sites for batch transfer | Which sites "Batch transfer" opens |
| Extra feature toggles | Turn off one-click transfer, quick search, thumbnail conversion, image rehosting, site icons, the acknowledgment, the Douban button, or merging music uploads into an existing torrent group (see "Music torrents" below) |

## Publishing on the upload page

### Transferred torrents

On an upload page opened from the panel, easy-upload fills in whatever the target site's form has:

- Title, subtitle, description, IMDb and Douban links, MediaInfo
- Category, medium, video codec, audio codec, resolution, area and team dropdowns, tag checkboxes such as Chinese audio, Chinese subtitles, DIY and HDR, and the anonymous option
- The torrent file, when it was downloaded from the source site

The description starts with an acknowledgment such as "Torrent from XXX. All thanks to the original uploader!" (in Chinese on Chinese sites). To leave it out, tick "Hide acknowledgments" in the settings.

Check everything, then publish. After publishing, download the torrent file from the target site and seed with that one.

> **Note:** Only upload pages opened from the panel are filled in. easy-upload remembers just the last torrent you clicked, so opening an upload page directly fills nothing.

### Music torrents

Music torrents can be transferred between RED, Orpheus and DicMusic. Open the torrent's permalink on the source site (with `torrentid=` in the URL) and click the target site in the panel.

**What gets filled in**

- RED: album title, year, release type, tags, artists, album description and cover, plus the release details (media, format, bitrate, remaster year, record label, catalogue number and so on).
- Orpheus and DicMusic: the whole form, through the site's own JSON import.
- The torrent file and the source site's rip logs.

**Rip logs**

For CD rips, the original log files stored on the source site are attached, byte for byte, not text copied from the web page. If the original files cannot be fetched, no log is attached; download the logs from the source site and add them yourself. A log field you clear by hand is not filled again.

**When the target already has the album**

When transferring to one of these sites, easy-upload first searches the target for the same album:

- **Merged automatically**: when the title, artists and year match, the release type does not conflict, and exactly one torrent group fits, the "add format" page of that group opens. A notice at the top names the group. If it is the wrong one, click "Wrong group? Upload as a new group" to go back to the normal upload page, filled in as a new album, without searching again.
- **Candidates listed**: when some groups look similar but the match is not certain (the artist is spelled differently, the year is one off, the title has different edition info, or the site has duplicate groups), nothing opens. Up to 5 possible groups are listed above the upload form, each marked with what differs. Click a group name to open it in a new tab, or "Add to this group" to open its "add format" page.
- **Nothing similar**: the page is filled in as a new album.

The comparison ignores case, full-width characters, accents and punctuation, treats `&` and `and` as the same, and ignores edition info in brackets such as Remastered, Deluxe or a year. An artist's romanized and original names, or simplified and traditional Chinese spellings, are not treated as the same artist; those groups are only listed as candidates.

If you prefer to check for duplicates yourself, tick "Don't merge music uploads into an existing torrent group automatically" under "Extra feature toggles" in the settings. easy-upload then never searches and always fills in a new album; to add a format, open that group's upload page on the target site yourself.

### Your own uploads

On NexusPHP sites and TTG, the upload page has a "Fetch Douban info" button next to the Douban link field (next to the IMDb field when there is no Douban field). It works for your own uploads too:

1. Enter a link in the Douban or IMDb field. The Douban field also takes the bare numeric Douban ID.
2. Click the button. easy-upload fills in the subtitle, description, Douban and IMDb links, category and area. For TV shows it matches the season in the title, so fill in the title first.
3. Fields you already filled are kept. The Douban info goes at the top of the description, above what was there; if the description already has Douban info, nothing is added.
4. To fetch again with another link, click again. Whatever the button filled last time is replaced.

When the site's category dropdown also encodes resolution or medium ("Movie 1080p", "Movie 4K"), Douban cannot tell which one applies, so the category is left for you to pick.

### The "Export page config" button

On sites easy-upload cannot transfer to yet, a green `[EASY-UPLOAD]Export page config` button appears at the bottom right of the upload page. It is for adding new sites and can be ignored otherwise; see [[How to Add Unsupported Sites|How-to-Add-Unsupported-Sites]].

## Caveats

- Apart from music transfers between RED, Orpheus and DicMusic, music, music video and anime transfers are not fully supported; the category may stay empty.
- Descriptions on Chinese sites often carry images that are not screenshots (posters, group logos). easy-upload filters some of them, but some may remain after transferring to an international site; remove them by hand.
- Most international sites require full MediaInfo, which some Chinese torrents do not include. Add it yourself when transferring to an international site.
- Some Chinese sites have very irregular categories, so a few torrents may not get a category. Issues about these are welcome.

## FAQ

**The panel does not appear on the torrent page**

Check, in order: the script is enabled in your script manager; on Chrome or Edge, user scripts are allowed (installation step 1); the site can be a source; on Gazelle-style sites, the URL contains `torrentid=`.

**A site is missing from "One-click transfer"**

It may be unticked under "Enable sites for transfer", or the site may not support being a target yet (Target column of SUPPORTED.md).

**The upload page is not filled in**

Make sure you opened it by clicking the site name in the panel. If both the released and the development build are installed, disable one. Otherwise open the console with F12, look for easy-upload errors, and include them in an issue.

**A music upload was merged into the wrong torrent group**

Click "Wrong group? Upload as a new group" in the notice at the top of the upload page, or turn automatic merging off in the settings. When you open an issue, include the links to the source and target torrent groups and the console line `[easy-upload] existing music group lookup`.

**I want easy-upload to support a new site**

Issues requesting new sites are no longer accepted. If you have an account there, you can create the config yourself, test it and open a pull request; see [[How to Add Unsupported Sites|How-to-Add-Unsupported-Sites]].

**Anything else**

Open an [issue](https://github.com/xheiop/easy-upload/issues) or join the [Telegram group](https://t.me/+Ss_nJoAapvRhYTM1).
