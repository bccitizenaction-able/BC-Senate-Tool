# Bill C-39 BC Senate Action Tool

A lightweight, single-file, zero-tracking civic web page built to help British Columbians call or email BC Senators and members of the Special Senate Committee on the Building Canada Strong Act (CSCF) ahead of the December 18, 2026 final Senate vote on federal Bill C-39.

**Live tool:** <https://bccitizenaction-able.github.io/BC-Senate-Tool/>

## How it works

1. **Enter your BC postal code.** The page uses only the first 3 characters (for example `V8W`) to work out your part of BC, offline, inside your browser. It is used only to word your message ("I am writing to you from Vancouver Island"). BC's senators represent the whole province, so the postal code does not change who you contact. Postal codes that don't start with `V` get a friendly message, and you can also just pick your region from the list. The postal code is never saved or sent anywhere.
2. **Add one sentence in your own words.** A short personal note makes your message far more likely to be read.
3. **Pick 1–3 narrow, winnable safeguards** to ask for.
4. **Call (best) or email.** The page shows the BC Senators and the CSCF committee members. Calls come first: each Senator has a short voicemail script and a one-tap dial button. Email comes second: a unique, editable message opens in your email app, with a Copy button as a fallback if you use webmail or your email app doesn't open.
5. **Contacted tracker.** Offices you have called or emailed are marked in your own browser (localStorage only), so you can keep track.

## Why This Exists

Bill C-39 (Building Canada Strong Act) passed the House of Commons on December 3, 2026 and is now before the Senate, which has set a final vote by December 18, 2026. Passing even one narrow Senate amendment would send the bill back to the House of Commons instead of leaving it to be rushed through before Christmas.

This tool is non-partisan, pro-Canada, and pro-safeguards. It is not about blocking responsible Canadian infrastructure — it is about asking Senators to put clear, binding legal guardrails directly into the statute ("in ink, not pencil"), focusing on the most practical, winnable amendments:

- Restore the 5-year sunset clause & parliamentary oversight (Clauses 109–111) so extraordinary Cabinet powers are not permanent.
- Protect existing environmental conditions & biological standards (Clauses 53, 100–101, 160, 177, 183) so ministers cannot retroactively weaken existing BC permit safeguards (such as Roberts Bank Terminal 2 whale and Fraser salmon conditions) or let economic feasibility override SARA and Fisheries Act survival thresholds.
- Tighten pre-assessment "early works" rules (Clause 5) so irreversible clearing or road building does not start before assessments conclude.
- Add emergency thresholds and time limits to Section 107 labour powers (Part 3, Division 1).
- Preserve workable consultation timelines where projects cross unceded Section 35 territories.

## Why It's Built This Way

- **Calls first, emails second:** Parliamentary staffers filter out identical copy-paste form letters. Fifty to three hundred polite, unique calls and emails to the right 10–15 Senate offices carry far more weight than thousands of identical form emails.
- **Built-in anti-slop personalization:** Prompts users to add one honest sentence in their own words and rotates wording across multiple subject lines and phrasing variants so Senate inboxes do not collapse messages into a single tally.
- **Zero tracking, zero dependencies, $0 to host:** One self-contained `index.html` file with no cookies, no analytics, no email capture, no backend, and no external scripts. Everything runs locally in the browser (contacted offices are tracked only in localStorage).

## Deploy Your Own Copy in 2 Minutes ($0/Month)

1. Use `index.html` from this repository as your site's home page.
2. Open `index.html` and update the `og:url` meta tag (near the top of the file) to your live URL so mobile link previews work properly.
3. Host for free:
   - **GitHub Pages:** Fork or push to a public repository, then go to Settings → Pages → Deploy from branch (main / root).
   - **Cloudflare Pages:** Drag and drop the folder containing `index.html` under Workers & Pages → Create → Pages → Direct Upload.

## Data Sources & Verification

All Senate committee rosters, Ottawa office phone numbers, and `@sen.parl.gc.ca` email addresses were checked on December 10, 2026 against:

- [Senate of Canada — Special Committee on the Building Canada Strong Act (CSCF 45-1)](https://sencanada.ca/en/committees/cscf/45-1)
- [Senate of Canada — Senators Directory](https://sencanada.ca/en/senators/)
- [Parliament of Canada — LEGISinfo: Bill C-39 (45-1)](https://www.parl.ca/legisinfo/en/bill/45-1/c-39)

Postal-code regions use the first three characters (the "forward sortation area") from the public Canada Post FSA list; they are built into the page, so nothing is looked up online.

## Contributing & Forking

Pull requests and forks are welcome:

- **Data updates:** Spot an updated Senator stance, committee substitution, or phone/email change? Edit the `SENATORS` array in `index.html` and open a PR.
- **Adapt for another province or bill:** Swap the `SENATORS` list, `ASK_COPY`, the `FSA_REGIONS` postal-code table and the region dropdown — the whole page is plain HTML, CSS, and vanilla JavaScript.
- **January 2027 pivot:** If the Senate passes an amendment and returns Bill C-39 to the House of Commons, this template can be pointed directly at BC MPs in 10 minutes.

## Disclaimer & Licence

This project is an independent civic transparency tool provided for informational use only — it is not legal advice.

Released under the MIT License. Use, modify, and share freely.
