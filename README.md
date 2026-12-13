# AISG Lunch Picker

Static lunch picker for Luca and Noah.

## One-meal reviews

The selection screen shows one meal at a time with independent controls for both children. Each chooses no, or yes followed by 1–5 stars. Yes without a star remains visibly unfinished; the app does not invent a rating. Previous/next controls and per-week progress let the family return later. Details, nutrition, allergens, source menus and voice reading remain available.

Within a week, the same normalized main-course title and set is shown once. All actual serving dates remain attached to it, and a deliberate review applies to each occurrence. Side-dish differences remain visible in the expanded details. Existing date-specific favorites stay unchanged until the user rates the grouped meal; differing old choices are flagged instead of being silently merged.

Existing favorites and parent-confirmed arrangements are preserved under the original weekly keys and meal IDs. A verbatim snapshot is saved under `aisg-lunch-before-reviews-v5` before the first state write. Old favorites are shown as yes with stars pending. Explicit reviews live in `reviews.kid1` / `reviews.kid2` as `{ want: boolean, stars: null | 1..5 }`, while the original `picks` lists remain available for compatibility. The position in the review flow is local to each device and week.

Reviews use the same encrypted per-child/per-meal sync field as previous favorites, with optional `reviewed` and `stars` values. No backend or family-code change is needed. A first-time device import fills missing fields and lets deliberate local reviews upgrade legacy cloud likes without a rating, while protecting existing cloud reviews and rejections from stale imports. Old app versions can still read yes/no; all family devices should reload to use and edit star reviews.

Results keep all same-date combinations and show each child's rating. Combinations within a date sort by combined stars descending; unstarred old favorites remain labelled as pending. No weekly arrangement is chosen automatically. A changed review does not erase an existing final arrangement; the result asks the parent to recheck it, choose another pair, or explicitly clear it. These are household arrangements, not submitted Aden Food orders.

`node tests/reviews.cjs` checks the old service-worker upgrade, preservation of all five weeks, repeated-course serving dates, yes/no/star controls, ranking, real encrypted sync using a synthetic family, concurrent edits, offline replay, clearing, export and phone/iPad layout. `node tests/reviews.cjs --live` checks the published app. The browser test currently uses the workstation's bundled Playwright and installed Edge. It never uses a real family code.

## Automatic family synchronization

Already connected devices resume sync as soon as the app opens. To add a device, open “更多與同步 → 家庭同步設定” on a connected device, copy “複製家庭專用連結”, then open that link once on the new device. The app connects automatically and remembers the connection. A device with existing local choices asks whether to merge those choices. A device already connected to a different family keeps that connection. Use “首次啟用家庭同步” only when setting up the first device of a new family.

Existing weekly keys, meal IDs, and family connections retain their format. The app backs up local records before the first merge. A local final choice imports only if the family record has no final choice for that week. Reviews and confirmed arrangements sync every few seconds while the app is visible, with a durable outbox for offline updates.

The link's client-only URL fragment carries the existing encryption and access secret. The app removes the fragment after reading it, and the server receives encrypted records and a distinct authorization token. Share the link only with family members. `sync-config.js` contains only the public service URL. Never put access secrets, administrative credentials, or encryption keys in source.

The service source and schema are maintained separately in the task's `output/lunch-sync-service` checkout. The frontend's pre-sync backup is `aisg-lunch-before-family-sync-v4`. Export choices downloads weekly records only, excluding sync codes and credentials. Disconnect keeps local choices. Storage remains local-only until a family is created or joined.

## Weekly Results

Children can rate multiple meals they like. Results include every combination in which Luca and Noah each want one meal on the same calendar date, whether the meals are identical or different. Options are grouped by date and always display both children, their ratings, and one portion each. The parent confirms at most one pair per week; choosing another pair replaces that week's final decision without changing either child's reviews. No pair is selected automatically. Copy result includes only the confirmed weekly pair and its ratings.

This results update keeps all existing meal IDs, weekly storage keys, picks and compatible parent choices. On first load, a verbatim snapshot of existing weekly state is saved under `aisg-lunch-backup-weekly-results-v3` before any state writes. Rendering results does not remove saved choices.

## Local Use

Run:

```powershell
node serve.mjs 8081
```

Open:

```text
http://127.0.0.1:8081/
```

## Menu Updates

The menu includes five November 2026 menu weeks (56 lunch sets), December 7–11, 2026 (14 lunch sets), and four January 2027 menu weeks (Jan 4–29, 59 lunch sets). Each week links to its original menu image. Use the week selector to switch weeks. Luca, Noah, and parent choices are stored separately for each week. Earlier August choices remain in browser storage under their previous key.

- November 2: Schoolwide PD (no class).
- November 26: Thanksgiving festival menu plus a vegetarian set.
- November 27: Thanksgiving holiday.
- November 30: Monday only. No meals were supplied for December 1–4.
- December 11: combined Christmas set and a vegetarian set.
- January 29, 2027: combined Chinese New Year set and a vegetarian festival set.

`menu-data.js` holds `MENU_WEEKS` and `ALL_MENU_ITEMS`. Keep each meal ID unique by date and set. Source images live in `assets/source/`; AI-generated realistic food images live in `assets/food/` and are labelled as AI food visualizations.

Nutrition and allergens follow the source as printed. Nov 6 Western nutrition repeats Nov 3 Western values in the source; Nov 18 Western has 343 kcal in English and 341 kcal in Chinese (English value displayed); Jan 21, 2027 Vegetarian has 2.8g fat in English and 0.1g in Chinese (English value displayed). No soup is listed for Nov 25 Asian or Western. Card notes and source links preserve these details for review. Food imagery was replaced with individual photorealistic food images, compressed to WebP; images show menu concepts rather than actual school servings. The storage keys and meal IDs are unchanged, preserving saved picks. Chinese text is normalized for readability, using the English dish description where the photograph is unclear.

When updating menus, change the versioned script/style URLs in `index.html` and `sw.js`, update the service-worker cache name, and run `npm run check`. The service worker precaches all current menu weeks for offline use.

## Voice Reading

Each lunch card has a speaker button. It uses the browser's built-in Web Speech API, so there is no API key and no server cost. The button reads the English lunch details first, then the Putonghua details.

Speech quality depends on the device browser and installed voices. iPhone, iPad, Chrome, Edge, and Safari usually work after the first tap. For Chinese, the app asks for a `zh-CN` or Mandarin/Putonghua voice.

## Add To Home Screen

The site includes a web app manifest, app icons, and a service worker, so phones can install it as `Lunch Picker` instead of saving it as a plain browser bookmark. On iPhone or iPad, open the live GitHub Pages URL in Safari and choose Share -> Add to Home Screen.

If the phone has an older shortcut from before the PWA files were added, delete that shortcut first and add it again from the standalone lunch-picker URL.

## Online Hosting

This app is static, so it can be hosted on GitHub Pages, Netlify, Cloudflare Pages, Vercel, or any basic web host.

For your current workflow, static hosting is enough:

- Your wife opens one URL on her phone or tablet.
- The family reviews each meal on the selection tab, with separate yes/no and star controls for Luca and Noah.
- The Results tab shows same-day combinations and each child's ratings for the parent decision. A match can be the exact same set, or different sets available on the same day.

Choices are stored in the local browser. After connection through the private family link, reviews and results also synchronize through the encrypted family service. The public URL can be used to browse the menu on a new device without connecting it to any family.
