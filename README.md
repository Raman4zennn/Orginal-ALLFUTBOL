# All-FutboL

All-FutboL is a responsive football website created with HTML, CSS and JavaScript. It provides football fixtures, match information, club and competition profiles, football news, language switching and a separate information page for the Nepal Football League.

The project does not use React, Vue, Angular or a JavaScript build system. It uses normal HTML pages, external CSS stylesheets and plain browser JavaScript.

## Project purpose

The website aims to place football information in one clear interface. Visitors can:

- Browse fixtures by date and competition.
- Open a match and view available facts, lineups, statistics and commentary.
- Explore football clubs and competitions.
- Save favourite teams in the browser.
- Read football news and transfer headlines from publisher feeds.
- Change the interface language between English and Nepali.
- Explore the announced Nepal Football League, its ten clubs and individual club pages.
- Use the website on mobile phones, tablets and desktop computers.

The project does not invent unavailable match, player or season information. When a fixture, squad or statistic is not available, the website displays an unavailable or not-published message.

## Technology used

### Programming languages

- **HTML5** creates the page structure, navigation, forms and content sections.
- **CSS3** provides layout, colours, spacing, glass-style panels, responsive design, hover effects and animations.
- **JavaScript** handles page loading, API requests, filtering, search, translations, local storage, rendering and cursor movement.

### Software and tools

- **Visual Studio Code** was used to write and organise the project files.
- **Google Chrome or Microsoft Edge** was used to open and test the website.
- **Live Server extension for VS Code** was used to run the project through a local web address.
- **Python 3 built-in HTTP server** was used as an alternative way to run the website locally.
- **Browser Developer Tools** was used to inspect layout, console errors and network requests.
- **Git** was used for version control and project source management.

No package manager or framework installation is required.

## Folder structure

