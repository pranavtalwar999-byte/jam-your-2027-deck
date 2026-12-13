# Jam Your 2027 — deck

Live: https://jam-your-2027-deck.vercel.app

The final pitch as a website: 10 slides, built for the funnel.

| # | Slot | Slide |
|---|------|-------|
| 1 | The hook | Who’s unwrapping 2026? |
| 2 | Marketing is broken | Why share a waitlist link? (20 seconds to play) |
| 3 | Your person | Who would post this? (Alex) |
| 4 | The loop | How one player invites the next, as a circle |
| 5 | **Play the reel** | What did 2026 taste like? + reel views |
| 6 | The numbers | Played → shared → waitlist |
| 7 | What we learned | What broke / Next test |
| 8 | Why Jammie wins | Why Jammie fits |
| 9 | **Live demo** | Scan to play |
| 10 | The ask | Post it. Tag your people (QR stays up for questions) |

Pitch 3 min (1–8) · Demo 2 min (9) · Questions 1 min (10)

## Fill in before the final

- **The reel:** `reel.mp4` plays inside the phone on slide 5, with sound, when you arrive on the slide. Press **M** to mute or unmute. To swap it, replace `reel.mp4` (vertical works best).
- **The numbers:** open `index.html`, find `const DATA` near the bottom, and replace `null` with the real counts:

```js
const DATA = {
  views: 12400,   // reel views
  played: 830,    // finished quizzes
  shared: 214,    // confirmed shares
  waitlist: 61    // sign-ups Jammie confirms
};
```

Numbers count up on screen. While a value is `null` the slide shows “—  Pending”.
- **The real quote** on slide 3: replace the line “[Illustrative meme. A real player quote is still pending.]”.

Every push to `main` redeploys the site.

## Presenting

- → / space / click right: next · ← / click left: back · swipe on phones
- 1–9 and 0: jump to that slide · F: fullscreen
- T: show the timer · R: reset the timer
