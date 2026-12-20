# Beach Store Cafe

## Deploy to Bluehost

This is a static site; no build step or server-side runtime is needed.

1. In Bluehost, connect `beachstorecafe.com` to the hosting account and identify
   its document root in the hosting dashboard (often `public_html`). If DNS is
   managed elsewhere, update the domain's DNS records using the values supplied
   by Bluehost. Allow time for DNS changes to propagate.
2. Back up any existing site files before replacing them. Using Bluehost File
   Manager or SFTP, upload these files to the domain's document root, preserving
   the `static` directory:

   ```text
   index.html
   static/style.css
   static/bsc-bock.svg
   ```

3. Enable SSL for the domain in Bluehost and wait for the certificate to be
   issued. Visit `https://beachstorecafe.com/` and confirm the page, logo, and
   styling load. Also check the site on a phone-sized screen.

Repeat the upload after changing the site files. If using `www.beachstorecafe.com`,
also configure its DNS and SSL in Bluehost and verify that address separately.
