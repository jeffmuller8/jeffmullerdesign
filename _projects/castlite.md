---
layout: project
title: Cast Lite
description: Designing and shipping a lightweight podcast player, from a one-page brief to web, desktop and Android
category: Mobile
project_date: 2026
client: Personal project
role: Product Designer & Builder
image: /assets/images/portfolio/castlite/hero.jpg
thumbnail: /assets/images/portfolio/castlite/hero.jpg
hover_image: /assets/images/portfolio/castlite/web-11-light-theme-v2.png
hide_gallery: true
---

## Summary

<p class="repo-link"><a href="https://github.com/jeffmuller8/LiteCast" target="_blank" rel="noopener"><svg viewBox="0 0 16 16" width="18" height="18" aria-hidden="true" fill="currentColor"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"/></svg>View the code on GitHub</a></p>

Cast Lite is a lightweight podcast player I designed and built for myself, then took from a browser prototype to a web app, Mac and Windows apps, and an Android app with Android Auto, now being readied for Google Play.

It started with one small annoyance. When an episode ended, my podcast app jumped to something I'd half-finished instead of the next episode I'd lined up. Looking closer, I realized no podcast app did the small things well: **find what I want, play it, and stay out of the way.** So I built one that does.

I listen while I'm doing other things, so the app has to run without my attention. This case study is about how the design got there: what I asked for, what broke, and how each problem was resolved.

<div class="brand-sidebar">
    <div class="brand-sidebar__image">
        <img src="/assets/images/portfolio/castlite/store-feature-graphic.jpg" alt="Cast Lite feature graphic: A light and smooth app for your freshest podcasts">
    </div>
    <aside class="brand-sidebar__aside">
        <h4>About the helmet</h4>
        <p>I like podcasts. I like listening to podcasts while I do stuff: mowing, grilling, pretending to fix the fence. And I like beer.</p>
        <p>So the brand pretty much wrote itself. Cast Lite is light and smooth: no bloat, no fiddling, just the next episode, served cold. The helmet is the product vision in hardware form. Two cans, hands free, zero menus.</p>
        <p class="brand-sidebar__fine-print">Please listen responsibly.</p>
    </aside>
</div>

---

## The Design Brief

I started with a short brief to keep the project honest. Every feature had to earn its place against "lightweight."

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item">
            <a href="/assets/images/portfolio/castlite/design-brief.pdf" target="_blank" rel="noopener">
                <img src="/assets/images/portfolio/castlite/design-brief-thumb.png" alt="First page of the Cast Lite design brief">
            </a>
            <p class="gallery-caption"><a href="/assets/images/portfolio/castlite/design-brief.pdf" target="_blank" rel="noopener">Read the full design brief (PDF)</a></p>
        </div>
    </div>
</div>

**The catalyst.** When an episode finished, Pocket Casts jumped to an in-progress episode instead of the next one in my queue. Small, but it happened every day, and it's what pushed me to build my own player.

**Problems I was trying to solve.** Beyond the queue, Pocket Casts had grown bloated, and the basics took more effort than they should.

- **Bloat.** Too much app for the job of playing episodes.
- **Wrong next episode.** When an episode ended, it jumped to an in-progress episode instead of the next unplayed one.
- **Hard to build a clean queue.** Lining up episodes in order took more effort than it should.
- **Subscribing friction.** Adding a new show wasn't as easy as it should be.
- **Missed episodes.** I started missing new episodes from my favorite podcasts and was forced to check each show individually.

I needed a better, more frictionless experience.

**Goals.** Build a podcast app that does the small things well:

- **Show me what's new.** New episodes, and anything I might have missed, up front without digging.
- **Queue handling.** Line up what I want, in the order I want, and have it play that way.
- **A more seamless flow.** From finding a show to playing it to moving on to the next, with nothing in the way.

**The rule.** Make it easy for me to find the podcasts I want to listen to in a seamless way with as little friction as possible.

---

## Features

### Navigation

I went with left-hand navigation because I knew I'd need sub-tabs for things like New, In Progress and Queue. A sidebar leaves room for that second level without burying it. I didn't want bottom navigation on desktop, like on mobile, because the minimized player lives at the bottom and I didn't want to add visual clutter there. On mobile, navigation moves to bottom tabs, and the player stays out of the way until something is playing.

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/feat2-home-new.jpg" alt="Desktop: the sidebar, with New Releases, In Progress and Queue as sub-tabs on Home">
            <p class="gallery-caption">Desktop: the sidebar, with New Releases, In Progress and Queue as sub-tabs on Home</p>
        </div>
        <div class="gallery-item phone-shot phone-shot--bottom">
            <img src="/assets/images/portfolio/castlite/latest-m-home-light.jpg" alt="Phone: the same sections, with navigation in bottom tabs and no player until something is playing">
            <p class="gallery-caption">Phone: the same sections, with navigation in bottom tabs and no player until something is playing</p>
        </div>
    </div>
