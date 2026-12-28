# CBSE Class 12 · Mock Tests & Question Bank (2026–27)

A single-page study app for CBSE Class 12. Pick a subject, then choose either its MCQ mock tests or its question bank grouped by marks. No build step, no backend, pure static HTML/CSS/JS.

## Themes

Light and dark, toggled from the moon/sun button in the top bar. The dark theme is ink black with warm gold accents, and the switch spreads across the screen with an ink-tendril wipe (same transition as the portfolio). The choice is saved in `localStorage` under `cbse-theme`. Add `?theme=dark` or `?theme=light` to the URL to force one without saving.

## Run locally

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

It has to be served over http (not opened as a `file://` page) because the app fetches its JSON data from `assets/data/`.

## Deploy

Drop the folder on any static host: GitHub Pages, Vercel, Netlify, Cloudflare Pages, or a Nest/nginx container. `index.html` is the entry point and `assets/` must sit next to it.

If you put it on GitHub Pages, enable Pages on the branch root (Settings → Pages → Deploy from branch → `/ (root)`).

## Subjects

| key | Subject | Code | Mocks | Question bank |
|---|---|---|---|---|
| `acc` | Accountancy | 055 | 20 | 875 |
| `bs` | Business Studies | 054 | 20 | 805 |
| `eco` | Economics | 030 | 20 | 792 |
| `phy` | Physics | 042 | 20 | 660 |
| `chem` | Chemistry | 043 | 20 | 660 |
| `math` | Mathematics Core | 041 | 20 | 760 |
| `pe` | Physical Education | 048 | 20 | 451 |
| `eng` | English Core | 301 | 20 | 697 |
| `paint` | Painting | 049 | 5 | 104 |

Each subject page shows two choices: mock tests or the question bank by marks. Mocks score instantly and show a full answer review with explanations. The bank groups questions by marks, has per-group search, and reveals answers on click.

## Layout

```
index.html            the whole app (styles + markup + router in one file)
assets/data/meta.json subject list for the home screen
assets/data/<key>.json one file per subject: mocks + question bank
assets/math/          cropped images for maths questions
assets/qmath/         cropped images for a few question-bank items (Painting etc.)
```

## Data sources

- 20 cbse.online 2026 sample papers per subject (questions and worked solutions).
- Official CBSE 2026–27 sample question papers and marking schemes where available.
- Painting (049): 2024-25 SQP, 2025-26 SQP, 2025 board QP 6395, 2025 board QP 748, 2026-27 SQP. The 40 official MCQs are split into 5 paper-wise mocks of 8; 49 two-mark and 15 six-mark questions are in the bank.
- Physical Education: MCQs plus 2-mark short answers, 3-mark short answers, 4-mark case studies and 5-mark long answers from the 13 cbse.online sample papers.
- English Core: MCQs plus notices and invitations (4 marks), letters and articles/reports (5 marks), extract-based literature questions (4 and 6 marks), short answers (2 marks) and long answers (5 marks).

Some cbse.online answer text was read off their solution pages (OCR), so a few answers may contain minor transcription quirks.
