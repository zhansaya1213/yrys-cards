# Yrys cards-only site (cards.yrysgrowth.com)

Full local mirror of the cards-only site. Every card is a folder with an index.html and its assets.
Never put Jasmine's personal Gmail or personal phone on any card.

## STATUS (2026-12-08): NOT DEPLOYED YET - blocked on hosting plan
Hostinger plan `hostinger_starter` (order 1006898668, account u471282850) allows ONE website, and the
only website is yrysgrowth.com. Creating a second website returned "Website limit reached" (same on the
premium plan, order 1008906274, account u256883198; there is no Agency plan order).
A subdomain can only be created INSIDE yrysgrowth.com's public_html (e.g. public_html/cards), and
folder names cannot contain "../" or special characters, so a deploy of the main site would wipe it.
Not acceptable, so cards.yrysgrowth.com is NOT created. Options: (a) upgrade/add a plan with 2+ websites,
(b) put the cards site on another host (e.g. Vercel/Netlify/GitHub Pages via a CNAME for `cards`),
(c) keep using yrysgrowth.com/<name>/ with the manual upload route.
Note: an empty placeholder folder public_html/cards/ (Hostinger default.php, returns 403) was left in the
main docroot by a test subdomain that was added and removed; it is harmless.

## Intended identifiers (once created)
- URL: https://cards.yrysgrowth.com/
- Hosting account/username: u471282850 (order 1006898668), or whichever plan is chosen
- Docroot: /home/u471282850/domains/cards.yrysgrowth.com/public_html (a SEPARATE website, not under yrysgrowth.com/public_html)
- Deploy tool: hosting_deploy with domain=cards.yrysgrowth.com ONLY. NEVER target yrysgrowth.com.

## Add a card
1. Create `<name>/` here (e.g. `jane/`) with index.html, assets and a .vcf (all relative links, e.g. `href="jane.vcf"`).
2. Keep `<meta name="robots" content="noindex,nofollow">`. If the card has a QR code, it should point to the card's final URL.
3. Zip the WHOLE mirror folder contents (index.html, ronan/, colleen/, ...), not just the new folder.
4. Redeploy the whole mirror to the cards site only (replaces that site's docroot; fine because the mirror is the full copy).
5. Check https://cards.yrysgrowth.com/<name>/ returns 200, and that yrysgrowth.com still returns 200.

## Contents
- index.html - "Digital cards by Yrys" landing page (noindex), links to yrysgrowth.com
- ronan/ - from /workspace/ronan-card/site/ronan/
- colleen/ - from /workspace/colleen-card/site/colleen/
- Michael's and Jasmine's cards are not copied; they stay on yrysgrowth.com.
- ronan/: canonical, og:url, share link and QR already point to https://cards.yrysgrowth.com/ronan/ (his vCard has no card URL, only his agency site). Wallpapers: /workspace/ronan-card/ronan-wallpaper-option-a.png and -b.png (QR decodes to the new URL).
- colleen/: og:url/canonical and QR still point to https://yrysgrowth.com/colleen/ (that page is live on the main site).
- johnny-tuzelbayev/ (Dec 15, 2026): Zhanibek (Johnny) Tuzelbayev, Owner, MoveMan & Whimson. index.html, johnny-tuzelbayev.vcf (photo embedded), -qr.png, og.jpg, -wallpaper-a/-b.png, company logos. Built by /workspace/johnny-card/build.py (swap photo: replace johnny-tuzelbayev-headshot-800.jpg there and re-run).
- Next Level Insurance team (14 cards, built Dec 9, 2026 from Michael Murawski's Dec 8 email): anthony-campanella/, michael-murawski/, brandon-guilfoyle/ (old brandon-larkin-guilfoyle/ is now a redirect, Dec 14, 2026), joel-loredo/, chris-gruenefeld/, tim-hudzik/, will-reid/, scott-gardner/, michael-wellman/, derek-cabrera/, bryan-chavez/, kathleen-mueller/, sara-favia/, daisy-navarrete/. Each folder has index.html, <slug>.vcf (photo embedded), <slug>-qr.png, og.jpg and <slug>-wallpaper-a.png / -b.png. QR codes point to https://cards.yrysgrowth.com/<slug>/. Source data and build scripts: /workspace/nl-cards/ (manifest.json, work/build.py).