</div>

### Home: New, In Progress and Queue

Home is where listening starts. New Releases shows what's arrived, In Progress picks up anything I've started, and the Queue is what plays next, in the order I set.

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/feat2-home-inprogress.jpg" alt="In Progress: the time left on each episode I've started">
            <p class="gallery-caption">In Progress: the time left on each episode I've started</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/feat2-home-queue.jpg" alt="Queue: Now Playing, then Up Next in the order I set">
            <p class="gallery-caption">Queue: Now Playing, then Up Next in the order I set</p>
        </div>
    </div>
</div>

### Library

I'd started missing episodes of my favorite shows and was checking them one by one. New Releases is one long list, and sometimes I want a specific show without knowing whether it has anything new. So the Library puts a notification dot on any podcast with new episodes, and I can tell at a glance without scrolling the feed. It also has a filter search, for people like me who follow a lot of podcasts.

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/feat2-library.jpg" alt="Notification dots show which shows have new episodes">
            <p class="gallery-caption">Notification dots show which shows have new episodes</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/feat2-library-filter.jpg" alt="The filter search narrows a big library as you type">
            <p class="gallery-caption">The filter search narrows a big library as you type</p>
        </div>
    </div>
</div>

### Bookmarks

Sometimes I find an episode I want, but not right now: I'm in the middle of something, or it's not the right moment. I needed a way to flag it, because again, the New Releases list gets cumbersome. Bookmarks keep it safe without cluttering the Queue.

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/feat2-bookmarks.jpg" alt="Bookmarks: episodes saved for later, out of the Queue">
            <p class="gallery-caption">Bookmarks: episodes saved for later, out of the Queue</p>
        </div>
    </div>
</div>

### Import and Export

I added OPML import and export early, because I figured most people would be migrating from another app, just like I was. Moving your subscriptions over should take one step, not an afternoon.

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/feat2-settings-opml.jpg" alt="Import & Export in Settings works with most podcast apps">
            <p class="gallery-caption">Import & Export in Settings works with most podcast apps</p>
        </div>
    </div>
</div>

### The Player

I spent a lot of time on the player. On desktop it always lives at the bottom of the screen, and it can expand to full screen. In both views, including on mobile, it shows the queue, so you always know what's coming next.

On mobile, the player disappears unless something is playing. When you start an episode it opens full screen, and you can minimize it whenever you're ready.

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/feat2-mini-player.jpg" alt="The player docked at the bottom, with the queue count above the controls and an expand icon for full screen">
            <p class="gallery-caption">The player docked at the bottom, with the queue count above the controls and an expand icon for full screen</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/feat2-player-rest.jpg" alt="Full screen on desktop: the queue rests beside the player as a narrow column">
            <p class="gallery-caption">Full screen on desktop: the queue rests beside the player as a narrow column</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/feat2-player-hover.jpg" alt="Hover the queue and it widens to show full titles">
            <p class="gallery-caption">Hover the queue and it widens to show full titles</p>
        </div>
        <div class="gallery-item phone-shot phone-shot--bottom">
            <img src="/assets/images/portfolio/castlite/lm-mini-expanded.jpg" alt="Phone: tap the mini player to expand its controls">
            <p class="gallery-caption">Phone: tap the mini player to expand its controls</p>
        </div>
        <div class="gallery-item phone-shot phone-shot--queue">
            <img src="/assets/images/portfolio/castlite/lm-full.jpg" alt="Phone: full screen, with the queue below">
            <p class="gallery-caption">Phone: full screen, with the queue below</p>
        </div>
    </div>
</div>

---

## 1. Web App

I started in Kotlin Multiplatform, but switched on day one to a Next.js web prototype, because design iterates faster in the browser. That prototype became the product.

