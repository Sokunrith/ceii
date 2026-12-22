# CEII website

The website of the Cambodia Education Innovation Institute. It is plain HTML, CSS and JavaScript, runs free on GitHub Pages, and has its own editor.

## Turn the website on (once)

1. Open this repository on GitHub. It must be **Public** (free accounts can only use Pages on public repositories): **Settings → General → Danger Zone → Change visibility**.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set **Branch** to **main** and the folder to **/ (root)**. Press **Save**.
5. Wait one or two minutes and refresh. The address appears at the top: `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`

## Edit the website

1. Open `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/admin.html`.
2. Choose a part of the website on the left and change it. The preview updates as you type.
3. Press **Publish**. The first time, the editor asks for a GitHub token and shows how to make one (**Only select repositories** → this repository; **Contents: Read and write**).
4. The live website updates in a minute or two.

You can change all text, prices, services, tables, courses, people, news, pictures, menu links and colours, and add new services and pages. Khmer text works in every field.

Without a token: press **Download content**, then upload `content.js` to this repository in place of the old file.

The editor page itself can be opened by anyone, but nobody can publish without a token. Keep yours private. If you lose it, delete it under GitHub **Settings → Developer settings → Personal access tokens**.

## Before you share the address

- Add an email address under **Contact**. The enquiry form stays hidden until you do.
- Check the indicative fees under **Services**.
- Add names and photos under **About page → People**.
- Confirm the institute's name is available for registration.

## Use your own domain (optional)

Buy a domain, enter it under **Settings → Pages → Custom domain**, and follow GitHub's DNS instructions.

## Files

| File | What it is |
|---|---|
| `content.js` | All words, prices and links. The editor changes this file. |
| `admin.html`, `js/admin.js`, `css/admin.css` | The editor |
| `index.html`, `services.html`, `about.html`, `contact.html`, `page.html` | Pages |
| `js/app.js` | Draws the pages from `content.js` |
| `css/` | Design: `tokens.css` (colours, sizes), `components.css`, `site.css` |
| `images/`, `fonts/` | Pictures and the Kantumruy Pro typeface (SIL Open Font License) |
