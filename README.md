# Gibwork Launch Day — Desktop UI Bug Audit

A structured, reproducible **Desktop-only UI bug report** for `https://gib.work`, covering **11 distinct visual and layout defects** observed in Google Chrome on Windows 11 across Desktop resolutions (`1920x1080`, `1440x900`, `1280x800`, `1024x768`).

- **Spreadsheet Version:** [`gibwork-ui-bugs.csv`](./gibwork-ui-bugs.csv)
- **Annotated Screenshots:** [`./screenshots/`](./screenshots/)

---

## Scope & Environment

- **Device & OS:** Computer (Windows 11 Desktop)
- **Browser:** Google Chrome / Chromium Desktop
- **Viewports Tested:** `1920x1080`, `1440x900`, `1280x800`, `1024x768`
- **Focus:** Strictly visual/layout UI defects (broken assets, text clipping/truncation, element overlap, form validation styling, low-contrast disabled/faded text, missing navigation chrome, and responsive layout issues).

---

## Executive Summary

| Bug ID | Severity | Category | Page / Screen | Viewport | Defect Summary | Screenshot |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **BUG-01** | High | Broken Image / Asset | My Bounties (`/bounties`) | `1440x900` | App Store & Google Play icons render blank inside `"You need a wallet"` card | [BUG-01.png](./screenshots/BUG-01.png) |
| **BUG-02** | High | Text Clipping / Overflow | Home Search Dropdown (`/`) | `1440x900` | Search autocomplete clips `"30 USDC"` subtitle vertically at sticky footer | [BUG-02.png](./screenshots/BUG-02.png) |
| **BUG-03** | High | Form Validation / Low Contrast | Edit Profile Modal (`/phuonganh160268`) | `1440x900` | Untouched diacritic name shows immediate red error border & pale disabled Save button | [BUG-03.png](./screenshots/BUG-03.png) |
| **BUG-04** | Medium | Element Overlap / Responsive | Account Settings (`/account/profile`) | `1024x768` | Floating Messaging dock overlaps Settings card below `"Save Changes"` | [BUG-04.png](./screenshots/BUG-04.png) |
| **BUG-05** | Medium | Broken Styling / Missing Nav | 404 Error Page (`/u/gibwork`) | `1440x900` | `"Back to Home"` renders borderless/unstyled & global top header disappears | [BUG-05.png](./screenshots/BUG-05.png) |
| **BUG-06** | High | Text Clipping / Broken Layout | Bounty Detail (`/bounty/7bfb8aeb-...`) | `1440x900` | Collapsed description slices bullet dot & ascenders horizontally above `"Show more"` | [BUG-06.png](./screenshots/BUG-06.png) |
| **BUG-07** | Medium | Typography / Low Contrast | Create Bounty (`/create`) | `1440x900` | Title uses 4-dot ellipsis (`....`) typo & disabled `"Next"` button has low contrast | [BUG-07.png](./screenshots/BUG-07.png) |
| **BUG-08** | High | Element Overlap / Responsive | Create Bounty (`/create`) | `1024x768` | Expanded Messaging panel covers `"Require an application"`, `"Structured form"` & footer | [BUG-08.png](./screenshots/BUG-08.png) |
| **BUG-09** | High | Broken Loading / Overlap | Bounty Detail (`/bounty/d321ae8f-...`) | `1024x768` | Stuck sidebar skeleton card overlapped by Messaging dock + faded `"Bounty Description"` | [BUG-09.png](./screenshots/BUG-09.png) |
| **BUG-10** | High | Text Clipping / Overlap | Referrals (`/referrals`) | `1024x768` | Payout ticker clips usernames/avatars at both edges + Messaging overlaps `"Your referrals"` | [BUG-10.png](./screenshots/BUG-10.png) |
| **BUG-11** | Medium | Text Truncation / Layout | Creator Profile (`/gibwork`) | `1440x900` | Right `Activity` sidebar hard-truncates bounty titles while left column sits blank | [BUG-11.png](./screenshots/BUG-11.png) |

---

## Detailed Bug Reports

