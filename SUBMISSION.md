# CSS Assignment Submission
Name: Okonkwo Obed Chikamso
Assignment number: Assignment 3.1
GitHub repository URL: https://github.com/CHIKAMSOAFAMEFULA/assignment-3.1.git
Live preview URL: https://school-assignment-on-digihub.vercel.app/
Compulsory platform: X https://x.com/Obed_Chikamso/status/2132456095461343572?a=lwtmrMBsKGUyVAv1Qwc&s=20
Direct social post URL: https://lnkd.in/p/d_gY_AwV
                        https://web.facebook.com/share/p/1EmPbbN4Pk/
                        https://www.instagram.com/p/Dg7ipKHEZL6/?utm_source=ig_web_copy_link&hvrq=MzRlODBiNWFlZA==&avpt=MzRlODBiNWFlZA==
                        https://vt.tiktok.com/ZSGDMG3wd/

## What I built
I took the Greenfield Academy `index.html` from my Module 02 HTML work and styled it with an external `style.css`. I styled the background, headings, body text, lists, links, images, buttons and spacing. I added a "Student tech kit" section with three products (Laptop, Keyboard, Mouse), a featured product (Laptop) and a disabled button (Mouse). The page is responsive and has visible keyboard focus.

## What I learned (at least three points)
1. Descendant selectors (`#products article`) and child selectors (`#products > div`) let me style exactly where something sits, without extra classes.
2. Pseudo-classes such as `:hover`, `:disabled` and `:first-child` style state and position, and `::first-letter` styles part of an element.
3. Order and specificity matter: `button:disabled` comes after `button:hover` so a disabled button never changes on hover.

## Biggest problem and how I fixed it

One of my biggest challenges was keeping the product prices and buttons
properly aligned because the product descriptions had different lengths.

I fixed this by using Flexbox on the product cards with
`flex-direction: column` and applying `margin-top: auto` to the
price paragraph. This helped keep the product information aligned
and made the cards look more organised.

## Evidence
- Screenshots: `before/Screenshot before 1.png`,`before/Screenshot before 2.png`,`before/Screenshot before 3.png`| `after/screenshots 1.png`,`after/screenshots 2.png`,`after/screenshots 3.png`, `after/screenshots 4.png`,`after/screenshots 5.png`
- Required exercise/game proof: CSS Diner completion screenshot (add `Screenshot css diner.png` `Screenshot css diner (2).png`)
- Relevant report file: `ANSWERS.md`