The first working build was dark, purple and plain: Home with New Releases and In Progress tabs, a Podcast Library, and Search.

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/web-01-first-build.png" alt="First build: New Releases on a dark theme">
            <p class="gallery-caption">First build: New Releases and In Progress as tabs on Home</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/web-02-library.png" alt="Podcast Library grid">
            <p class="gallery-caption">The Podcast Library became its own nav item</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/web-03-search.png" alt="Search results with subscribe buttons">
            <p class="gallery-caption">Search runs on Podcast Index and also accepts a pasted RSS link</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/web-04-show-page.png" alt="Show page with Play Latest and Play All">
            <p class="gallery-caption">Show page: Play All follows the sort order, Unsubscribe is secondary with a confirm, Shuffle removed</p>
        </div>
    </div>
</div>

> **Issue:** The very first render was "just a large picture of a wolf and a random list of podcasts. No UI components."
>
> **Resolution:** Fixed the CSS and Tailwind setup so components rendered at all.

> **Issue:** Subscribing to a show dumped its entire back catalog into New Releases.
>
> **Resolution:** Subscribing adds only each show's newest episode.

> **Issue:** Pressing Play made no sound. The player was only simulating playback.
>
> **Resolution:** A real audio element with volume, mute, skip and speed.

### The queue, where it all started

Add to Queue doesn't start playback. It shows a toast and a live count, "Queue (1)", and the queue supports drag to reorder. Click-to-seek came with it.

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/web-08-show-notes.png" alt="Show notes rendered as formatted HTML">
            <p class="gallery-caption">Show notes, mid-fix: formatted, but a stray "]]&gt;" still leaking through</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/web-09-opml-import.png" alt="Settings with OPML import and export">
            <p class="gallery-caption">OPML import brought over 73 shows from Pocket Casts</p>
        </div>
    </div>
</div>

> **Issue:** Episode durations showed as "1:04:14.1844999…"
>
> **Resolution:** Rounded to whole seconds.

> **Issue:** Show notes were cut off, then unformatted. It took four rounds.
>
> **Resolution:** Parse the full `content:encoded` field and render sanitized HTML. Transcripts follow playback.

> **Issue:** OPML import listed every show as "Unknown Podcast."
>
> **Resolution:** Look each show up by its feed URL.

> **Issue:** "Podcast not found" in the library, and Add didn't save.
>
> **Resolution:** Stop saving empty state before data loaded, and decode IDs correctly.

### Visual direction

I gave the app my own palette: #F5F5F5, #2695C9, #D18D04, #7F35B6 and #172030. The move to a light theme put white in the background and kept grey for surfaces.

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/web-10-palette.png" alt="Five-color palette">
            <p class="gallery-caption">The palette</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/web-11-light-theme-v2.png" alt="Light theme with blue primary and gold progress">
            <p class="gallery-caption">Light theme: blue primary, gold for progress, Google sign-in with Settings under the avatar</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/web-12-search-light-v2.png" alt="Search in the light theme">
            <p class="gallery-caption">Search, with a check for shows I already follow</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/web-14-inset-sidebar-v2.png" alt="Inset sidebar with soft shadows">
            <p class="gallery-caption">Refined: an inset sidebar, 1px strokes, soft shadows and a 25% fill on the selected tab</p>
        </div>
    </div>
</div>

> **Issue:** "Too much purple."
>
> **Resolution:** Blue became the primary color, gold moved to bookmarks and progress (the scrubber got a gold shimmer), and purple was dropped.

**Wrap and stack for mobile.** For mobile, I started by letting the desktop layout wrap and stack: the sidebar became bottom tabs, and rows and controls stacked vertically. From there I kept tweaking the design so it was optimized for every form factor, not just squeezed onto a smaller screen.

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/feat2-home-new.jpg" alt="The same screen on desktop…">
            <p class="gallery-caption">The same screen on desktop…</p>
        </div>
        <div class="gallery-item phone-shot">
            <img src="/assets/images/portfolio/castlite/latest-m-home-light.jpg" alt="…and on a phone">
            <p class="gallery-caption">…and on a phone</p>
        </div>
    </div>
</div>