### BUG-01 — Missing App Store & Google Play Icons in `"You need a wallet"` Sidebar Card
- **Page / Screen:** My Bounties (`/bounties`)
- **URL & Navigation Path:** `https://gib.work/bounties` (Header Account Menu -> `Bounties`)
- **Device & Browser:** Windows 11 Desktop, Google Chrome (`1440x900`)
- **What Looks Visually Wrong:** Inside the `"You need a wallet"` sidebar card on `/bounties` (and `/submissions`), both the `"DOWNLOAD ON THE App Store"` and `"GET IT ON Google Play"` buttons render blank white space inside their `28x28` icon slots (`/images/appstore.png` and `/images/google-play.png` fail to render visually, unlike on the Home feed).
- **Reproduction Steps:**
  1. Sign in to `gib.work` on Desktop Chrome (`1440x900`).
  2. Open the top-right Account menu and click `Bounties` (`/bounties`).
  3. Inspect the `"You need a wallet"` card in the right sidebar next to the QR code.
- **Annotated Screenshot:**  
  ![BUG-01](./screenshots/BUG-01.png)  
  Direct link: https://raw.githubusercontent.com/TranDuy-eth/gibwork-launch-day-ui-audit/main/screenshots/BUG-01.png

---

### BUG-02 — Search Autocomplete Dropdown Vertically Clips `"30 USDC"` Subtitle at Sticky Footer
- **Page / Screen:** Home Feed — Global Search Dropdown (`/`)
- **URL & Navigation Path:** `https://gib.work/` (Top Navigation Bar -> `"Search people and bounties"` input)
- **Device & Browser:** Windows 11 Desktop, Google Chrome (`1440x900`)
- **What Looks Visually Wrong:** When typing a query in the top search combobox, the fixed-height listbox clips the 7th result (`"Invite a UGC Creator to Gibwork and Get a Reply — Round 2"`) directly through the middle of its `"30 USDC"` subtitle at the top edge of the `"View search results"` footer.
- **Reproduction Steps:**
  1. Open `https://gib.work/` in Desktop Chrome (`1440x900`).
  2. Click the `"Search people and bounties"` input in the top bar.
  3. Type `gi` and inspect the bottom item above `"View search results"`.
- **Annotated Screenshot:**  
  ![BUG-02](./screenshots/BUG-02.png)  
  Direct link: https://raw.githubusercontent.com/TranDuy-eth/gibwork-launch-day-ui-audit/main/screenshots/BUG-02.png

---

### BUG-03 — Edit Profile Modal Shows Immediate Error Border & Low-Contrast Disabled Save Button for Untouched Diacritic Name
- **Page / Screen:** User Profile — Edit Profile Modal (`/phuonganh160268`)
- **URL & Navigation Path:** `https://gib.work/phuonganh160268` (Account Menu -> `Profile` -> `Edit Profile` button)
- **Device & Browser:** Windows 11 Desktop, Google Chrome (`1440x900`)
- **What Looks Visually Wrong:** Opening `Edit Profile` with an untouched pre-filled name containing Latin diacritics (`"Duy Trần Quang"`) immediately renders the `Name` input with a red error border and error message (`"Name can only contain letters, spaces, dots, hyphens, and apostrophes"`), alongside a low-contrast pale-green disabled `"Save Changes"` button.
- **Reproduction Steps:**
  1. Sign in with an account whose display name includes Latin diacritics.
  2. Navigate to `Profile` -> click `Edit Profile`.
  3. Observe the `Name` field error styling and disabled `"Save Changes"` button before any user edit.
- **Annotated Screenshot:**  
  ![BUG-03](./screenshots/BUG-03.png)  
  Direct link: https://raw.githubusercontent.com/TranDuy-eth/gibwork-launch-day-ui-audit/main/screenshots/BUG-03.png

---

### BUG-04 — Floating Messaging Dock Overlaps Profile Settings Card Below `"Save Changes"` at `1024x768`
- **Page / Screen:** Account Settings — Profile (`/account/profile`)
- **URL & Navigation Path:** `https://gib.work/account/profile` (Account Menu -> `Settings` -> `Profile`)
- **Device & Browser:** Windows 11 Desktop, Google Chrome (`1024x768`)
- **What Looks Visually Wrong:** At `1024x768`, the fixed bottom-right `Messaging` dock overlaps the bottom-right corner and border of the Profile Settings card directly beneath the `"Save Changes"` button (and covers `"Save Changes"` when expanded).
- **Reproduction Steps:**
  1. Set Desktop Chrome viewport to `1024x768`.
  2. Open Account Menu -> `Settings` (`/account/profile`).
  3. Inspect the bottom-right corner of the Settings card where the `Messaging` dock sits.
- **Annotated Screenshot:**  
  ![BUG-04](./screenshots/BUG-04.png)  
  Direct link: https://raw.githubusercontent.com/TranDuy-eth/gibwork-launch-day-ui-audit/main/screenshots/BUG-04.png

