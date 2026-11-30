# vimeo-transcript-grabber

Pastes into your browser console (or a bookmark) and downloads the full transcript of a Vimeo video as a `.txt`. **Only works on videos that already show a Transcript panel for you.**

## Huh?

I wanted lecture transcripts to feed into NotebookLM and summarizers, and Vimeo makes that annoying. Copying from the Transcript panel only gets the handful of lines currently on screen, and the caption file (`player.vimeo.com/.../texttrack/...vtt`) fails with `error_code 8003` on private videos because its URL is signed for the owner's session. So this script reads the text Vimeo already rendered into your page, scrolling the panel to make it render the rest. No extension, no account, nothing fetched that you weren't already shown.

## The fun parts

- **Gets the whole transcript, not the visible slice.** It scrolls the panel top to bottom for you and stitches every cue together in order.
- **Doesn't scroll like a maniac.** An early version jumped around hunting for missing cues and, on a 900+ line transcript, thrashed the page enough to trigger Vimeo's "technical difficulty" overlay. Now it takes gentle repeat passes until the cue count stops growing.
- **Fast when it can be.** It waits only until each new batch of lines paints, not a fixed delay.
- **Tells you if it missed something.** The console prints `complete 0-N`, or lists the cue numbers that never showed up.
- **Clean output.** One cue per line, timestamps stripped, file named after the video (with characters Windows hates removed).
- **Two ways to run it.** Paste it once in the console, or save it as a one-click bookmarklet.

## How?

The transcript panel is a virtualized list (react-virtuoso): it recycles a few `<div>`s instead of keeping every line in the page. Each div carries a `data-index`, so the script scrolls the list in viewport-sized steps and saves each cue into a `Map` keyed by that index. That dedupes recycled nodes and puts the lines back in order at the end. It finds the scroller by its `data-virtuoso-scroller` attribute, since Vimeo's `css-*` class names change every deploy.

## Run it

Console, one time:

1. Open the video and click the **Transcript / CC** panel so it's visible.
2. Press F12 and go to the **Console** tab.
3. Paste the contents of [`grab-transcript.js`](grab-transcript.js) and press Enter.
4. A `.txt` downloads. Stay on that tab while it runs, because background tabs throttle timers and the scroll stalls.

Bookmarklet, reusable:

1. Make a new bookmark and paste the single line from [`bookmarklet.txt`](bookmarklet.txt) as its URL. Some browsers strip the leading `javascript:` on paste, so type it back in if so.
2. On any Vimeo video, open the Transcript panel and click the bookmark.

For a video embedded on some other site, the player is in an iframe. Switch the console's context dropdown (it says "top") to the `player.vimeo.com` frame first.

## Jank

- It depends on Vimeo's current transcript markup. If they redesign it, the selectors in `grab-transcript.js` will need updating.
- The timestamp stripper is a regex, so a time written inside a cue ("see 3:30 in the demo") gets stripped too.
- No captions on the video means nothing to grab.
- I've checked the script's syntax (`node --check grab-transcript.js`) but there's no automated test. Verifying it means running it on a real video with a visible transcript.

## License

MIT, see [LICENSE](LICENSE).
