Bill C-39 BC Senate Action Tool
A lightweight, single-file, zero-tracking civic web page built to help British Columbians call or email BC Senators and members of the Special Senate Committee on the Building Canada Strong Act (CSCF) ahead of the December 18, 2026 final Senate vote on federal Bill C-39.

Live Tool: [https://bccitizenaction-able.github.io/BC-Senate-Tool/CB]
Why This Exists
Bill C-39 (Building Canada Strong Act) cleared the House of Commons and is facing a final Senate vote by December 18, 2026. Because the House adjourned for the winter break on December 9, passing even one narrow Senate amendment stops rushed pre-Christmas Royal Assent and sends the bill back to Parliament in late January 2027.

This tool is non-partisan, pro-Canada, and pro-safeguards. It is not about blocking responsible Canadian infrastructure — it is about asking Senators to put clear, binding legal guardrails directly into the statute ("in ink, not pencil"), focusing on the most practical, winnable amendments:

Restore the 5-year sunset clause & parliamentary oversight (Clauses 109–111) so extraordinary Cabinet powers are not permanent.
Protect existing environmental conditions & biological standards (Clauses 53, 100–101, 160, 177, 183) so ministers cannot retroactively weaken existing BC permit safeguards (such as Roberts Bank Terminal 2 whale and Fraser salmon conditions) or let economic feasibility override SARA and Fisheries Act survival thresholds.
Tighten pre-assessment "early works" rules (Clause 5) so irreversible clearing or road building does not start before assessments conclude.
Add emergency thresholds and time limits to Section 107 labour powers (Part 3, Division 1).
Preserve workable consultation timelines where projects cross unceded Section 35 territories.
Why It's Built This Way
Calls first, emails second: Parliamentary staffers filter out identical copy-paste form letters. Fifty to three hundred polite, unique calls and emails to the right 10–15 Senate offices carry far more weight than thousands of identical form emails.
Built-in anti-slop personalization: Prompts users to add one honest sentence in their own words and rotates wording across multiple subject lines and phrasing variants so Senate inboxes do not collapse messages into a single tally.
Zero tracking, zero dependencies, $0 to host: One self-contained index.html file with no cookies, no analytics, no email capture, no backend, and no external scripts. Everything runs locally in the browser (contacted offices are tracked only in localStorage).
Deploy Your Own Copy in 2 Minutes ($0/Month)
Rename c39-senate-tracker.html to index.html.
Open index.html and update the og:url meta tag (line 13) to your live URL so mobile link previews work properly.
Host for free:
GitHub Pages: Fork or push to a public repository, then go to Settings → Pages → Deploy from branch (main / root).
Cloudflare Pages: Drag and drop the folder containing index.html under Workers & Pages → Create → Pages → Direct Upload.
Data Sources & Verification
All Senate committee rosters, Ottawa office phone numbers, and @sen.parl.gc.ca email addresses were verified on December 10, 2026 against:

Senate of Canada — Special Committee on the Building Canada Strong Act (CSCF 45-1)
Senate of Canada — Senators Directory
Parliament of Canada — LEGISinfo: Bill C-39 (45-1)
Contributing & Forking
Pull requests and forks are welcome:

Data updates: Spot an updated Senator stance, committee substitution, or phone/email change? Edit the SENATORS array in index.html and open a PR.
Adapt for another province or bill: Swap the SENATORS list, ASK_COPY, and region dropdown — the whole page is plain HTML, CSS, and vanilla JavaScript.
January 2027 pivot: If the Senate passes an amendment and returns Bill C-39 to the House of Commons, this template can be pointed directly at BC MPs in 10 minutes.
Disclaimer & Licence
This project is an independent civic transparency tool provided for informational use only — it is not legal advice.

Released under the MIT License. Use, modify, and share freely.
