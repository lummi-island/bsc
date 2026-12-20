# Beach Store Cafe

## Deploy to Bluehost

This is a static site; no build step or server-side runtime is needed.

1. In Bluehost, connect `beachstorecafe.com` to the hosting account and identify
   its document root in the hosting dashboard (often `public_html`). If DNS is
   managed elsewhere, update the domain's DNS records using the values supplied
   by Bluehost. Allow time for DNS changes to propagate.
2. Enable SSH/SFTP access in Bluehost, authorize a dedicated SSH public key for
   the hosting account, and back up any existing site files.
3. Add these repository secrets under **Settings → Secrets and variables →
   Actions**:

   | Secret | Value |
   | --- | --- |
   | `BLUEHOST_HOST` | Bluehost SSH hostname (not a URL) |
   | `BLUEHOST_PORT` | SSH port, for example `22` |
   | `BLUEHOST_USERNAME` | Bluehost SSH username |
   | `BLUEHOST_SSH_PRIVATE_KEY` | Unencrypted private key corresponding to the authorized public key |
   | `BLUEHOST_KNOWN_HOSTS` | SSH known-hosts entry for the hostname and port, verified against Bluehost's host key fingerprint |
   | `BLUEHOST_DOCUMENT_ROOT` | Domain document root, for example `public_html` or `/home/username/public_html` |

   Obtain the known-hosts entry with `ssh-keyscan -p PORT HOST > known_hosts`.
   Check its fingerprint with `ssh-keygen -lf known_hosts` and verify it
   independently with Bluehost before saving the file contents as the secret.
   The document root must contain only letters, numbers, `.`, `_`, `-`, and `/`
   (no spaces).
4. Push to `main`, or run **Deploy to Bluehost** manually from the Actions tab
   using `main`. The workflow uploads `index.html` and the `static` directory;
   it does not delete old remote files. Changes on other branches are not deployed.
5. Enable SSL for the domain in Bluehost and wait for the certificate to be
   issued. Visit `https://beachstorecafe.com/` and confirm the page, logo, and
   styling load. Also check the site on a phone-sized screen.

If using `www.beachstorecafe.com`, also configure its DNS and SSL in Bluehost
and verify that address separately.