**Shared components and design language.** I built Cast Lite from a small set of shared components and one design language. I wanted cards across the app to look very similar, even though they do different jobs in different sections. An episode in New Releases, one I've started in In Progress, a bookmark and a queue item share the same shape, stroke, artwork treatment and type. Once you learn one, you know them all.

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item card-strip">
            <img src="/assets/images/portfolio/castlite/card-new-releases.jpg" alt="New Releases: an episode with its queue and play buttons">
            <p class="gallery-caption">New Releases: an episode with its queue and play buttons</p>
        </div>
        <div class="gallery-item card-strip">
            <img src="/assets/images/portfolio/castlite/card-in-progress.jpg" alt="In Progress: the same card, with time left and a progress bar">
            <p class="gallery-caption">In Progress: the same card, with time left and a progress bar</p>
        </div>
        <div class="gallery-item card-strip">
            <img src="/assets/images/portfolio/castlite/card-bookmark.jpg" alt="Bookmarks: the same card, saved for later">
            <p class="gallery-caption">Bookmarks: the same card, saved for later</p>
        </div>
        <div class="gallery-item card-strip">
            <img src="/assets/images/portfolio/castlite/card-queue.jpg" alt="Queue: the same treatment, slimmed to a row you can drag">
            <p class="gallery-caption">Queue: the same treatment, slimmed to a row you can drag</p>
        </div>
    </div>
</div>

At one point I tried a full redesign based on reference options. I saved the old design first, lived with the new one for about an hour, and reverted it ("I dislike it"). I went back to refining the original sidebar design instead. Knowing when to throw work away is part of the process.

### The full-screen player

The full-screen player puts the queue beside it. In October I collapsed it to a vertical tab; today it rests beside the player as a narrow column and widens when you hover it (for a while it also sat faded and greyscale, which I later dropped). Getting there took about fifteen rounds of tuning on the close button, the collapsed width and title wrapping, plus a 0.5x to 2x speed menu.

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/web-16-player-collapsed-v2.png" alt="October: the first full-screen player, with the queue collapsed to a vertical tab">
            <p class="gallery-caption">October: the first full-screen player, with the queue collapsed to a vertical tab</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/latest-d-full-rest.jpg" alt="Today: the queue rests beside the player and widens on hover">
            <p class="gallery-caption">Today: the queue rests beside the player and widens on hover</p>
        </div>
    </div>
</div>

> **Issue:** A 405-episode show stretched the page.
>
> **Resolution:** Pinned the layout to the viewport height so the queue scrolls on its own.

> **Issue:** My podcasts vanished after a refresh or an import. I reported it four times, and each time the cause was different. Saves raced sign-in, and the cloud record had grown to 3.6 MB against a 1 MB limit, which also made the app very slow.
>
> **Resolution:** The device became the primary store, with a slim cloud copy for sync.

> **Issue:** In Progress stayed empty, and every episode started from 0:00. Listening progress was never being saved.
>
> **Resolution:** Save position every 5 seconds, on pause and when an episode ends, then resume from it.

> **Issue:** I'd start an episode on my phone and the Mac didn't know about it.
>
> **Resolution:** The cloud copy keeps only in-progress and bookmarked episodes, and the newest position wins across devices.

I deployed it to the web to test on every device. Later web additions were pinning, a New Releases sort menu (Newest, Pinned First, Most Listened, Oldest, A to Z) and a one-page download site.

---

## 2. Desktop App

When I asked for a Mac app, I remembered that Electron (the approach behind the big desktop players) was more firepower than a lightweight app needs. I went native: a small Swift app that shows the web app and plays audio with AVPlayer, so media keys, headphone buttons and Control Center all work. Google sign-in goes through the default browser and returns to the app.

A Windows version followed in December: the same player in an Edge WebView2 window, with a per-user installer. Both are linked from the landing page.

> **Issue:** I'd been calling it LiteCast, but the app is **Cast Lite**. And my office Wi-Fi blocked the app's vercel.app address.
>
> **Resolution:** Renamed everything to Cast Lite and bought castlite.app. The landing page now lives at castlite.app, and the player at app.castlite.app.

> **Issue:** The Mac and Android icons didn't match.
>
> **Resolution:** A single icon: white mountains and "Cast" on solid navy, used on every platform.

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/store-icon.png" alt="Cast Lite app icon">
            <p class="gallery-caption">The shared app icon</p>
        </div>
    </div>
</div>

---

## 3. Mobile

The mobile web layout was the first time I said, "I'm really happy with the design." It stacks the content, uses bottom tabs instead of a hamburger menu, and has a larger mini player, a slide-up queue drawer and an account overlay behind the avatar. On mobile, the full-screen player shows the queue below the controls instead of beside them.

Then I refined it from daily use:

- The library became a compact list. I tried 30px thumbnails, then settled on 50px, with the same sort menu as New Releases.
- The new-episode count moved off the New Releases tab and onto each show's thumbnail as a blue badge.
- Every episode shows Unplayed, In Progress (with time left) or Played, with filter chips on the show page.
- A circular +/- toggle on every episode card adds it to the queue or takes it off.
- The mini player minimizes to a single row with a chevron or a swipe.
- Library search: a magnifying glass that widens into a text box, with an X to close it.
- A System theme that follows the phone's light and dark setting.