---

### BUG-05 — 404 Error Page Renders Unstyled Borderless `"Back to Home"` Button & Drops Global Header
- **Page / Screen:** 404 Error Page (`/u/gibwork`)
- **URL & Navigation Path:** `https://gib.work/u/gibwork` (Direct URL navigation)
- **Device & Browser:** Windows 11 Desktop, Google Chrome (`1440x900`)
- **What Looks Visually Wrong:** On the 404 page, the secondary `"Back to Home"` button renders with no visible border, background fill, or button frame—appearing as plain unstyled text next to the solid black `"Go back"` pill—while the global top navigation bar is completely absent.
- **Reproduction Steps:**
  1. Navigate directly to `https://gib.work/u/gibwork` in Desktop Chrome (`1440x900`).
  2. Inspect the top of the page (missing header) and the `"Back to Home"` action next to `"Go back"`.
- **Annotated Screenshot:**  
  ![BUG-05](./screenshots/BUG-05.png)  
  Direct link: https://raw.githubusercontent.com/TranDuy-eth/gibwork-launch-day-ui-audit/main/screenshots/BUG-05.png

---

### BUG-06 — Collapsed Bounty Description Slices Bullet Dot & Text Ascenders Horizontally Above `"Show more"`
- **Page / Screen:** Bounty Detail (`/bounty/7bfb8aeb-560c-41ae-9dc8-70f65326b59f`)
- **URL & Navigation Path:** `https://gib.work/bounty/7bfb8aeb-560c-41ae-9dc8-70f65326b59f` (Search / Explore -> `"Invite a UGC Creator to Gibwork and Get a Reply — Round 2"`)
- **Device & Browser:** Windows 11 Desktop, Google Chrome (`1440x900`)
- **What Looks Visually Wrong:** In the collapsed bounty description card under `"Who to look for"`, the fixed max-height cut-off slices a bullet dot and letter ascenders horizontally right above the `"Show more"` divider, leaving broken 2px pixel fragments.
- **Reproduction Steps:**
  1. Open `https://gib.work/bounty/7bfb8aeb-560c-41ae-9dc8-70f65326b59f` in Desktop Chrome (`1440x900`).
  2. Look directly beneath the `"Who to look for"` heading above `"Show more"`.
- **Annotated Screenshot:**  
  ![BUG-06](./screenshots/BUG-06.png)  
  Direct link: https://raw.githubusercontent.com/TranDuy-eth/gibwork-launch-day-ui-audit/main/screenshots/BUG-06.png

---

### BUG-07 — Post Bounty Form Has 4-Dot Ellipsis Placeholder Typo & Low-Contrast Disabled `"Next"` Button
- **Page / Screen:** Create Bounty — Step 1 (`/create`)
- **URL & Navigation Path:** `https://gib.work/create` (Top Navigation Bar -> `+ Post Bounty`)
- **Device & Browser:** Windows 11 Desktop, Google Chrome (`1440x900`)
- **What Looks Visually Wrong:** The bounty title input uses an inconsistent four-dot ellipsis (`"Create a bounty for...."`) that clashes with the three-dot ellipsis (`"Describe your bounty here..."`) directly below it, while the disabled `"Next"` button on the right pairs white text with a pale washed-out green fill.
- **Reproduction Steps:**
  1. Click `+ Post Bounty` in the top navigation bar (`/create`) at `1440x900`.
  2. Inspect the title input placeholder `"Create a bounty for...."` and the disabled `"Next"` button.
- **Annotated Screenshot:**  
  ![BUG-07](./screenshots/BUG-07.png)  
  Direct link: https://raw.githubusercontent.com/TranDuy-eth/gibwork-launch-day-ui-audit/main/screenshots/BUG-07.png

---

### BUG-08 — Expanded Messaging Dock Completely Covers `"Require an application"`, `"Structured form"` & Footer on `/create`
- **Page / Screen:** Create Bounty — Step 1 (`/create`)
- **URL & Navigation Path:** `https://gib.work/create` (Top Navigation Bar -> `+ Post Bounty` -> Click `Messaging` dock)
- **Device & Browser:** Windows 11 Desktop, Google Chrome (`1024x768`)
- **What Looks Visually Wrong:** At `1024x768`, expanding the bottom-right `Messaging` panel completely covers the `"Require an application"` toggle card, the `"Structured form"` toggle card, and the footer links (`Docs`, `Terms`, `Privacy`, `Support`), making them inaccessible while Messaging is open.
- **Reproduction Steps:**
  1. Set Desktop Chrome viewport to `1024x768` and navigate to `https://gib.work/create`.
  2. Click the bottom-right `Messaging` bar to expand it.
  3. Observe the right sidebar cards and footer being occluded.
