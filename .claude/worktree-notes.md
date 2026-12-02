# landing-v2: Profiley landing page to Kamal's new rule (2026-12-02)

Task: topc-social/finicky-picker-tasks#60 (D3, 13,500 Neki). Branch `kamal/landing-v2`. NOT deployed to production, NOT merged.

## What changed
- `site/index.html` rebuilt: hero (problem + fix headline, sub-line, "For ..." tag, one Download button, real popup picture), problem (3-box flow + "You need access" example, labelled as an example), proof (4 number tiles from real data, releases chart, Used / One early tester / No regular users yet cards), how it works (3 Live + 1 Coming), price and the catch (6 catches), feedback line, closing Download, footer. Own og: tags + `og.png`.
- The popup wizard (dialog) is gone. The one action is a link to `/install`, which already starts the zip download and then shows the steps with pictures (steps come after the payoff).
- New pictures, rendered by the real app (`Profiley.swift --preview`, demo profiles Client/Personal/Work, installed browsers on the Air): `hero-popup.png`, `popup-plain.png`, `popup-saved.png`. `og.png` rendered from them.
- Old `demo.mp4/.webm`, `install-flow.*`, `demo-poster.jpg` are no longer used by index.html (install.html may still use step-*.jpg). Left in place.

## Copy and checks
- Copy: topc-cmo (pick: hero A). Checker: no slop, 4 FIX items applied (title/meta overclaim, "Nobody else" card, og alt, img height) plus most NOTEs. Facts file: side-session-notes/local_fdf9e8d1-.../profiley-landing-facts.md.
- Real numbers (counted 2 Dec): 1,948 links + 117 saved sites (Kamal's Mac, app counter); 13 releases; 49 downloads; 1 star. Re-count on publish day. The 8 Nov PostHog read ("only Kamal's Macs") is 24 days old and is dated on the page.
- Preview: https://landing-v2--topc-profiley.netlify.app (Netlify draft deploy, not production). Wrangler/Cloudflare is not authed on the mini, so no Cloudflare preview.

## Parked for Kamal
- Approve public copy (CMO, then checker, then your yes) and deploy/merge.
- Refresh PostHog to see if strangers now show (changes the "No regular users yet" card).
- Arun: the page says "one early tester, paraphrased" with no name. OK?
- Counter start date: page says "since the counter began". Confirm v1.10 / 30 Oct if you want a date.
- `₹0` vs `Free` as the big word (checker suggested `Free`).

## Not verified
- Real Safari/iPhone devices; only headless Chrome at 1440 and 390 px wide.
- download_click analytics event firing in PostHog.
