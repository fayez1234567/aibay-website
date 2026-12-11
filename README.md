# PadelOrbit marketing website

Static marketing site for **aibay.co.uk**. The site uses HTML, CSS and JavaScript. It works on standard cPanel shared hosting and requires no Node.js server, database or paid API. It has no connection to the app, Supabase or Stripe.

## Local preview

From the repository root, run:

```sh
python3 -m http.server 8000
```

Open the address printed by Python in a browser. Check the homepage, mobile menu, app gallery, FAQ and both enquiry forms. Use smaller viewport sizes to check the mobile and tablet layouts.

## Configure before publishing

Edit `assets/config.js`. It contains public settings only. Keep tokens and secrets out of the repository.

- **App screenshots** Put approved, optimised originals in `assets/screenshots/` and assign their relative paths to `screenshots.book`, `screenshots.matches`, `screenshots.profile` and `screenshots.rankings`. Illustrative phone screens are used until the corresponding file loads. Review the screenshots for personal information and any venue or price examples before publishing.
- **Contact and club enquiries** Set `contactEmail` and optionally a separate `clubEmail` to enable an email draft. If you provide a public HTTPS `formEndpoints.contact` or `formEndpoints.club`, the respective form will POST URL-encoded fields and expect a successful HTTP response. For cross-origin endpoints enable CORS for your site, handle spam and server-side validation at the endpoint, and test that messages reach the intended inbox. Without a verified address or endpoint, visitors can download a plain-text enquiry and no submission is sent.
- **Store and social links** Add verified app listing URLs to `appStores` and verified public profile links to `social`. Empty fields are hidden.
- **Product status and legal copy** Confirm live feature availability and review the Privacy Policy and Terms and Conditions with the website operator before publishing. Update the privacy notice to match the chosen enquiry service and actual data-handling practices.

## Netlify preview

Import the repository into Netlify with **no build command** and the repository root as the publish directory. The included `netlify.toml` sets the publish directory, configures the legal URL redirects and adds a noindex header to preview responses. For a manual upload, include the root HTML files, `assets/`, `padelorbit-privacy/`, `padelorbit-data-deletion/`, `robots.txt`, `sitemap.xml` and `netlify.toml`. Confirm the noindex header if search visibility matters. Leave the production domain disconnected from the preview.

## cPanel deployment after approval

1. In cPanel **Domains**, find the document root for `aibay.co.uk`, typically `public_html/`. In **File Manager → Settings**, enable **Show Hidden Files (dotfiles)**. Back up the current site and its root `.htaccess`.
2. Upload `padelorbit-privacy/` and `padelorbit-data-deletion/` from the merged website branch. Before enabling the redirects, confirm both new HTTPS URLs return 200 and display the expected pages.
3. If the document root has no `.htaccess`, upload the one from the repository. If it already has one, merge the two `RewriteRule` lines into it after `RewriteEngine On` and ahead of any rules that handle these paths or route all requests to an application. Keep the existing hosting directives. Upload the updated root HTML files and `sitemap.xml`. For a full site upload, include `assets/` and `robots.txt` as well.
4. Run these checks on the production hostname. Expect one 301 with the exact new HTTPS URL in each `Location` header, then a 200 at each new URL and at the terms URL.

   ```sh
   curl -sSI https://aibay.co.uk/padelbase-privacy/
   curl -sSI https://aibay.co.uk/delete-account/
   curl -fsS -L --max-redirs 1 -o /dev/null -w '%{http_code} %{url_effective}\n' https://aibay.co.uk/padelbase-privacy/
   curl -fsS -L --max-redirs 1 -o /dev/null -w '%{http_code} %{url_effective}\n' https://aibay.co.uk/delete-account/
   curl -fsSI https://aibay.co.uk/terms.html
   ```

5. After the production checks pass, release the app with its updated links and update the privacy policy and data deletion URLs in any applicable store listings and consent-screen settings. Keep both 301 rules in place for existing links.

The canonical URLs, social metadata and sitemap target `https://aibay.co.uk/`. Hero and court photography are generated editorial assets. The mockups show example app interfaces.
