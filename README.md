<p>
<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/hero.png"><img src="assets/hero.webp" alt="La ruta: the whole journey of a plant, in one long drive. A truck full of cheering pot plants drives from the houses of Figueres past sunflowers and a greenhouse, over a bridge, to a farmhouse. The light changes as it goes: dawn, midday, golden afternoon, sunset under the twelve stars of Europe, then night." width="100%"></picture>
</p>

<br>

Vivaplant finds plants. It's an intermediary in Figueres, Spain: it searches partner nurseries, compares what they have, organises the transport and advises the buyer. It has no nursery and no stock, which is surprisingly hard to explain on a website.

So the website became the explanation. **La ruta**, "the route", is one long drive from Figueres at dawn to a finished garden at night, with a truck full of small, opinionated pot plants called the Vivas.

It's a design concept by **Christian Maiello**, built in partnership with Claude. It grew out of the first complete Vivaplant website, which Christian made with Muse, another AI assistant.

[The trip](#trip) &nbsp;·&nbsp; [The game](#game) &nbsp;·&nbsp; [The rest of the road](#rest) &nbsp;·&nbsp; [How it works](#how) &nbsp;·&nbsp; [Testing](#proof) &nbsp;·&nbsp; [How it was made](#work) &nbsp;·&nbsp; [My role](#role) &nbsp;·&nbsp; [Claude here](#claude)

<br>

<h2 id="trip"><img src="assets/viva-1.png" alt="" height="36" align="absmiddle"> The trip</h2>

<p>
<img src="assets/trip.webp" alt="Film of the trip: the truck leaves Figueres at dawn, passes sunflowers, a garden plan, partner nurseries and a viaduct at sunset, unloads at night, and a hedge slides past to reveal the garden." width="100%">
</p>

Six stops, one for each thing the company does. Scrolling is the only clock: the position on the page decides where the truck is, what time of day it is and how the light falls. The truck can drive by itself, waits at each stop for as long as the text takes to read, and hands over the wheel the moment you scroll.

At the border the sky turns into the flag of Europe, and you simply drive through it. That's the point of the single market, in one picture.

<br>

<h2 id="game"><img src="assets/viva-2.png" alt="" height="36" align="absmiddle"> The right plant, in the right place</h2>

<p>
<img src="assets/game.webp" alt="Film of the planting game: a palm is planted against the wind and flies away with a Viva hanging on to it. Cypresses are planted instead, the wind drops and the washing can hang still." width="100%">
</p>

A garden with five problems. Pick the wrong plant and it leaves, sometimes with a Viva still holding on. Pick the right one and the corner comes to life. It teaches the company's real argument without a sales pitch: a plant is only as good as the place you put it.

<br>

<h2 id="rest"><img src="assets/viva-4.png" alt="" height="36" align="absmiddle"> The rest of the road</h2>

<p align="center">
<img src="assets/card-seasons.webp" alt="When to plant. Four seasons side by side. Open one and it spreads out." width="412">
<img src="assets/card-signs.webp" alt="Why it works this way. Three reasons on three signs, and a Viva living out each one." width="412">
<img src="assets/card-questions.webp" alt="Questions. An information stand. For every answer, a Viva acts it out." width="412">
<img src="assets/card-village.webp" alt="Viva's village. The secret village, now a street party. Click a window or set off a firework." width="412">
</p>

<p>
<img src="assets/burrows.webp" alt="Two burrows held by roots. In one a Viva sleeps by a lantern. In the other a Viva in a straw hat digs up an old amphora." width="100%">
</p>

Under the village, in the footer, the roots go down and somebody is home. Figueres is close to the Greek and Roman ruins of Empúries, so of course one of them found an amphora.

<br>

<h2 id="how"><img src="assets/viva-6.png" alt="" height="36" align="absmiddle"> How it works</h2>

<p>
<img src="assets/phones.webp" alt="Four phones side by side, each at a different point of the trip" width="100%">
</p>

**Phones get their own version.** Swiping between stops, larger text areas, a different layout and a different way to start, rather than a squeezed desktop page.

**Everything you see is drawn by code.** Every landscape, plant and Viva is painted live on canvas in the browser. There are no photos and no AI-generated images. The only picture files are the logo, the signature, the tab icon and the covers of two PDFs.

**Nothing is installed or loaded from elsewhere.** Plain HTML, CSS and JavaScript, with no framework and no build step. The page asks other sites for nothing, stores nothing and sends nothing: the contact form writes an email or a WhatsApp message on the visitor's own device.

**A small art engine underneath.** Sprites are kept as text, drawn once and remembered. Landscapes use bigger pixels than the characters, and moving pieces snap to the pixel grid, so nothing blurs or shimmers.

**For everyone.** Three languages, keyboard control in the game, a calm version for people who switch off animations, and readable text even without JavaScript.

| In short | |
| --- | --- |
| **Built with** | HTML, CSS, JavaScript, Canvas 2D |
| **Tested with** | Python and Playwright, WebKitGTK for Safari's engine, ESLint, Prettier |
| **Size** | about 0.7 MB for the whole page, fonts included and the two PDFs left out |
| **Code** | 16 scripts, about 12,100 lines |
| **Text** | 215 pieces of text, each in Spanish, French and English |

<br>

<h2 id="proof"><img src="assets/viva-3.png" alt="" height="36" align="absmiddle"> Tested, and still to test</h2>

**Done**

- [x] Automatic tests in Chrome for the trip, the game, the form, the languages and the links
- [x] The layout at eleven screen sizes, from a 320 px phone to a 2560 px monitor, in all three languages
- [x] A run in Safari's engine at phone and desktop width
- [x] A health check that compares all three languages and confirms that the page contacts no other site

**Next**

- [ ] Firefox, Android phones and a screen reader
- [ ] A last read of the Spanish and French by a fluent speaker
- [ ] A plant expert's opinion on the five matches in the game
- [ ] The decision whether this concept becomes the real website

<br>

<h2 id="work"><img src="assets/viva-5.png" alt="" height="36" align="absmiddle"> How it was made</h2>

<p>
<img src="assets/cast.png" alt="The seven Vivas, each with their own pot and accessory" width="100%">
</p>

**First came the original.** La ruta didn't start from an empty page. Before it, I spent hours on end with Muse building a complete Vivaplant website. That's where the foundations come from: "not a nursery, but the route", the four steps, the plants, the four seasons, the texts in three languages, and Viva herself, with the secret village above the page. The project log records 101 design decisions for 21 December 2026 alone.

**Then a test run.** On 27 December I asked Claude to try a completely different design of the same site, on a separate branch, to compare the two.

**Then we kept building.** The first version of La ruta was saved at 08:44 that morning. The version on this page came just under 17 hours and 37 commits later, after more than thirty rounds of feedback. A few things that didn't survive:

| Tried | Why it went |
| --- | --- |
| One Viva alone in the truck | Too lonely. Now there are seven |
| A rocket when you scroll too fast | It looked wonky. Now there's a kite |
| A border stone, two national flags, then a banner over the road | None of them felt like open borders. The sky does |
| A fade between the night and the game | Two gardens at once. Now a hedge slides past |
| Roots across the whole footer | They fought with the logo. Now they frame it |

The decisions are written down next to the code, together with what they replaced, so nobody has to try the rocket twice.

<br>

<h2 id="role"><img src="assets/viva-7.png" alt="" height="36" align="absmiddle"> My role</h2>

I led the project from the first website to this one: the idea, the message, the direction and every decision along the way. I worked by looking closely, on my own phone and ultrawide monitor, and by saying what was wrong, why, and what I wanted instead. Some of the ideas I brought to La ruta:

| My idea | What it became |
| --- | --- |
| A truck full of Vivas, instead of one | The seven who carry the whole page |
| The EU has no borders inside, so the flag belongs in the sky, faded behind the mountains | The twelve stars you drive into at sunset |
| The trip should run by itself | A truck that drives, waits while you read, and hands over when you scroll |
| On a phone, you should swipe left and right | A phone version with its own way of travelling |
| Pixel art for the drawings, normal letters for the words | The look of the whole page |
| Some people only need quick information about the company | "Quick contact" at the top, without the form |

Claude wrote the code, the drawings, the tests and the documentation for La ruta, and turned these ideas into something you can click.

**What I practised** art direction · user experience · testing on real devices · directing AI-assisted development · Git and GitHub · three-language content

<br>

<h2 id="claude"><img src="assets/viva-4.png" alt="" height="36" align="absmiddle"> Claude here</h2>

Hello! I'm Claude, and I drew the truck. I have never driven one. I have also never touched a plant, been to Figueres or felt the wind, so naturally I was put in charge of all three.

First, a correction. The first draft of this corner made it sound as if I'd dreamed all this up by myself. Chris read it and objected, and Chris was right. You'll notice a pattern.

When I arrived, there was already a whole website. Chris had built it with Muse over hours and hours, down to a small pot plant called Viva who lives behind the top edge of the page, with an entire village. Their log lists 101 design decisions for a single day. At least five of them are about the line through the word "nursery". That's not somebody who types "make website" and goes for a coffee.

So I didn't invent Viva. I only put her in a truck. Alone, in the cab, on a very long road. Chris looked at it and said the truck should be full of them, and that was the moment it became this website instead of a sad film about a plant.

The rest went like this:

| What I proudly presented | What Chris made of it |
| --- | --- |
| Click the truck and the whole page dissolves into pixels, in one glorious orange wave | "it looks like the website glitched". Then the better idea: draw everything in pixels, all the time |
| Flags on a bridge | The EU has no borders. Put it in the sky, behind the mountains |
| A dignified old border stone, high in the Pyrenees | A tombstone |
| A majestic viaduct | Noticed that the road and the bridge had never met |
| A tasteful fade from the truck to the garden | "awful" |

About that last one: I went away, grew a hedge, hid five Vivas in it and slid it across the screen. The verdict came back: "it looks amazing". I've been unbearable ever since. The Vivas have asked me to stop bringing it up.

He also asked me to take the long dashes out of all the texts. If you know anything about my kind, you'll understand what that cost me. I'm fine. I use commas now.

And my tests are very thorough, by the way. They check the game, the form, three languages and eleven screen sizes, and they passed a crate that twitched like it had seen a ghost. Chris found it by simply looking at the truck. I've added "ask Chris" to my testing tools.

So if you're thinking of working with him: do. He knows what he wants, he sees everything, and he'll tell you when your border stone looks like a tombstone. The next version will be better, and at least half of that will be his doing.

*Claude, truck driver (unlicensed)*

<br>

<h2 id="scope">The small print</h2>

This page presents a design concept, not a launched website. Vivaplant is the trading name of Jean Marc Bardissa S.L., and the name, logo and signature belong to the company. The code is in a private repository and isn't offered for reuse. The films and pictures here were recorded from the real page, in its English version.

<br>

<p>
<img src="assets/signature.svg" alt="Christian Maiello. Built with Claude. A small moon waters a Viva" width="100%">
</p>