```text
All_FUTBOL/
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

## HTML pages

### `index.html`

The home page contains:

- The All-FutboL header and navigation.
- The main title and project introduction.
- A clickable Nepal Football League feature card.
- The match-centre section.
- Date and competition filters.
- Favourite-team information.
- Project information and footer content.

### `matches.html`

This page provides the complete fixtures and results view. The visitor chooses a date and competition, and JavaScript requests or loads the related football records.

### `match.html`

This page opens after selecting a fixture. The URL contains the match ID and, for ESPN results, the competition information. JavaScript reads the URL parameters and displays the available match facts, lineups, statistics and commentary in tabbed sections.

### `news.html`

This page loads football publisher feeds. JavaScript filters news into categories, searches headlines and creates links back to the original publishers.

### `explore.html`

This page contains a searchable club and competition directory. Teams and competitions can be opened into profile pages. A team can also be saved as a favourite.

### `profile.html`

This shared profile page displays club or competition information. JavaScript checks whether the URL requests a team or a competition and renders the matching profile.

### `nepal-league.html`

This page gives the Nepal Football League its own complete section. It contains:

- League overview facts.
- Fixture-format information.
- Club cards.
- Club search and selection.
- Player and season-stat availability messages.
- Links to the official league and club websites.

### `nepal-club.html`

This page opens when a Nepal League club is selected. It reads the club ID from the page URL and displays club identity, location, nickname and achievements.

## CSS files

### `css/base.css`

This file controls the shared design across every page:

- Page colours and root variables.
- Fonts and text styles.
- Header and navigation.
- Buttons and form controls.
- Glass-style panels.
- Page backgrounds.
- The football mouse cursor.
- Scroll reveal animations.
- Responsive header and mobile behaviour.

### `css/pages.css`

This file controls page-specific layouts:

- Match cards and team rows.
- Match-centre tabs.
- News cards.
- Club directory cards.
- Team profiles.
- The Nepal League feature and club grid.
- Mobile layouts for the match and league sections.

## JavaScript files

### `js/config.js`

Stores the public website configuration, including API settings, cache duration and news feed addresses.

### `js/api.js`

Connects the website to football data sources. It:

- Builds requests to ESPN public endpoints.
- Builds optional football-data.org requests.
- Converts ESPN event data into the format used by the page.
- Loads match scores, team lists and match summaries.
- Supplies clear error values when a network request fails.

### `js/storage.js`

Controls browser local storage. It:

- Saves successful API responses.
- Reads cached data.
- Checks whether cached data is still fresh.
- Stores the user's favourite teams.
- Stores the selected language and background sequence.

### `js/ui.js`

Contains shared functions for:

- Finding HTML elements.
- Escaping text before it is inserted into the page.
- Formatting dates.
- Creating match and club cards.
- Opening and closing mobile navigation.
- Changing backgrounds across page visits.
- Running the football-ball mouse follower.
- Starting scroll reveal animations.

### `js/matches.js`

Runs `matches.html` and the match section on the home page. It reads the selected date and competition, loads matches, renders fixture groups and restores cached results when necessary.

### `js/match.js`

Reads the match ID from `match.html`, requests or restores the match, and creates the Facts, Lineups, Stats and Commentary sections.

### `js/explore.js`

Loads the club or competition directory, receives search input and creates profile links. It also attaches favourite-team buttons to team cards.

### `js/profile.js`

Uses URL parameters to identify a club or competition and renders its profile. Missing information is clearly marked as unavailable.

### `js/news.js`

Loads RSS news, removes unwanted HTML, filters transfer and regular football headlines and displays publisher links.

### `js/i18n.js`

Stores English and Nepali translations. When a language button is selected, JavaScript translates marked elements and saves the language in local storage.

### `js/nepal.js`

Stores the ten Nepal League club records and controls the league tabs for fixtures, clubs, players and achievements.

### `js/nepal-club.js`

Reads a club ID from `nepal-club.html` and displays that club's location, nickname and known achievements.

## Assets and data

### `assets/footbal-icon.webp`

This is the custom football image used by the animated mouse follower. JavaScript shows the image as a smooth cursor replacement on fine-pointer devices.

### `assets/README.txt`

Records the purpose of the asset folder and image/background usage notes.

### `data/sample-real-snapshot.json`

Contains an archived real football result. It is separate from live match loading and is not presented as a current fixture or score.

## How the website works

### Page loading

1. The browser opens an HTML page.
2. The page loads `css/base.css` and `css/pages.css`.
3. JavaScript files in the HTML `<head>` are loaded with `defer`.
4. Shared JavaScript creates the navigation, language controls, cursor follower and scroll animations.
5. The page-specific JavaScript reads controls and requests or renders data.

### Match workflow

1. The user opens the home page or matches page.
2. JavaScript sets today's date in the date field.
3. The user chooses a date and competition.
4. `matches.js` sends the request through `api.js`.
5. ESPN public scoreboard data is loaded or football-data.org is used when configured.
6. Data is converted into a common match format.
7. `matches.js` groups the matches by competition and creates the fixture cards.
8. Successful responses are saved in browser local storage.
9. Selecting a match opens `match.html?id=...&source=...&league=...`.
10. `match.js` reads the URL, loads the complete match where available and creates the match tabs.

### Club workflow

1. The user opens `explore.html`.
2. `explore.js` loads teams or competitions.
3. Search text is compared with club or league names.
4. The matching result receives a link to `profile.html`.
5. `profile.js` reads the team or competition ID from the URL.
6. The profile page shows available club or competition information.
7. Favourite teams are saved in local storage and appear on the home page.

### News workflow

1. `news.js` reads the RSS feed addresses from `config.js`.
2. RSS data is requested through the configured RSS-to-JSON service.
3. The returned headlines are filtered for football and transfer categories.
4. Search input further filters the article cards.
5. Every result links to the original publisher.

### Nepal League workflow

1. The user selects the Nepal Football League card on the home page.
2. The browser opens `nepal-league.html`.
3. `nepal.js` renders club cards and league tabs.
4. The user chooses Fixtures, Clubs, Players or Stats.
5. Fixture and season details are shown only when officially available.
6. Selecting a club opens `nepal-club.html?id=club-name`.
7. `nepal-club.js` reads the ID and displays the matching club profile.

### Language workflow

1. The user presses EN or NP.
2. `i18n.js` finds elements marked for translation.
3. It replaces the visible text with the selected language.
4. The preference is saved in browser local storage.
5. The preference is reused on every page.

### Cache workflow

1. A successful network response is stored with a timestamp.
2. The next visit checks whether the cached data is fresh.
3. Fresh data is displayed immediately.
4. Refreshing clears or bypasses the cached match request.
5. When a request fails, the page checks for an older saved response.
6. Saved data is shown with a saved-time message.

### Background and cursor workflow

1. `ui.js` reads the saved background sequence value.
2. It assigns one of the stadium or football-player themes to the body.
3. The next number in the sequence is saved for the next page load or navigation.
4. CSS applies a light blue overlay so content remains readable.
5. On a mouse-controlled screen, JavaScript creates a 46-pixel ball cursor.
6. The cursor smoothly follows the mouse position.
7. It scales or rotates while hovering over interactive elements or pressing the mouse.
8. Touch devices keep normal touch behaviour.

## Responsive design

The CSS uses flexible grids, flexible widths and media queries. At smaller screen widths:

- Navigation becomes a mobile menu.
- Match and league grids become one column.
- Club cards stack vertically.
- Match rows use smaller spacing.
- Text and controls remain usable.

## How to run the project

Do not rely only on double-clicking the HTML files. Fetching live data may require a local web server.

### Method 1: VS Code Live Server

1. Open the project folder in Visual Studio Code.
2. Install the Live Server extension.
3. Right-click `index.html`.
4. Select **Open with Live Server**.
5. Use the local address shown by Live Server.

### Method 2: Python HTTP server

Open a terminal in the project folder and enter:

```powers
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