- **Annotated Screenshot:**  
  ![BUG-08](./screenshots/BUG-08.png)  
  Direct link: https://raw.githubusercontent.com/TranDuy-eth/gibwork-launch-day-ui-audit/main/screenshots/BUG-08.png

---

### BUG-09 — Stuck Sidebar Skeleton Card Overlapped by Messaging Dock + Low-Contrast `"Bounty Description"` Fade
- **Page / Screen:** Bounty Detail (`/bounty/d321ae8f-34f0-4c2f-b6ef-af7773d096ba`)
- **URL & Navigation Path:** `https://gib.work/bounty/d321ae8f-34f0-4c2f-b6ef-af7773d096ba` (Explore / Creator Profile -> `"Create an X Thread About the Gibwork Mobile App Bounty"`)
- **Device & Browser:** Windows 11 Desktop, Google Chrome (`1024x768`)
- **What Looks Visually Wrong:** At `1024x768` scrolled down, the bottom-right payout sidebar card remains stuck as grey skeleton placeholder bars while being overlapped by the collapsed `Messaging` dock; simultaneously, the `"Bounty Description"` heading on the left fades to low-contrast grey right above `"Show more"`.
- **Reproduction Steps:**
  1. Open `https://gib.work/bounty/d321ae8f-34f0-4c2f-b6ef-af7773d096ba` at `1024x768`.
  2. Scroll down to `Requirements` and `Comments`.
  3. Observe the stuck skeleton card behind the `Messaging` dock and the faded `"Bounty Description"` heading.
- **Annotated Screenshot:**  
  ![BUG-09](./screenshots/BUG-09.png)  
  Direct link: https://raw.githubusercontent.com/TranDuy-eth/gibwork-launch-day-ui-audit/main/screenshots/BUG-09.png

---

### BUG-10 — Referral Payout Ticker Clips Usernames/Avatars Mid-Character & Messaging Dock Overlaps `"Your referrals"`
- **Page / Screen:** Referrals (`/referrals`)
- **URL & Navigation Path:** `https://gib.work/referrals` (Account Menu -> `Referrals`)
- **Device & Browser:** Windows 11 Desktop, Google Chrome (`1024x768`)
- **What Looks Visually Wrong:** The horizontal referral payout ticker abruptly clips avatars and usernames mid-character at both left and right edges without a smooth mask (`"ametax received $0.50"` on the left, `"@imazuddinraihan5511 r"` on the right), while at the bottom the collapsed `Messaging` dock overlaps the `"Your referrals / Activity"` card.
- **Reproduction Steps:**
  1. Set Desktop Chrome viewport to `1024x768` and open `https://gib.work/referrals`.
  2. Inspect both edges of the live payout ticker above `Link` and the bottom-right `"Your referrals"` card.
- **Annotated Screenshot:**  
  ![BUG-10](./screenshots/BUG-10.png)  
  Direct link: https://raw.githubusercontent.com/TranDuy-eth/gibwork-launch-day-ui-audit/main/screenshots/BUG-10.png

---

### BUG-11 — Creator Profile `Activity` Sidebar Hard-Truncates Bounty Titles While Left Main Column Sits Empty
- **Page / Screen:** Creator Profile (`/gibwork`)
- **URL & Navigation Path:** `https://gib.work/gibwork` (Bounty Detail -> Click creator `@gibwork`)
- **Device & Browser:** Windows 11 Desktop, Google Chrome (`1440x900`)
- **What Looks Visually Wrong:** Inside the narrow `335px` right-hand `Activity` sidebar, single-line CSS ellipsis hard-truncates bounty titles (`"Create an X Thread About the Gibwork Mobil..."`, `"Create a UGC Video Bounty for the Gibwork ..."`), even though the wide main column on the left sits completely blank below the profile header card.
- **Reproduction Steps:**
  1. Navigate to `https://gib.work/gibwork` in Desktop Chrome (`1440x900`).
  2. Inspect the right-hand `Activity` panel alongside the empty left column below the profile header.
- **Annotated Screenshot:**  
  ![BUG-11](./screenshots/BUG-11.png)  
  Direct link: https://raw.githubusercontent.com/TranDuy-eth/gibwork-launch-day-ui-audit/main/screenshots/BUG-11.png
