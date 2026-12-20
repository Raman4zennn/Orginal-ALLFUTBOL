# All-FutboL

All-FutboL is a responsive, framework-free football website built with HTML, CSS, and JavaScript. It brings fixtures, match details, clubs, competitions, news, language switching, favourites, and Nepal Football League information into one interface.

## Features

- Browse fixtures and results by date and competition
- View available match facts, lineups, statistics, and commentary
- Explore clubs and competitions and open their profiles
- Save favourite teams in browser storage
- Filter football news and transfer headlines
- Switch the interface between English and Nepali
- Browse Nepal Football League clubs and individual club profiles
- Use the interface across mobile, tablet, and desktop layouts

> The project does not invent unavailable match, player, or season information. Where data is not published, the relevant section explains that it is unavailable.

## Technology

- **HTML5** — page structure and content
- **CSS3** — layouts, responsive styles, themes, and animations
- **JavaScript** — data loading, rendering, filtering, translations, and browser storage
- **ESPN public endpoints** — primary football data source
- **football-data.org** — optional additional data source
- **RSS2JSON** — RSS feed loading

No package manager, framework, or build system is required.

## Getting Started

Run the project through a local web server. Fetching live data is more reliable from `http://localhost` than when HTML files are opened directly.

### Visual Studio Code with Live Server

1. Open the project folder in Visual Studio Code.
2. Install the **Live Server** extension.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

### Python HTTP server

From the project root:

```powershell
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

The project can also be deployed to a static web host because it consists of HTML, CSS, JavaScript, JSON, and image assets.

## Project Structure

```text
.
├── assets/
│   ├── footbal-icon.webp
│   └── README.txt
├── css/
│   ├── base.css
│   └── pages.css
├── data/
│   └── sample-real-snapshot.json
├── js/
│   ├── api.js
│   ├── config.js
│   ├── explore.js
│   ├── i18n.js
│   ├── match.js
│   ├── matches.js
│   ├── nepal-club.js
│   ├── nepal.js
│   ├── news.js
│   ├── profile.js
│   ├── storage.js
│   └── ui.js
├── index.html
├── matches.html
├── match.html
├── news.html
├── explore.html
├── profile.html
├── nepal-league.html
├── nepal-club.html
└── README.md
```

## Pages

| Page | Purpose |
| --- | --- |
| `index.html` | Home page, match centre, favourites, and featured Nepal Football League entry |
| `matches.html` | Fixtures and results with date and competition filters |
| `match.html` | Match facts, lineups, statistics, and commentary |
| `news.html` | Football news and transfer headlines |
| `explore.html` | Searchable club and competition directory |
| `profile.html` | Shared club or competition profile page |
| `nepal-league.html` | Nepal Football League overview and club directory |
| `nepal-club.html` | Individual Nepal Football League club profile |

## How It Works

### Match data

1. The user selects a date and competition.
2. `matches.js` passes the request to `api.js`.
3. ESPN public data is loaded, or football-data.org is used when configured.
4. `api.js` converts supported source data into the format used by the interface.
5. Match cards are grouped and rendered; successful responses are cached in browser storage.
6. Selecting a match opens `match.html` and the available match sections are displayed.

### Clubs and profiles

1. `explore.js` loads the club or competition directory.
2. Search text filters the available entries.
3. Profile links open `profile.html`.
4. `profile.js` reads the URL parameters and renders the matching information.
5. Favourite teams are stored locally and can appear on the home page.

### News

`news.js` reads feed addresses from `config.js`, loads RSS data through the configured RSS-to-JSON service, filters football and transfer headlines, and links results to the original publishers.

### Language and caching

`i18n.js` replaces elements marked for translation and persists the selected language. `storage.js` saves successful responses and favourite teams, checks cache freshness, and provides fallback saved data when a network request fails.

### Responsive interface

The styles use flexible grids, fluid widths, and media queries. At smaller widths, navigation becomes mobile-friendly and match, league, and club layouts adapt to narrower screens.

## Configuration

### Optional football-data.org integration

Open `js/config.js` and set a valid token in `apiKey`. If the field is empty, ESPN public data is used by default.

The token is stored in browser-visible JavaScript. This arrangement is suitable for a student demonstration, but a production website should keep private credentials on a secure backend.

### External services

The project uses or may use:

- ESPN public scoreboard, team, and match-summary endpoints
- Optional football-data.org API integration
- Sky Sports and BBC Sport RSS feeds through RSS2JSON
- Nepal Football League official information
- Remote Wikimedia Commons, Unsplash, and other external images

Live information may change or become unavailable because of source and network conditions.

## Nepal Football League Information

The Nepal Football League page presents announced season information as announced, rather than as an already-completed competition.

According to the currently documented official format:

- Season one includes ten clubs
- The proposed kick-off is in Kathmandu on 13 February 2027
- Kathmandu, Pokhara, Dhangadhi, and Biratnagar are host cities
- The format includes a double-leg league stage
- A proposed top-four playoff route is included
- Official match, squad, and season records should be added only after verified publication

## Testing

Manually verify changes involving:

- Page navigation and internal links
- JavaScript console errors
- Mobile and desktop layouts
- English and Nepali language switching
- Match, club, and news loading
- Cache fallback behaviour
- Mobile navigation
- Cursor and background behaviour

## Image and Content Credits

- Lionel Messi photograph: Wikimedia Commons, wonker, CC BY 2.0
- Cristiano Ronaldo photograph: Wikimedia Commons, AtilaTheHun, CC BY 2.0
- Stadium and match photographs: Unsplash, used as remote CSS backgrounds
- Custom football cursor: `assets/footbal-icon.webp`

Before public redistribution, verify the current licence and attribution requirements for every external image.