<p><em>Captured from the latest build at phone size, the same app the Android build loads, signed out with public podcasts.</em></p>

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item phone-shot phone-shot--full">
            <img src="/assets/images/portfolio/castlite/lm-nr-expanded.jpg" alt="New Releases, with episode status and the player expanded with its skip controls. The filled queue button shows the episode is already in the queue">
            <p class="gallery-caption">New Releases, with episode status and the player expanded with its skip controls. The filled queue button shows the episode is already in the queue</p>
        </div>
        <div class="gallery-item phone-shot">
            <img src="/assets/images/portfolio/castlite/lm-inprogress.jpg" alt="In Progress with time left. Tapping the card plays it, and it never auto-plays">
            <p class="gallery-caption">In Progress with time left. Tapping the card plays it, and it never auto-plays</p>
        </div>
        <div class="gallery-item phone-shot">
            <img src="/assets/images/portfolio/castlite/lm-queue.jpg" alt="The Queue">
            <p class="gallery-caption">The Queue: Now Playing, then Up Next with drag to reorder</p>
        </div>
        <div class="gallery-item phone-shot">
            <img src="/assets/images/portfolio/castlite/lm-library.jpg" alt="The library as a compact list with new-episode badges, and the mini player minimized to one row">
            <p class="gallery-caption">The library as a compact list with new-episode badges, and the mini player minimized to one row</p>
        </div>
        <div class="gallery-item phone-shot">
            <img src="/assets/images/portfolio/castlite/lm-full-desc.jpg" alt="Full screen, with the episode description open below the title">
            <p class="gallery-caption">Full screen, with the episode description open below the title</p>
        </div>
        <div class="gallery-item phone-shot">
            <img src="/assets/images/portfolio/castlite/lm-search.jpg" alt="Search">
            <p class="gallery-caption">Search: Podcast Index results, with a check for shows I follow</p>
        </div>
    </div>
</div>

> **Issue:** Playback stopped when my phone screen turned off, or when I switched to Messages or Settings. Over a week I tried an attached audio element, auto-resume, a watchdog, and a playback log I could copy from Settings to diagnose it on my Pixel. Each one helped a little, but Chrome kept pausing in the background.
>
> **Resolution:** I stopped fighting the browser. I shipped the web app for computers and built a real Android app (Capacitor), where episodes play through a native media service. Audio now keeps going with the screen off, and the lock screen has back 10s and forward 30s.

> **Issue:** New episodes showed up late, sync was slow, and thumbnails flashed while scrolling.
>
> **Resolution:** Read each feed directly alongside Podcast Index, recheck when the app returns to the foreground, show the saved library right away, and use small cached artwork with a capped fade-in.

> **Issue:** I wanted to tap an In Progress card and just have it play.
>
> **Resolution:** Tapping the card plays it.

Before calling it ready, I ran a security pass. It locked the database to each signed-in user, sanitized show notes from untrusted feeds, and blocked the feed fetcher from reaching internal addresses, with a test for each fix. I also added private podcast links, for paid feeds from Patreon, Supercast and Substack.

---

## 4. Android Auto

I listen in the car, so Android Auto was the natural next surface. The car can browse In Progress, New Releases, Up Next and the Library, and an episode picked in the car resumes where I left it.

> **Issue:** With the app closed on the phone, the car didn't move on to the next queued episode, which broke the very thing that started the project.
>
> **Resolution:** The native player carries on through Up Next on its own, and Up Next is saved so it survives restarts.

> **Issue:** I couldn't find Cast Lite in the car, or in Android Auto's settings.
>
> **Resolution:** Android Auto hides apps that weren't installed from the Play Store. Turning on Unknown sources in its developer settings made it appear, and that pushed the Play Store release up the list.

> **Issue:** It played fine in the car, but what I listened to there didn't sync to my other devices.
>
> **Resolution:** The phone's player now uploads positions recorded in the car straight to my account, without opening the app.

> **Issue:** There were no back 10s or forward 30s buttons on the car screen, and the steering-wheel buttons did nothing.
>
> **Resolution:** Android Auto only draws buttons that send a custom command, so the skip buttons now do. Next and previous on the wheel skip forward 30s and back 10s.

---

## 5. Shipping to the Store

Getting to Google Play was its own design problem. The app needed:

