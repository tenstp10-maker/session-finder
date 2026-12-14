# Session Finder

A soccer strength and conditioning workout builder. Answer a short survey and it builds the right session for today, a 1-week plan, or a 4-week block, using exercises and runs drawn from real college and club training programs.

## What the survey asks

Three or four quick picks get you a session:

1. **What you need:** one workout, one week, or a 4-week block
2. **Session type** (one workout): match my game week, or pick directly: lower, upper, speed & power, stability, recovery (stretch & yoga), bodyweight, core
3. **Game schedule:** where today sits in the match week (MD-4 to MD+2), or which days are game days
4. **Time per session:** 30, 45 or 60+ minutes

Everything else sits under **Fine-tune**, with sensible defaults and a one-line summary:

- **Season phase:** off-season, pre-season or in-season
- **Goal:** stay strong or get stronger
- **Equipment:** 12 types, with presets for full gym, home, bodyweight only and field only
- **Injuries:** for 7 body areas, mark none, prone (adds prehab) or current (removes exercises and runs that load that area)
- **Imbalances:** left vs right gap, weak hamstrings or glutes, weak adductors, tight hips or ankles, push-dominant upper body

## How it builds the session

- **Match-day periodization:** MD-4 heavy lower body, MD-3 speed and power, MD-2 moderate, MD-1 primer, game day a 10-minute activation, MD+1 recovery, MD+2 upper body. Weeks with two games swap heavy days for stability work.
- **4-week blocks:** build, build, peak, deload, with runs that progress each week.
- **Swaps:** each exercise slot lists alternatives in order. The first one that fits your equipment and injury status is used, and the card says why it was swapped.
- **Recovery: Stretch & Yoga:** breathe & reset, a yoga flow, hips & groin, hamstrings & calves, spine & shoulders and light trunk, built from the UConn Mobility routine, MSO Prep band stretches and a few general stretches. Injury-flagged areas get a "Focus stretches" block, and 30/45-minute sessions trim blocks. It is used on MD+1 and whenever you pick it directly.
- **Time budget:** the conditioning run shrinks or drops to fit the session length.

A second tab searches the full library of 100+ exercises and runs by text, body region (including stretch & yoga), equipment or the area an exercise protects.

A third tab, **Research**, lists 18 studies behind the sessions (Nordics, Copenhagens, FIFA 11+, match-day load, in-season strength, tapering, plyometrics, intervals, repeated sprints and recovery). Each card gives a one-line takeaway, the exercises it backs, and links: a free PDF or full text where one exists, otherwise the abstract, plus the DOI.

## Running it

It is a single self-contained HTML file with no build step and no dependencies beyond Google Fonts. Open `index.html` in a browser, or serve the folder with any static host (for example GitHub Pages).

Survey answers are saved in the browser's local storage on that device only.

## Safety

Session Finder is a training aid, not medical advice. Anyone with a current injury should follow their athletic trainer's or physio's return-to-play plan, and stop any exercise that causes pain.
