# foliopals

**Review a portfolio. Get yours reviewed. Become pals!**

### ▶ Try it live: **[foliopals.shelby-kho.workers.dev](https://foliopals.shelby-kho.workers.dev)** · jump straight into the app: **[foliopals.shelby-kho.workers.dev/app](https://foliopals.shelby-kho.workers.dev/app.html)**

![foliopals in 20 seconds: pick a portfolio, review it, yours opens, a review comes back, stamp it](./demo.gif)

*In 20 seconds: click "Start here", look around their site, write a review, and your own portfolio unlocks. A review lands in your mailbox, and you stamp it.* ([MP4 version](./demo.mp4))

foliopals is a whiteboard of portfolios for early-career designers. Give one honest and intentional review, and your own portfolio unlocks one review back. People who swap reviews become pals.

- **Landing page:** `index.html`
- **Interactive app:** `app.html` (49 made-up designers, so you can try the whole loop right away)

## Why

Job hunting as a junior designer usually means sending portfolios into silence and nitpicking your own site alone. Most designers would happily give someone else their thoughts, if they got honest thoughts back. foliopals makes that trade fair and structured.

## How it works

- **Give one, get one.** Your portfolio starts sealed on the board. Every review you send opens yours for one review back.
- **Owed people first.** The board sorts itself so people who've given more than they've received sit at the top left.
- **Structured, honest reviews.** Each review answers 3 questions, each with a minimum length (pins on the screenshot are optional, for when you want to be specific):
  1. Where did you stop or get lost?
  2. What would you change first, and why?
  3. One thing to keep.

  Compliments go in a separate Props box and don't count as feedback, so nobody gets away with "looks clean!".
- **Pick your tone.** Everyone chooses Be gentle, Be straight or Roast me. Reviewers see it before they write.
- **Stamps, not stars.** When a review helps you, you stamp it: ✺ SUPER helpful, ✦ Insightful, ◎ Precise or ♥ Kind. Stamps collect in the reviewer's album, so good reviewers are easy to find.
- **Pals are earned.** You become pals only by reviewing each other. There are no friend requests and no DMs. Pals can ask each other for a second look after an update, and can be pals on LinkedIn.
- **Moderated for quality.** The rules that keep reviews useful:
  - minimum lengths
  - copy-paste detection
  - a Report button on every review, comment and profile, read by a human
  - lazy reviews sink your own card down the board
- **Phone or desktop.** Reviewers open your live site beside the questions, at desktop or phone size. Owners pick which one reviewers see first.
- **Boards for any group.** Events and portfolio nights, schools and bootcamps, communities, hackathons and workshops can start their own board, open or invite-only, with their colours, mods, a shared timer, a live schedule and "follow the mod".
- **Free.** Always free for people who review. Running costs are public, and donations (via Stripe) only pay for servers.

## What's real in this build

The app demo uses 49 made-up designers so you can try the full flow. Click any portfolio and give feedback, and your own portfolio opens for a review back.

Wired to a real backend (Supabase):
- **Sign in with email.** Passwordless magic link via Supabase Auth, at onboarding → "Continue with email". Sessions persist, so you stay signed in.
- **Waitlist:** "Get one email at 15" saves to Supabase.
- **Feedback notes:** "Thoughts on this site?" saves to Supabase.

## Tech

- Plain HTML, CSS and vanilla JavaScript. No build step.
- [Supabase](https://supabase.com) for Auth and Postgres, with row-level security.
- Stripe Payment Links for optional donations.
- Hosted on Cloudflare Pages.
- Fonts: Benne and Familjen Grotesk (Google Fonts).

## Project structure

```
index.html   landing page
app.html     interactive app (board, reviews, mailbox, profiles, clubs)
*.webp       illustrations (pins, paperclips, desk objects, hero shots)
demo.gif     20-second demo
```

## Supabase setup

The publishable key in `app.html` is meant to be public. Row-level security protects the data. Run this in the Supabase SQL editor:

```sql
create table public.waitlist (id bigint generated always as identity primary key, email text not null, created_at timestamptz default now());
create table public.notes (id bigint generated always as identity primary key, body text not null, email text, created_at timestamptz default now());
alter table public.waitlist enable row level security;
alter table public.notes enable row level security;
create policy "anyone can join waitlist" on public.waitlist for insert to anon, authenticated with check (true);
create policy "anyone can send a note" on public.notes for insert to anon, authenticated with check (true);
```

Then go to Authentication → URL Configuration and add your site URL (for example `https://foliopals.shelby-kho.workers.dev`) to Site URL and Redirect URLs, so magic links come back to the site.

## Run locally

Open `index.html` in a browser, or serve the folder with any static server.

## Roadmap

- Real boards stored in Supabase: portfolios, reviews, stamps, threads and pals.
- Google and LinkedIn sign-in.
- Email notifications when a review lands.
- Hosted pen pal clubs for design communities.

Made by Shelby Kho, for designers finding their first job.
