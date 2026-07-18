# Review Request System

A 2-step flow that collects a student's details after they finish a course,
then directs them to leave a **real, honest** Google review — with an optional
WhatsApp reminder link. No review content is ever written by AI; the student
always writes their own review on Google's own page.

## How it works

```
Student fills form (index.html)
        |
        v
Apps Script saves the entry to a Google Sheet (Code.gs)
        |
        v
Student lands on thank-you.html
        |
        v
Clicks "Write a Google review" -> opens Google's real review form
   (optional) Clicks "Remind me on WhatsApp" -> opens wa.me chat
        |
        v
sessionStorage is cleared - that student's data isn't reused again
```

## Files

- `index.html` — Step 1. The form (name, city, phone, email, course, batch).
- `thank-you.html` — Step 2. Personalized thank-you + review links.
- `apps-script/Code.gs` — Backend. Saves each submission to a Google Sheet.

## Setup (in order)

### 1. Create the Google Sheet
Create a new blank Google Sheet. Copy the ID from its URL:
```
https://docs.google.com/spreadsheets/d/  >>THIS_PART<<  /edit
```

### 2. Set up Apps Script
1. In that Sheet: **Extensions > Apps Script**.
2. Delete the default code, paste in everything from `apps-script/Code.gs`.
3. Replace `PASTE_YOUR_GOOGLE_SHEET_ID_HERE` with the ID from step 1.
4. (Optional) Run the `setupSheet` function once from the editor to pre-create
   the "Submissions" tab with headers.
5. Click **Deploy > New deployment**.
   - Type: **Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
6. Click Deploy, authorize the permissions it asks for, and copy the
   **Web app URL** it gives you.

### 3. Connect the form to the backend
In `index.html`, find this line near the bottom:
```js
const SCRIPT_URL = "PASTE_YOUR_APPS_SCRIPT_WEB_APP_URL_HERE";
```
Replace it with the Web app URL from step 2.

### 4. Add your Google review link
In `thank-you.html`, find:
```js
const GOOGLE_REVIEW_LINK = "PASTE_YOUR_GOOGLE_REVIEW_LINK_HERE";
```
To get your direct review link:
- Search your business on Google Maps → click **Share** → **"Ask for reviews"**
  gives you a direct link, OR
- Use `https://search.google.com/local/writereview?placeid=YOUR_PLACE_ID`
  (find your Place ID by searching your business name at
  https://developers.google.com/maps/documentation/places/web-service/place-id)

### 5. (Optional) Add your WhatsApp number
In `thank-you.html`, find:
```js
const INSTITUTE_WHATSAPP_NUMBER = "PASTE_WHATSAPP_NUMBER_HERE";
```
Use international format with no symbols, e.g. `919876543210`. If you leave
this as-is, the WhatsApp button simply won't appear — everything else still works.

### 6. Edit the course list
In `index.html`, edit the `COURSES` array to match what you actually offer:
```js
const COURSES = [
  "Spoken English",
  "Digital Marketing",
  ...
];
```

### 7. Host the two HTML files
Upload `index.html` and `thank-you.html` to wherever your website is hosted
(same folder), or host them via GitHub Pages / Google Sites / your existing
site's file manager. They just need to sit next to each other since
`index.html` links to `thank-you.html`.

## Notes

- Student data is passed from page 1 to page 2 using `sessionStorage`, and is
  deleted as soon as the thank-you page reads it — so it's never reused for
  a second student.
- The Sheet keeps a permanent record for your own follow-up (e.g. if you want
  to manually nudge someone who didn't leave a review yet).
- Nothing in this system reads, verifies, or posts to Google on the student's
  behalf — it only ever opens Google's own review page in a new tab.
