# A Little Note for Your Day

A birthday page with a private editor at `/editor`. Your messages are saved on Netlify, so you can change them any time without redeploying.

## Publish (3 steps, no settings to configure)

Netlify needs the project to come from GitHub so its backend can run (drag-and-drop cannot do this).

1. **Put it on GitHub.** At github.com, create a free account, click **New repository**, then **uploading an existing file**. Unzip this project and drag in everything inside the `birthday-site` folder (keep the folders). Click **Commit changes**.
2. **Deploy on Netlify.** At netlify.com, sign up with GitHub, click **Add new project → Import an existing project → GitHub**, choose your repository, and click **Deploy**. Wait about a minute.
3. **Open `https://YOUR-SITE.netlify.app/editor`.** The first visit asks you to create your password. Do this straight away. 

That's it. Send her the main address (without `/editor`).

## Editing later
Go to `/editor`, log in, change the text, **Save changes**. The page updates immediately on every device. A blank line starts a new paragraph; a single line break stays a line break. You stay logged in for 7 days.

## Good to know
- The page already contains your final messages for Sidra, so there is nothing to paste unless you want to change something.
- Forgot the password? In Netlify, add the variables `EDITOR_PASSWORD` (new password) and `SESSION_SECRET` (any random 32+ characters), then redeploy. They override the saved password.
- The password is never stored in the page's code. The server stores only a salted hash.
- Fonts load from Google Fonts, with Georgia and system fonts as fallback.
