# InteractUp, Reimagined

**Round 1 · InteractUp Nexus National Hackathon · Website Reimagination Challenge**

> Where nervous talkers become national leaders. The whole website is the journey from stage fear to confidence.

- **Live site:** 
- **Walkthrough video:** 

## The idea
InteractUp's promise is helping nervous students find their voice. So instead of a brochure, the site *is* that journey:
you start backstage in the dark, a spotlight follows your cursor and turns fears into encouragement, and as you scroll a small character walks a dotted path, getting more confident at each stop, until it reaches the stage and the crowd cheers.

## Highlights
- Cursor-driven spotlight hero: fears flip to encouragement under the light; greetings in six Indian languages
- Custom cursor with context labels, click ripples, petal bursts, magnetic buttons, tilting cards
- Scroll-driven trail with a walker that reacts to scroll position and follows the cursor with its eyes
- **Speaker Booth:** 30-second challenge with a live voice waveform (Web Audio API, volume only, nothing recorded or uploaded)
- **Streak Ladder:** win/lose simulator where a loss never resets rank, with verification-ID certificates
- **Circle Matchmaker:** 3 questions, matched initiatives and a pre-filled WhatsApp message
- All six initiatives and the National Core Committee privileges from the original site, redesigned as postcards and hanging passes
- Finale: swinging spotlights and a crowd that raises its arms near your cursor
- Responsive down to phones, keyboard focus styles, `prefers-reduced-motion` support

## Tech
Plain HTML, CSS and vanilla JavaScript in a single `index.html`. No framework, no build step, no dependencies.
Canvas 2D for effects, Web Audio API for the booth, SVG path animation for the trail. Fonts: Fraunces, Bricolage Grotesque, Caveat, Noto Sans (Google Fonts).

## Run locally
Open `index.html` in Chrome. For the microphone feature use a local server or the live https link:
```
python3 -m http.server 8000   # then visit http://localhost:8000
```


Content and facts are taken from the public interactup.in website.
