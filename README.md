<h2 align="center">Hi, I'm Nirav 👋</h2>

<p align="center">
  I'm just getting started. I make small, native Mac apps in Swift,<br>
  and I like figuring out how my hardware works, all the way down to the USB reports.
</p>

---

### <img src="assets/icons/spark.svg" width="22" height="22" align="top"> Now building: Kursor

<a href="https://github.com/Nirav-exe/kursor"><img src="assets/kursor-card.svg" alt="Kursor: one native Mac app for a gaming keyboard and mouse" width="100%"></a>

**[Kursor](https://github.com/Nirav-exe/kursor)** replaces Logitech G HUB and a Windows-only keyboard app with one
small menu bar app for my EvoFox Ronin keyboard and Logitech G502 mouse.

- Speaks three USB protocols itself: Evision keyboards, Logitech HID++ 2.0 and HID LampArray (Dynamic Lighting).
- Turns whatever the Mac is playing into an equaliser across the keys, through a Core Audio tap. Nothing is recorded.
- One click switches both devices between Coding, Gaming and Music profiles, or the front app does it for you.
- No network code at all, 83 unit tests, CI on every push.
- Next up: macros and button mapping.

**Built with**<br>
**app** `Swift 6` `SwiftUI` `AppKit` `Liquid Glass` `SwiftPM` `XCTest`<br>
**hardware** `IOKit HID` `HID++ 2.0` `HID LampArray` `report descriptors`<br>
**sound** `Core Audio` `Accelerate / vDSP`<br>
**shipping** `Git` `GitHub Actions` `code signing` `Make`

### <img src="assets/icons/scroll.svg" width="22" height="22" align="top"> Built: nirav.blog

**[nirav.blog](https://nirav.blog)** is my blog, and it's finished. It's where I write down things I learned while
figuring it all out. So far: how I started editing in DaVinci Resolve at 19, a year of content moderation work, and my
review of the iPhone 17 and its A19 chip. The code stays private, so here's how it works.

- **Hugo, with my own theme.** No ready-made theme: every page layout is my own Hugo template. A post is a Markdown
  file with a title, a summary, a category, a stamp like "5 min read" and a cover image.
- **Posts as index cards.** The home page shows each post as a numbered card, like `DVR-001`, in its category's
  colour. Tabs filter by category, and a button sorts by oldest, newest or A to Z.
- **Liquid Glass in a browser.** The header keeps a live copy of the page and bends it through an SVG filter, so it
  looks like Apple's glass tab bar. Press a tab and a glass lens lifts up and slides under your finger, with colours
  splitting at its edge. On phones you can drag the whole bar to the top or bottom of the screen and it springs into place.
  This part took the most work.
- **Kind to slow phones.** A phone with 2 GB of memory or less, or one that scrolls the page at under about 22 frames a
  second, gets a lighter version without the live glass.
- **Small touches.** Dark and light themes that load without a flash, a header that tucks away when you stop moving,
  and an easter egg if you click my name.
- **Static and locked down.** Cloudflare Pages publishes it from GitHub on every push. Strict security headers (a
  content security policy, HSTS, no framing) and no framework: about 700 lines of plain JavaScript and 650 of CSS.

**Built with** `Hugo` `Go templates` `Markdown` `JavaScript` `CSS` `SVG filters` `Cloudflare Pages`

### <img src="assets/icons/shield.svg" width="22" height="22" align="top"> How I build

- **I build what I use.** Kursor runs my own keyboard and mouse.
- **Tested means tested.** If a device hasn't been tried on real hardware, the README says so.
- **Private by default.** My apps don't phone home: no analytics, no trackers.
- **Gentle on hardware.** Writes that wear a device's memory are rate-limited.

### <img src="assets/icons/coffee.svg" width="22" height="22" align="top"> Support

If something I made saves you a vendor app, a coffee keeps me building.

<a href="https://buymeacoffee.com/niravniyarb"><img src="https://img.shields.io/badge/Buy_me_a_coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy me a coffee"></a>

<p align="center"><sub>always plugging something in · say hi on GitHub or at <a href="https://nirav.blog">nirav.blog</a></sub></p>
