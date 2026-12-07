# Set up your site editor (one time, about 15 minutes)

When this is done you'll log in at **yoursite/admin** and change any text, colour, picture, project, social link or your CV, then press **Publish**. The live site updates in about a minute.

You need two free accounts: **GitHub** (stores your site files) and **Netlify** (hosts the site and runs the login).

## 1. Put the files on GitHub
1. Sign up at github.com.
2. Click **+** (top right) → **New repository**. Name it `mercy-portfolio`, keep it Public or Private, and click **Create repository**.
3. On the new repository page click **uploading an existing file**.
4. Unzip this folder on your computer, open it, select **everything inside it** (index.html, admin, assets, content, SETUP.md) and drag it onto the page.
5. Click **Commit changes**.

## 2. Host it on Netlify
1. Go to app.netlify.com and sign up **with GitHub**.
2. Click **Add new project → Import an existing project → GitHub**, allow access, and pick `mercy-portfolio`.
3. Leave the build command empty and the publish directory empty (or `/`). Click **Deploy**.
4. Your site is live at an address like `something.netlify.app`. You can rename it under **Project configuration → Change project name**, or add your own domain later.

## 3. Turn on the login
In your Netlify project:
1. Go to **Project configuration → Identity** and click **Enable Identity**.
2. Under **Registration**, choose **Invite only** so no one else can sign up.
3. Under **Services → Git Gateway**, click **Enable Git Gateway**.
4. Go to the **Identity** tab, click **Invite users**, and enter your email.
5. Open the invite email, click the link, and set your password.

(Netlify sometimes renames menu items; if a name differs slightly, look for "Identity" and "Git Gateway".)

## 4. Edit your site
1. Go to `yoursite.netlify.app/admin` and log in.
2. Pick a section: Colours/video/CV, Home, Services, Projects, Work process, Testimonials, or Contact and socials.
3. Make your changes and click **Publish → Publish now**.
4. Wait about a minute and refresh your site.

### Handy tips
- **New project:** Projects → Add project. Upload a cover picture, set a category (it becomes a filter button), and paste the case study link.
- **Project covers:** a project with no cover shows a purple placeholder in its two colours.
- **New social:** Contact and socials → Add social, choose an icon, paste the link. For email use `mailto:you@example.com`; for phone, `tel:+234…`.
- **New CV:** Colours, video, CV and menu → My CV → upload the new PDF.
- **Video:** keep it MP4 and under about 10 MB so it loads fast.
- **Client testimonials:** add real client words under Testimonials → Client testimonials. Leave the list empty to show the note instead.
