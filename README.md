# GrammarGiggle 😄

**Grammar made simple, puns made fun — and every pun teaches you something.**

Live site (after GitHub Pages is enabled): https://Raja9812.github.io/Grammargiggle/

Most pun sites just list jokes. GrammarGiggle explains *why* each pun works,
so you learn homophones, double meanings, apostrophes and vocabulary while you laugh.

## Inside
- 🎭 Pun collections — each pun with a "why it works" grammar explanation and copy button
- 📚 Grammar lessons — homophones, their/there/they're, apostrophes, double meanings, tenses
- 🃏 Vocabulary flip cards
- 📝 Grammar Test — 10 multiple-choice questions, explanations, score at the end
- 🌍 IELTS Practice — Reading-style questions, Writing Task 2 with 40-minute timer and word counter, Speaking topics, band-estimate guidance (practice only, not official IELTS)
- 🎮 Grammar and Tenses Game — points, levels that upgrade (Beginner → Tense Master), streaks, lives, progress bar, score saved in browser localStorage
- 📰 Articles — grammar / puns / vocabulary / IELTS / tenses articles, with category filter
- 💬 Viewer comments — comment under any article (name + comment, date shown); commenters can delete their own, admin can delete any
- ✍️ Write for GrammarGiggle — viewers submit articles; admin approves, edits or rejects them in a moderation queue; approved articles publish with the viewer's name as author
- 🔐 Admin — write, edit, publish/unpublish and delete articles, moderate submissions and comments

## Admin: writing articles

1. Open the site, go to **🔐 Admin**.
2. Default admin passcode: **`giggle-admin-2026`** — change it before sharing the site widely (see below).
3. Fill in title, category, excerpt, tags and body. Formatting is markdown-lite:
   `## Heading`, `**bold**`, `*italic*`, `- list item` (toolbar buttons insert these).
4. Tick **Published** to show it in Articles, or leave unticked to save a draft.
5. **Save Article.** Published articles appear in the Articles section immediately.

### Important honesty note about admin security
This is a static GitHub Pages site — there is **no server and no real login**.
The passcode is only a simple gate in the page code (stored as a hash, not plain text),
and articles are saved in **your browser's localStorage**. That means:
- Articles you write show on **your browser/device**, not automatically for every visitor.
- Anyone technical could bypass the passcode gate. It stops casual visitors, not attackers.
- True secure admin (real accounts, articles visible to everyone instantly) needs a
  backend or CMS later (e.g. a headless CMS or a small server). This admin is the
  free static-site version.

### Making articles permanent + Google-indexed (the workflow)
1. Write and publish the article in Admin.
2. Click **Export Articles JSON** — or **Download article HTML** on one article
   (a ready-made SEO page with title, meta description and canonical URL).
3. Send the file to Muse, or commit it to the `grammargiggle` GitHub repo
   (article HTML goes in an `articles/` folder).
4. Once committed and GitHub Pages rebuilds, the article is a permanent page
   that Google can index via Search Console + sitemap.
5. **Import Articles JSON** restores your articles on another browser/device.

### Changing the admin passcode
In `index.html`, find `ADMIN_HASH`. Compute the hash of your new passcode with
the site's `ggHash()` function (browser console: `ggHash("your-new-passcode")`)
and replace the value. Note the honesty note above: this is a casual gate, not real security.

## Viewer comments and article submissions

- **Comment:** open any article, write your name and comment, post. You can delete
  your own comments from the same browser; the admin can delete any comment from
  **🔐 Admin → Comment Moderation**.
- **Publish an article:** go to **✍️ Write**, fill in name, title, category,
  excerpt, tags and body (markdown-lite), then **Submit for Review**.
  The submission enters the admin moderation queue as *pending*.
  Admin opens **🔐 Admin → Pending Viewer Submissions** and can
  **Approve & Publish** (appears in Articles with your name), **Edit before
  publishing** (loads into the editor), or **Reject**.
- **Make it permanent:** after submitting, click **Download my submission JSON**
  and send the file to the admin / Muse to commit to the `grammargiggle` repo
  as a permanent, Google-indexable page.

### Honest limits (static site)
Comments and submissions are stored in the **browser's localStorage**, so they
are visible in that browser, not automatically shared with every visitor.
Truly shared comments/submissions for all visitors need a backend or comments
service — next upgrade options: **Giscus (GitHub Discussions)** for comments,
or **Firebase / a small API** for comments + submissions. The code keeps all
storage behind one `ggStore` adapter so a backend can replace localStorage
later without rewriting the UI. No fake comments or fake viewer names are seeded.

## Run it
Open `index.html` in any browser, or visit the GitHub Pages link above.
