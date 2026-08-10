# Big Parking — Production Site Setup

## 1. Get a Web3Forms access key (60 seconds)
1. Go to https://web3forms.com
2. Enter the email where leads should arrive (Jimmy's business email)
3. Click "Create Access Key" — it's emailed instantly, no account needed
4. Open `contact.html`, find this line near the top of the form:
   ```html
   <input type="hidden" name="access_key" value="YOUR_ACCESS_KEY_HERE">
   ```
   Replace `YOUR_ACCESS_KEY_HERE` with the real key.

## 2. Upload to GitHub
1. Create a new repo (e.g. `bigparking-website`), set to **Public**
2. On the repo page, click **Add file → Upload files**
3. Drag in everything from this folder — keep the `css/`, `js/`, `images/` folders intact, and include the `CNAME` file
4. Commit

## 3. Turn on GitHub Pages
1. Repo → **Settings → Pages**
2. Source: **Deploy from a branch** → Branch: `main` / root → Save
3. Under **Custom domain**, enter `www.bigparking.com` → Save
   (This writes the same value already in the `CNAME` file — fine either way.)
4. Check **Enforce HTTPS** once it becomes available (takes a few minutes after DNS is live)

## 4. Point the domain at GitHub (in GoDaddy)
Log into GoDaddy → bigparking.com → **DNS Management**:

1. Delete any existing `@` A records or domain forwarding
2. Add four A records, all with Name `@`:
   - 185.199.108.153
   - 185.199.109.153
   - 185.199.110.153
   - 185.199.111.153
3. Add one CNAME record:
   - Name: `www`
   - Value: `<your-github-username>.github.io`

DNS usually propagates within 15–60 minutes.

## 5. Test
- Visit `https://www.bigparking.com` and `https://bigparking.com` (should redirect to www)
- Submit the contact form with a test entry and confirm the email arrives
- Check the site on a phone

## Notes
- No hosting cost — GitHub Pages is free with a custom domain
- No CMS — to update content, edit the HTML files directly and re-upload, or clone the repo locally with git
- Images: swap the Unsplash stock photo URLs in each HTML file for real Big Parking photos when available (see the dashed-border placeholder sections for QR signage shots specifically)