- A signed release build and upload key
- A privacy policy and an account-deletion page at castlite.app
- An in-app way to delete your account and its cloud data, after Google confirms it's you
- A Play Store icon, a feature graphic and phone screenshots

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/site-landing-desktop.jpg" alt="The castlite.app landing page on desktop">
            <p class="gallery-caption">castlite.app today: downloads for macOS, Windows and Android, the Web Player, and the Privacy and Delete account pages Google Play requires</p>
        </div>
        <div class="gallery-item phone-shot">
            <img src="/assets/images/portfolio/castlite/site-landing-phone.jpg" alt="The castlite.app landing page on a phone">
            <p class="gallery-caption">The same page on a phone</p>
        </div>
    </div>
</div>

On my side, that meant verifying my identity and answering Google's trader-status question as a developer. The privacy and account-deletion pages were added to castlite.app on December 9, and in the meantime the Mac, Android and Windows builds are available there as direct downloads.

---

## The latest

Where the app stands today, captured from the current build with a few episodes queued and something playing.

### Mobile

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item phone-shot">
            <img src="/assets/images/portfolio/castlite/latest-m-home-dark.jpg" alt="Home, dark">
            <p class="gallery-caption">Home, dark</p>
        </div>
        <div class="gallery-item phone-shot">
            <img src="/assets/images/portfolio/castlite/latest-m-home-light.jpg" alt="Home, light">
            <p class="gallery-caption">Home, light</p>
        </div>
        <div class="gallery-item phone-shot">
            <img src="/assets/images/portfolio/castlite/lm-library.jpg" alt="Library, with new-episode dots">
            <p class="gallery-caption">Library, with new-episode dots</p>
        </div>
        <div class="gallery-item phone-shot phone-shot--bottom">
            <img src="/assets/images/portfolio/castlite/lm-mini.jpg" alt="Player, minimized">
            <p class="gallery-caption">Player, minimized</p>
        </div>
        <div class="gallery-item phone-shot phone-shot--bottom">
            <img src="/assets/images/portfolio/castlite/lm-mini-expanded.jpg" alt="Player, minimized and expanded">
            <p class="gallery-caption">Player, minimized and expanded</p>
        </div>
        <div class="gallery-item phone-shot phone-shot--queue">
            <img src="/assets/images/portfolio/castlite/lm-full.jpg" alt="Player, full screen with the queue below">
            <p class="gallery-caption">Player, full screen with the queue below</p>
        </div>
        <div class="gallery-item phone-shot phone-shot--bottom">
            <img src="/assets/images/portfolio/castlite/lm-mini-queue.jpg" alt="Expanded player with the queue open">
            <p class="gallery-caption">Expanded player with the queue open</p>
        </div>
    </div>
</div>

### Desktop

<div class="project-gallery">
    <div class="gallery-grid">
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/latest-d-home.jpg" alt="Home, with the player docked">
            <p class="gallery-caption">Home, with the player docked</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/latest-d-library.jpg" alt="Library">
            <p class="gallery-caption">Library</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/latest-d-docked-queue.jpg" alt="Docked player with the queue open">
            <p class="gallery-caption">Docked player with the queue open</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/latest-d-full-rest.jpg" alt="Full screen, queue at rest">
            <p class="gallery-caption">Full screen, queue at rest</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/latest-d-full-hover.jpg" alt="Full screen, hovering the queue">
            <p class="gallery-caption">Full screen, hovering the queue</p>
        </div>
        <div class="gallery-item">
            <img src="/assets/images/portfolio/castlite/latest-d-full-desc.jpg" alt="Full screen, with the episode description open">
            <p class="gallery-caption">Full screen, with the episode description open</p>
        </div>
    </div>
</div>

---

## Outcome and Reflection

The brief's success test was simple: no manual queue fixes after an episode ends, and subscribing in under 30 seconds.

A few things I'd keep doing:

- **Sweat the small things.** Finding, playing and moving on to the next episode are where a podcast app earns trust.
- **Prototype in the medium.** Switching to a browser prototype on day one made every refinement cheaper.
- **Know when to stop fighting.** A week of background-playback workarounds ended with one native decision that fixed it for good.
- **Throw work away.** The reverted redesign made the original stronger.

<p class="repo-link"><a href="https://github.com/jeffmuller8/LiteCast" target="_blank" rel="noopener"><svg viewBox="0 0 16 16" width="18" height="18" aria-hidden="true" fill="currentColor"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"/></svg>View the code on GitHub</a></p>

<p class="photo-credit">Hero photo by Chuck on Pexels</p>
