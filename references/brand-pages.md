# Pages from the blocks of `skeeks/skeeks-brand`

Read the package README first (blocks, scenes, demonstrations). Here is what a new product page has to know.

- The site passes data: texts, photos, prices, fonts. Markup, styles and motion of the shell, blocks and scenes stay in the package; each widget
  registers its own bundle, a page loads only what it shows. The package needs neither jQuery nor Bootstrap; a page stays free of them only if the
  site avoids `registerJs()` with the default position (Yii adds jQuery for it) and the core's cookie notice (`LegalComponent::registerAssets()`).
- The product and its accent come from `Products`; the accent is shown only in the header of the product's own site.
- Scenes about building sites: `WordsScene`, `SiteWall`, `WordEdits` over `MiniSite`. `[data-sx-live]` is the section, a scenario runs only while it is on
  screen. A scenario must give way to the visitor: every pause checks that the run is still the current one, or an old loop writes over his words.
- Drawn sites are measured in `cqw` of their window, so one markup serves a phone and a desktop. They are decoration (`aria-hidden`): say the same in text.
- Words of a drawn site are never broken: the title takes the size its longest word needs (`--mini-long`, `--mini-char` of the font). Pictures of a moving wall are
  asked for before the section is seen: lazy loading does not see what an ancestor cuts off, and a column would move with empty places.
- A server renders the finished state; motion is added by the script. Without scripts and with `prefers-reduced-motion` nothing is missing.
- The form of a first screen is an ordinary form with an `action`; the script only turns its second step into a dialog. A key of a repeat is made anew when the
  visitor has corrected his data after a lost answer, otherwise the correction is lost as a repeat.
- Each product site is an installation of its own; what two of them need goes to a package (`ProductMark`, the shell, `cms-ai-client`), never from project to
  project. A site of ours that talks to the CRM has a number and a secret of its own (`ClientSite::CLIENTS`).
- A site next to addresses given to clients keeps every cookie under `__Host-` (session, sign-in, form token) and checks it on a stand through an address
  with the HTTPS mark. The built-in PHP server gives no `SERVER_NAME` of the request: a stand on it sets the name itself.
- Points of light (`window.sxPoints`): the script only says from where, to where and when a point flies, the video card moves it, so an array is counted once per
  step. A DOM element crumbles without a jump when its points are painted from its own rectangle, colours and rectangles of words. Do not draw while the
  section is off screen, the tab is hidden, a `dialog` is open or nothing is shown; without WebGL the same scenario goes on with an ordinary fade.
- Heavy decoration (clips of the mascot) comes after `load`, when a scene asks for it, and never with `saveData` or reduced motion. The first picture is on the
  server's page with `fetchpriority`, it is what LCP measures.
- A control that a script shows later (voice) needs its place from the start, or a centred first screen moves.
- Works of a portfolio are signed as works of the studio beside every picture; no talk is invented near them.
- Sound of a page (`window.sxSceneSound`): nothing sounds or is fetched before a click; `resume()` without one may never end, so it is raced with a timer and the
  page goes on in text. One bus for everything: cutting it silences what is already scheduled. A page that opens a microphone tells the scene (`sx-voice`).
  A recorded phrase is one file under a key; its length and loudness are measured, never written down, so a voice is changed by changing files.
- A character that follows the page (`Companion`): he rests only in empty boxes given by the page, in a corner when there is none; `absolute` while resting and `fixed` in flight, so he does not
  tremble against scrolling. He is one real button moved to `body`; he speaks of a section once and after scrolling has stopped, and keeps silent under an open `dialog`.
  Sound turned on in one block has a switch wherever the next one speaks.
- A character seen through: one H.264 video of storeys (colour, opacity below it, variants of a small part such as the mouth) put together by a WebGL shader. It plays wherever
  video plays, Safari included, and weighs less than a sheet of frames. Colour goes on beyond the edge, or compression leaves a dark rim. Playing refused, no WebGL — the still picture stays.

## The mascot in his own place

Verified 2026-12-27 (`skeeks-brand` `MascotSay`, `StepTrack::$now`). `MascotSay` says phrases where he stands and starts only by a call of the page; a page script must look for `window.sxMascotSay` when the event comes, not when it loads: its asset may be registered later. The choice of the sound is one for the page (`sx-scene-sound`, local storage). `StepTrack` with `now` is a still line for windows: the wave of the cards stops while a `dialog` is open.
