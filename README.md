## Nirav Niyaran

Video editor, now learning to build software.

I started editing in DaVinci Resolve at 19 and spent a year in content moderation. Recently I started making
things of my own: a blog to write down what I learn, a coffee website with real sign-up, and a Mac app for my keyboard and mouse.

---

### <img src="assets/icons/scroll.svg" width="22" height="22" align="top"> Built: nirav.blog

**[nirav.blog](https://nirav.blog)** is my finished blog, where I write about what I've learned. It has three posts
so far: getting started with video editing in DaVinci Resolve, a year of content moderation, and an iPhone 17 review.

The code is private, so here's a quick look at how it works:

- Built with Hugo & claude and my own design. Each post is a simple Markdown file.
- Posts show up as cards that you can filter by topic and sort.
- The menu bar looks like Apple's Liquid Glass, and on phones you can drag it to the top or bottom.
- Slower phones get a lighter version, so it stays smooth.
- It goes live on Cloudflare Pages every time I push to GitHub.

**Built with** `Hugo` `Go templates` `HTML` `JavaScript` `CSS` `SVG filters` `Cloudflare Pages`

### <img src="assets/icons/bean.svg" width="22" height="22" align="top"> Built: Kuppa, a coffee website

<a href="https://github.com/Nirav-exe/coffee-website"><img src="assets/kuppa-logo.svg" alt="Kuppa logo" width="72" height="72"></a>

**[Kuppa](https://github.com/Nirav-exe/coffee-website)** is a cozy coffee guide that only opens after you sign up.
It covers six coffees, four kinds of beans and six coffee machines, all with my own SVG drawings.

I made it mainly to try **Supabase**. I wanted to learn how a real backend handles sign-up, email confirmation
and logins without writing a server myself, so the coffee guide is the fun part and Supabase is the point.

<a href="https://supabase.com"><img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase"></a>

- Plain HTML, CSS and JavaScript, no framework.
- Sign-up and login run on Supabase Auth, with an email confirmation link before you get in.
- The guide page checks for a logged-in session first and sends everyone else to the login page.
- Keys stay out of GitHub: only the public key is used in the browser.

**Built with** `Supabase Auth` `supabase-js` `HTML` `CSS` `JavaScript` `SVG`

### <img src="assets/icons/spark.svg" width="22" height="22" align="top"> Now building: Kursor

<img src="assets/kursor-card.svg" alt="Kursor: one native Mac app for a gaming keyboard and mouse" width="100%">

**Kursor** replaces Logitech G HUB and a Windows-only keyboard app with one
small menu bar app for my EvoFox Ronin keyboard and Logitech G502 mouse.

- Speaks three USB protocols itself: Evision keyboards, Logitech HID++ 2.0 and HID LampArray (Dynamic Lighting).
- Turns whatever the Mac is playing into an equaliser across the keys, through a Core Audio tap. Nothing is recorded.
- One click switches both devices between Coding, Gaming and Music profiles, or the front app does it for you.
- No network code at all, 83 unit tests, CI on every push.
- Next up: macros and button mapping.

**Working on** `Swift` `SwiftUI` `AppKit` `IOKit HID` `Core Audio` `GitHub Actions`

### <img src="assets/icons/coffee.svg" width="22" height="22" align="top"> Support

If something I made saves you a vendor app, a coffee keeps me building.

<a href="https://buymeacoffee.com/niravniyarb"><img src="https://img.shields.io/badge/Buy_me_a_coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy me a coffee"></a>

<sub>Things I learned, while figuring it all out · <a href="https://nirav.blog">nirav.blog</a></sub>
