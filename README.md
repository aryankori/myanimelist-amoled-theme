# MyAnimeList AMOLED Theme

A dark theme for MyAnimeList (MAL) with a pure black background and cyan links, for the Stylus browser extension.

![An anime page on MyAnimeList with the theme applied](docs/screenshot.png)

A real screenshot from 22 December 2026. The white areas are parts of the site that the theme does not cover yet, see [Status](#status).

## Why it exists

MyAnimeList is mostly white and blue, which is bright at night. On an OLED or AMOLED screen, pure black pixels are switched off, so a true black page is also darker than a dark grey one. This theme recolours the site with one CSS file that you can read and edit.

## Install

1. Install Stylus for [Chrome](https://chrome.google.com/webstore/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne) or [Firefox](https://addons.mozilla.org/en-US/firefox/addon/styl-us/).
2. Open [style.css](https://raw.githubusercontent.com/aryankori/myanimelist-amoled-theme/main/style.css) and copy all of it.
3. Click the Stylus icon, choose **Manage**, then **Write new style**.
4. Paste the CSS and give the style a name.
5. Under **Applies to**, choose **URLs on the domain** and enter `myanimelist.net`.
6. Click **Save** and open [MyAnimeList](https://myanimelist.net/).

## Usage

Once saved, the theme applies to every page on the site. Turn it on or off from the Stylus icon.

To change the colours, edit the variables at the top of `style.css`. These are the main ones:

| Variable | Default | Used for |
|---|---|---|
| `--bg-0` | `#000` | Page background |
| `--bg-1` | `#07090a` | Header, tables, sidebar |
| `--bg-2` | `#0d1012` | Cards, inputs, buttons |
| `--fg-1` | `#e6e8eb` | Main text |
| `--fg-2` | `#a7adb4` | Secondary text |
| `--accent` | `#00e5ff` | Links and buttons |

For example, for purple links instead of cyan:

```css
--accent: #b388ff;
```

Watching, completed, on-hold and dropped entries, and scores from 1 to 10, have their own colours further down in the file.

## Project structure

```text
style.css         the theme
docs/             screenshot
AI_POLICY.md      rules for AI generated pull requests
README.md         this file
```

## Tests

No automated tests yet.

## Tech stack

- CSS, applied with the Stylus browser extension

## Status

experiment. Backgrounds, text, links and inputs are themed. MyAnimeList has changed since the CSS was written, and these problems showed up when it was checked on 22 December 2026:

- The top bar, the page tabs and the score box on anime pages are still white.
- Some text on anime pages, such as rank and popularity, is dark on dark.
- The table on the Top Anime page is squeezed into narrow columns.

Fixes are welcome as issues or pull requests.

## Licence

MIT, see [LICENSE](LICENSE).
