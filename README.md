# Pattern tracker: standalone setup

Pattern tracker runs entirely in your browser. It reads your pattern PDFs from Google Drive and saves your progress (sections, rows, counters, yarn colors and markup) to a private app folder in your own Drive. You only see that folder's contents through this app. Nothing goes through Claude or any other server.

Setup takes about 15 minutes, once:

1. Put the files on GitHub Pages, which gives the app its web address.
2. Create a Google sign-in for the app in Google Cloud.
3. Add the app to your phone's home screen.

---

## 1. Host it on GitHub Pages (free)

1. On github.com, create a new repository, for example `pattern-tracker`.
   - Make it **Public**. On a free GitHub plan, Pages only works on public repositories.
   - The code has no secrets in it. Your patterns and progress live in your Google Drive, not in the repository.
2. Upload everything in this folder: `index.html`, `config.js`, `sw.js`, `manifest.webmanifest`, the two icons, and the `vendor` folder with its two files. You can drag and drop them under **Add file › Upload files**.
3. Go to **Settings › Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then branch **main** and folder **/ (root)**. Save.
4. After a minute or so, the page shows your address, for example `https://YOUR-NAME.github.io/pattern-tracker/`. You'll need it in step 2.

## 2. Create the Google sign-in

Go to <https://console.cloud.google.com/> and sign in with the Google account that holds your patterns.

1. **Create a project:** use the project picker at the top, choose **New project**, and name it `Pattern tracker`.
2. **Turn on the Drive API:** go to **APIs & Services › Library**, search for **Google Drive API**, and click **Enable**.
3. **Set up the consent screen:** go to **Google Auth Platform**. It may appear as **APIs & Services › OAuth consent screen**.
   - **Branding:** app name `Pattern tracker`, plus your email as the support and contact email.
   - **Audience:** **External**. Under **Test users**, add your own Google account.
   - **Data Access › Add or remove scopes:** add these two, then click **Update** and **Save**:
     - `https://www.googleapis.com/auth/drive.readonly` lets the app see your pattern PDFs.
     - `https://www.googleapis.com/auth/drive.appdata` lets the app keep its private progress folder.
4. **Create the client ID:** go to **Clients › Create client**.
   - Application type: **Web application**.
   - **Authorized JavaScript origins:** add `https://YOUR-NAME.github.io`. Enter only the origin, with no `/pattern-tracker` path and no trailing slash.
   - Click **Create** and copy the **Client ID**. It ends in `.apps.googleusercontent.com`.
5. **Optional, to avoid signing in again every week:** go to **Audience** and click **Publish app** to move it to "In production".
   - While the app is in "Testing", Google expires your approval every 7 days.
   - Published apps that aren't reviewed by Google show a warning that "Google hasn't verified this app". It's your own app, so choose **Advanced › Go to Pattern tracker**. You'll see this once per device.
   - Google limits unverified apps to 100 users, which doesn't matter for personal use.

Then give the app its client ID, either way:

- **Easiest:** edit `config.js` on GitHub and put your client ID between the quotes in `clientId: ''`. Commit, and every device picks it up automatically.
- **Or:** open the app, and it asks you to paste the client ID once on each device.

## 3. Put it on your phone

Open your GitHub Pages address on your phone, then:

- **iPhone or iPad (Safari):** Share button › **Add to Home Screen**.
- **Android (Chrome):** ⋮ menu › **Add to Home screen**, or **Install app**.

It opens full-screen like a regular app.

---

## How sign-in works day to day

- Tap **Sign in with Google** once. Google sign-ins from web apps last about an hour.
- When a sign-in runs out, **you can keep knitting.** Rows, counters and markup save on the phone right away.
- An orange **Sync** button then appears at the top. Tap it to sign back in, which is usually one tap, and everything you did is sent to Drive.
- The app also remembers the pattern you had open and reopens it next time.
- Each PDF is downloaded once per device and kept, so patterns you've opened before also work without a connection.

## Updating the app

Replace the files in the GitHub repository with new versions. Phones pick up the update the next time the app is opened while online.

## Troubleshooting

- **"Error 400: redirect_uri_mismatch" or "origin_mismatch":** the Authorized JavaScript origin doesn't exactly match your GitHub Pages origin. Use `https://YOUR-NAME.github.io`, with no path and no trailing slash.
- **"Access blocked: app has not completed verification":** add your Google account under **Audience › Test users**, or publish the app as described in step 2.5.
- **Sign-in window doesn't appear:** allow pop-ups for your GitHub Pages site.
- **A pattern won't open:** check that it's a PDF. Google Docs and images aren't supported.
