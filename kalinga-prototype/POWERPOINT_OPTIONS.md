# Showing the Kalinga Compass prototype in PowerPoint

Status: still deciding (14 Dec 2026). Prototype: `index.html` in this folder, published at https://claude.ai/artifact/PtkdXWXFLjsLBdvfqG3v1B

PowerPoint can't run HTML inside a slide by itself. Three ways to do it:

## 1. A button on the slide that opens the prototype (simplest, everything works)
- Put a "Live demo" button or picture on the slide and link it to the prototype, either the claude.ai link or the local `index.html`.
- In the slide show, click it, demo in the browser, then Alt+Tab (Cmd+Tab on a Mac) back to the slides.
- The local file works without internet, apart from the fonts. Most reliable for meetings.

## 2. Show the live page inside the slide (Web Viewer add-in)
- PowerPoint 365: Insert → Get Add-ins → **Web Viewer**, then enter the web address.
- The prototype runs inside the slide and you can tap through it during the show.
- Needs a public https address that allows being shown inside another page. The claude.ai link probably won't load (it requires signing in), so host `index.html` on GitHub Pages or Netlify Drop first (about 5 minutes).
- Likely, not certain: if the page won't load in the slide, fall back to option 1. Needs internet during the show; not in older PowerPoint versions.

## 3. A click-through PowerPoint, no browser
- Every screen and state captured as images, with invisible clickable areas that jump to the right next slide. Roughly 50 to 60 slides covering all 7 flows.
- Works offline, on any PowerPoint, and can be emailed to customers.
- Loses: the German sound, and customers can only tap the prepared paths.

## Recommendation
Option 1 when presenting live; option 3 as the version to send to customers afterwards.
