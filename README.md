# Member 3 — Player Management & App Shell (UI)

## What is your feature? (Simple explanation for faculty)

> "I built two things: the player management system (how players are registered and listed), and the visual shell of the entire app — the navigation bar, the theme (dark/light mode), the global styles, and the file that wires all pages together into one working app."

---

## Your files at a glance

```
member3/
├── backend/
│   ├── routes/
│   │   └── playerRoutes.js       ← Player CRUD API endpoints
│   └── models/
│       ├── Player.js             ← What a "Player profile" looks like in the database
│       └── MatchPlayer.js        ← Links players to matches (shared with Member 2)
│
└── frontend/src/
    ├── App.js                    ← The master file: all routes and page structure
    ├── index.js                  ← Entry point — starts the React app
    ├── index.css                 ← All global styles, theme variables, dark/light mode
    ├── pages/
    │   └── Players.js            ← Page showing list of all players with stats links
    ├── components/
    │   └── Navbar.js             ← Top navigation bar, theme toggle, role badges
    └── utils/
        └── api.js                ← Axios setup — attaches auth token to every API call
```

---

## How each file works (plain language)

### Backend

**`routes/playerRoutes.js`**
Handles everything related to player profiles:

- **Create player** — Admin-only. Creates a Player profile linked to a User account. Stores sport type, team name, role (batsman/striker etc.), jersey number.
- **Get all players** — Returns every player in the database, sorted newest first. Used on the Players page.
- **Get player career stats** — Given a player's ID, fetches all their cricket match records and football match records from the stats tables, then adds them up to give career totals: total runs, total wickets (cricket) and total goals, total assists (football).

**`models/Player.js`**
Defines the Player profile. A Player is always linked to a User (Member 1's model) via their ID. A Player has: sport type, team name, role, jersey number, and who created them (the admin). When someone registers as a player through Member 1's register page, the backend also creates one of these Player records automatically.

**`models/MatchPlayer.js`**
This model appears in both Member 2 and Member 3's folder because both features use it. Member 2 uses it to manage match squads. Member 3 uses it to know which matches a player has been part of when calculating career stats. It links a Player to a Match with extra info: which team, starting or not, availability.

---

### Frontend

**`App.js`**
The most important frontend file — the master map of the entire app. It lists every single URL path (`/login`, `/dashboard`, `/matches/:id`, etc.) and says which page component loads at each path. It also wraps the whole app in `ThemeProvider` (Member 4) and `AuthProvider` (Member 1) so every page has access to theme and login state. It also wraps protected routes with `ProtectedRoute` (Member 1) so unauthorized users are redirected.

**`index.js`**
Just 6 lines. This is the very first JavaScript file that runs in the browser. It grabs the `<div id="root">` from the HTML, and mounts the entire React app inside it. Also applies the saved theme before the first render so there's no "flash" of wrong colors.

**`index.css`**
All the global visual styles for the entire app. Contains:
- CSS variables for both dark mode and light mode (colors, spacing, fonts)
- Base styles for buttons (`.btn`, `.btn-primary`, etc.)
- Card styles, form input styles, badge styles
- Table styles, spinner animation, toast animation, page fade animation
- The stat box design, empty state design
- The theme toggle button style

This one file controls how the whole app looks. Every component just uses the class names defined here.

**`pages/Players.js`**
Shows a list of all players in a table. Has filter buttons (All / Cricket / Football). For each player, it fetches their name from the public skills API (Member 4's `publicRoutes.js`) so a real name shows instead of a database ID. Admins see a "+ Add Player" button. All roles (admin, player, spectator) can see the table and click "View Stats →" to go to a player's stats page.

**`components/Navbar.js`**
The top bar visible on every page. Shows the GoSport logo, navigation links (different per role), a dark/light mode toggle button (☀️/🌙), the user's role badge, and a Logout button. For guests (not logged in) it only shows a Sign In button. Uses Member 4's `ThemeContext` to toggle the theme.

**`utils/api.js`**
A pre-configured Axios (HTTP request) instance. Every time any page makes an API call, it goes through this file. It automatically reads the JWT token from localStorage and adds it to the request header as `Authorization: Bearer <token>`. This means every team member's pages get authentication for free without writing extra code.

---

## How to explain it to faculty (30-second version)

> "My feature has two parts. First, the player management system — on the backend I wrote the API to list players and get their career stats. On the frontend I built the Players page where you can browse all players and filter by sport. Second, I built the app shell — the navigation bar, the dark and light mode system, all the global styles, and the `App.js` file that connects every page together. Without my files, the other three features would have no visual structure to sit inside."

---

## GitHub repo name suggestion
`gosport-players`
