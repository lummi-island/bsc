# Beach Store Cafe

## Deploy to Bluehost

This is a static site; no build step or server-side runtime is needed.

1. In Bluehost, connect `beachstorecafe.com` to the hosting account and identify
   its document root in the hosting dashboard (often `public_html`). If DNS is
   managed elsewhere, update the domain's DNS records using the values supplied
   by Bluehost. Allow time for DNS changes to propagate.
2. Create or select an FTP account in Bluehost with access to this domain's
   document root. Confirm that the account supports explicit FTPS (FTP over
   TLS) and note the server name and port. Back up any existing site files.
3. Add these repository secrets under **Settings → Secrets and variables →
   Actions**:

   | Secret | Value |
   | --- | --- |
   | `BLUEHOST_FTP_SERVER` | Bluehost FTP hostname (not a URL) |
   | `BLUEHOST_FTP_USERNAME` | FTP account username |
   | `BLUEHOST_FTP_PASSWORD` | FTP account password |
   | `BLUEHOST_FTP_SERVER_DIR` | Domain document root, for example `public_html/`; include a trailing slash |
   | `BLUEHOST_FTP_PORT` | FTPS port; optional if Bluehost uses port `21` |

   The workflow uses explicit FTPS with strict TLS certificate validation, so
   FTP credentials and site files are encrypted in transit. Do not switch to
   unencrypted FTP. If Bluehost does not support FTPS for the account, use a
   host/account that does rather than sending the password over plaintext FTP.
4. Push to `main`, or run **Deploy to Bluehost** manually from the Actions tab
   using `main`. The workflow uploads `index.html` and the required CSS and logo
   files in `static/`. It syncs files it previously deployed, so removed managed
   files may also be removed from the server. Use the domain's dedicated
   document root and back it up before the first deployment. Changes on other
   branches are not deployed.
5. Enable SSL for the domain in Bluehost and wait for the certificate to be
   issued. Visit `https://beachstorecafe.com/` and confirm the page, logo, and
   styling load. Also check the site on a phone-sized screen.

If using `www.beachstorecafe.com`, also configure its DNS and SSL in Bluehost
and verify that address separately.
