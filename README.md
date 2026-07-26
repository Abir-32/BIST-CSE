# BIST CSE 15th Batch — Smart Class Management Portal

A complete class portal: Home, Routine, Subjects, Daily Updates, Notice Board,
Teachers, Study Materials, Useful Links, Gallery, Search, and a full Admin
Panel with Create/Read/Update/Delete for every section, image/file upload,
Light/Dark mode, and mobile-responsive design in your white + tawny
(`#C57636`) theme.

**No build tools needed.** It's plain HTML/CSS/JS + Supabase — open the
files in a browser or upload them to any static host.

---
## বাংলায় সংক্ষেপে (Quick summary in Bangla)

এটা একটা সম্পূর্ণ ওয়েবসাইট — সব পেজ (Home, Routine, Subjects, Notice, Teachers,
Materials, Links, Gallery, Search) এবং একটা **Admin Panel** যেখান থেকে তুমি
Login করে সব কিছু (Notice, Routine, Subject, Daily Update, Teacher, ছবি,
ফাইল) Add/Edit/Delete করতে পারবে। Website Publish করার পর যে কেউ Login
ছাড়াই সব Tab/Page দেখতে পারবে, কিন্তু শুধু তুমি (Admin) Login করলে
পরিবর্তন করতে পারবে।

**Admin ID/Password তোমাকে নিজেই বানাতে হবে** — কারণ এটা তোমার নিজের
Supabase অ্যাকাউন্টে থাকবে, আমি বাইরে থেকে কোনো account বানিয়ে দিতে পারি না
এবং সেটাই তোমার জন্য নিরাপদ (শুধু তুমি জানবে password)। নিচের ধাপ ৫-এ
কীভাবে বানাবে তা দেখানো আছে — মাত্র ২ মিনিট লাগবে।

---

## Step 1 — Create a free Supabase project

1. Go to https://supabase.com → **Start your project** → sign up (free).
2. Click **New Project**. Pick any name (e.g. `bist-cse-15th`), set a
   database password (save it somewhere), choose the closest region, create.
3. Wait ~1 minute for the project to finish setting up.

## Step 2 — Create the database tables

1. In your Supabase project, open **SQL Editor** (left sidebar).
2. Click **New query**, then open `sql/schema.sql` from this folder, copy
   its entire contents, paste it in, and click **Run**.
3. This creates all 10 tables, security rules, and the storage bucket.

## Step 3 — Confirm the storage bucket

`schema.sql` already creates a bucket called `uploads` and makes it public.
To double check: go to **Storage** in the sidebar — you should see an
`uploads` bucket. If it's missing, create it manually (name: `uploads`,
toggle **Public bucket** on) and re-run the storage policy section at the
bottom of `schema.sql`.

## Step 4 — Get your API keys

1. Go to **Project Settings** (gear icon) → **API**.
2. Copy the **Project URL** and the **anon public** key.
3. Open `js/config.js` in this folder and paste them in:
   ```js
   const SUPABASE_URL = "https://xxxxxxxx.supabase.co";
   const SUPABASE_ANON_KEY = "eyJhbGciOi...";
   ```

## Step 5 — Create your Admin login (this is your ID/password)

1. In Supabase, go to **Authentication** → **Users** → **Add user**.
2. Enter any email (it doesn't need to be real, e.g. `admin@bist15.com`)
   and a password you'll remember. Click **Create user**.
3. That email + password is now your Admin login for the website —
   go to `admin/login.html` on your published site to sign in.
4. You can add more admin accounts the same way (e.g. for Assistant CR),
   or change your password anytime from that same Users page.

## Step 6 — Publish the website

Because this is a plain static site, you can publish it for free in a few
ways:

**Easiest — Netlify Drop**
1. Go to https://app.netlify.com/drop
2. Drag the whole `bist-portal` folder onto the page. Done — you get a live
   URL instantly.

**Also easy — Vercel / GitHub Pages**
1. Push this folder to a new GitHub repository.
2. On Vercel: **New Project** → import the repo → Deploy (no build command
   needed, framework preset: "Other").
3. On GitHub Pages: repo **Settings** → **Pages** → deploy from the `main`
   branch.

**Also works:** just open `index.html` directly in a browser for local
testing — everything already talks to your live Supabase project.

## Step 7 — Add your real content

Log into `/admin/login.html` and, from the sidebar, fill in order:
1. **Banner / Settings** — site title, hero text, logo, banner image
2. **Teachers** — add teachers first (subjects link to them)
3. **Subjects** — add each subject and its resource links
4. **Routine** — build the weekly class schedule
5. **Notice Board**, **Daily Updates**, **Study Materials**, **Useful
   Links**, **Gallery**, **Admin Info** — as needed

Every page on the public site updates automatically — nothing is
hardcoded, so any edit in the Admin Panel appears immediately for all
visitors.

---
## What's included

```
index.html            Home page
routine.html           Weekly routine (day tabs)
subjects.html          Subject list
subject.html           Subject detail + daily updates + resources
notices.html            Notice board (filter by type)
teachers.html            Teacher directory
materials.html           Study materials (filter by category)
links.html               Useful links
gallery.html              Photo gallery
search.html               Global search
admin/login.html          Admin login
admin/dashboard.html      Admin dashboard with stats
admin/manage.html         Generic CRUD panel for every section (?tab=...)
css/style.css              White + tawny (#C57636) theme, light/dark mode
js/config.js                Your Supabase URL + anon key go here
js/*.js                     Page logic
sql/schema.sql               Full database schema + security rules
```

## Notes

- **Theme colors** are set with CSS variables at the top of
  `css/style.css` (`--tawny`, `--tawny-dark`, etc.) — change them there if
  you ever want a different shade.
- **Security**: anyone can *view* every page without logging in; only a
  signed-in admin (created in Step 5) can add, edit, or delete content —
  enforced at the database level (Row Level Security), not just hidden in
  the interface.
- **File uploads** (photos, PDFs, PPTs, ZIPs) go straight into your
  Supabase Storage `uploads` bucket from the Admin Panel.
- Want more sections later (Attendance, QR Attendance, GPA Calculator,
  etc.)? The same generic Admin CRUD pattern in `js/admin-manage.js` can be
  extended with a new module + table.
