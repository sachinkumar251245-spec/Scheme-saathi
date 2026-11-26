# Scheme Saathi — Version 4

**Beginner code with advanced features.** One single file: `index.html`.
Double-click it and it opens in your browser. No install, no internet needed.

---

## Features

| Feature | How it works |
|---|---|
| **32 schemes** | 25 central + 7 state, each with benefit, eligibility, documents and how to apply |
| **Search** | Searches the name, benefit, category, state and beneficiary group |
| **Category buttons** | Built automatically from the data (10 categories) |
| **State filter** | Pick a state and you get that state's schemes plus every All-India scheme |
| **For filter** | Farmer, student, woman, artisan, street vendor, worker, senior citizen, family |
| **Details popup** | Full information plus a link to the official website |
| **⭐ Save** | Saved in the browser, shown under the Saved tab |
| **Eligibility quiz** | Four questions, scored, top 6 schemes |
| **Sign in** | Demo for now; the Google/Firebase code is ready in a comment |
| **Mobile ready** | Everything stacks into one column on a phone |

---

## The three parts of the file

1. `<style>` — the design (colours, font sizes, layout)
2. `<body>` — what appears on the screen
3. `<script>` — the code, in `STEP 1` to `STEP 9` order

### Map of the script

| STEP | What it does |
|---|---|
| 1 | `schemes` — all the data (32 objects) |
| 2 | Small helpers — `getById`, save/load, `toggleSave` |
| 3 | `matchScheme()` + `searchSchemes()` — filters and search |
| 4 | `showCards()` — builds the card HTML |
| 5 | Category buttons, dropdowns, tabs, reset |
| 6 | `openDetails()` — the popup |
| 7 | `runQuiz()` — eligibility scoring |
| 8 | `signIn()` |
| 9 | `start()` — runs when the page opens |

---

## Adding a new scheme

Copy an entry at the end of the `schemes` list and change the values:

```js
{
  id: "my-scheme",
  name: "Scheme name",
  full: "Full official name",
  cat: "Agriculture",        // a new name here creates a new button automatically
  level: "Central",          // "Central" or "State"
  state: "All India",        // or a state such as "Maharashtra"
  who: ["farmer"],           // farmer, student, woman, artisan, vendor, worker, senior, family
  area: "both",              // "rural", "urban" or "both"
  maxIncome: 2.5,            // annual family income limit in lakh, 99 = no limit
  benefit: "What you get, in one line",
  desc: "Two sentences of explanation",
  eligibility: ["First condition", "Second condition"],
  docs: ["Aadhaar card", "Bank passbook"],
  apply: "Where and how to apply",
  url: "https://official-website.gov.in/"
}
```

The state dropdown and the quiz dropdown update themselves — nothing else to change.

---

## Changing colours or font size

At the top of `<style>`:
- `#111c33` — dark blue (header, hero, quiz panel)
- `#f97316` — orange (buttons, star)
- `#f4f6fa` — page background
- `body { font-size: 17px }` → change to `19px` to make everything bigger

---

## Real Google sign-in (Firebase)

The full method is written as a comment inside the `signIn()` function. Short version:

1. Create a project at <https://console.firebase.google.com>
2. **Authentication → Sign-in method → Google → Enable**
3. Copy the config from **Project settings → Your apps → Web**
4. Add two script tags before the closing body tag (from the Firebase CDN, version 10.12.2):

```html
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>
```

5. Inside `signIn()`:

```js
firebase.initializeApp({ apiKey: "...", authDomain: "...", projectId: "..." });

var provider = new firebase.auth.GoogleAuthProvider();

firebase.auth().signInWithPopup(provider).then(function (result) {
  var user = result.user;
  localStorage.setItem("userName", user.displayName);
  getById("signInBtn").innerText = "Hi, " + user.displayName;
});
```

The rest of the page stays exactly the same.

**Next step (optional):** to keep saved schemes in Firestore instead of the browser,
replace `localStorage` inside `getSavedList()` and `setSavedList()` with Firestore's
`getDoc` / `setDoc`. No other code needs to change, because everything reads and writes
through those two functions.

---

## Important

The information here is a plain-language summary for discovery, not an official
notification. Scheme rules and amounts change. Confirm on the scheme's official
website or on [India.gov.in](https://www.india.gov.in/) before applying.

This is not a government website. Applications are filed on the official portal.