The project can also be hosted by a static website host because it only contains HTML, CSS, JavaScript, JSON and image files.

## External data and image sources

- ESPN public scoreboard, team and match-summary endpoints.
- Optional football-data.org API integration.
- Sky Sports and BBC Sport RSS feeds through RSS2JSON.
- Nepal Football League official website for announced league and club information.
- Wikimedia Commons player photographs.
- Unsplash stadium and football photographs.

Live information can change or fail. Published availability and network access affect what the website can display.

## Nepal Football League information

The Nepal Football League page presents the announced season information as announced, not as an already-played competition. The official format, as published on `nfl.com.np`, includes:

- Ten clubs in season one.
- A planned kick-off in Kathmandu on 13 February 2027.
- Kathmandu, Pokhara, Dhangadhi and Biratnagar as host cities.
- A double-leg league format.
- A proposed top-four playoff route.
- 90 regular-season matches plus a proposed playoff path.

Official player squads and completed match records are not invented. They should be added only after the league publishes verified fixtures, player lists and results.

## Optional football-data.org setup

Open `js/config.js` and place a valid token in `apiKey`. If the field is empty, the project uses ESPN public data by default.

The token is stored in browser-visible JavaScript. This setup is suitable for a student demonstration. A production website should place any private API key on a secure backend server.

## Testing and verification

During development, the project was checked for:

- Page navigation and broken links.
- JavaScript syntax in browser Developer Tools.
- Mobile and desktop layouts.
- English and Nepali language switching.
- Match, club and news loading.
- Cached-data fallback behaviour.
- Football cursor movement and hover behaviour.
- Page reload and page-navigation backgrounds.

## Image credits

- Lionel Messi photograph: Wikimedia Commons, wonker, CC BY 2.0.
- Cristiano Ronaldo photograph: Wikimedia Commons, AtilaTheHun, CC BY 2.0.
- Stadium and match photographs: Unsplash, used as remote CSS backgrounds.
- Custom football cursor: `assets/footbal-icon.webp`.

Before public redistribution, verify the current licence and attribution requirements of every external image.
#   O r g i n a l - A L L F U T B O L  
 