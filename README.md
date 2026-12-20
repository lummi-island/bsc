# Beach Store Cafe

## Deploy to Bluehost

This is a static site; no build step or server-side runtime is needed.

1. In Bluehost, connect `beachstorecafe.com` to the hosting account and identify
   its document root in the hosting dashboard (often `public_html`). If DNS is
   managed elsewhere, update the domain's DNS records using the values supplied
   by Bluehost. Allow time for DNS changes to propagate.
2. In Bluehost, enable SSH access for the hosting account. Find its SSH
   hostname, port, username, and the domain's document root (often
   `public_html`). Make sure the SSH account can write to that directory. Back
   up any existing site files. Bluehost's controls can vary by plan; contact
   Bluehost support if SSH access or these connection details aren't shown.
3. Generate a dedicated key pair on your computer for GitHub Actions. Keep the
   private key secret; the public key is the file ending in `.pub`:

   ```sh
   ssh-keygen -t ed25519 -C "github-actions-beachstorecafe" \
     -f ~/.ssh/bsc-bluehost -N ""
   ```

   The workflow uses non-interactive SSH, so this key has no passphrase. Use it
   only for this deployment and remove its authorization if it is no longer
   needed. In Bluehost's SSH key management page (or as instructed by support),
   import `~/.ssh/bsc-bluehost.pub` and authorize it for the hosting account.
4. Verify the SSH server host key before trusting it. From your computer, fetch
   the public key entry and display its fingerprint:

   ```sh
   ssh-keyscan -p BLUEHOST_PORT BLUEHOST_HOST > ~/.ssh/bsc-bluehost-known_hosts
   ssh-keygen -lf ~/.ssh/bsc-bluehost-known_hosts
   ```

   Replace the uppercase placeholders with the actual port and hostname.
   Compare the displayed fingerprint with one provided by Bluehost through a
   trusted channel; `ssh-keyscan` alone does not verify the server's identity.
   Then test login using the generated key and the verified host entry:

   ```sh
   ssh -i ~/.ssh/bsc-bluehost -p BLUEHOST_PORT \
     -o "UserKnownHostsFile=$HOME/.ssh/bsc-bluehost-known_hosts" \
     -o StrictHostKeyChecking=yes \
     BLUEHOST_USERNAME@BLUEHOST_HOST
   ```

   Close the connection after confirming login. If SSH uses a non-standard
   port, keep the `[hostname]:port` form that `ssh-keyscan` puts in
   `bsc-bluehost-known_hosts`.
5. Add these repository secrets under **Settings → Secrets and variables →
   Actions** (use **New repository secret** for each):

   | Secret | Value |
   | --- | --- |
   | `BLUEHOST_HOST` | Bluehost SSH hostname only, not a URL |
   | `BLUEHOST_PORT` | SSH port as a number, such as `22` |
   | `BLUEHOST_USERNAME` | Bluehost SSH username |
   | `BLUEHOST_SSH_PRIVATE_KEY` | Entire contents of `~/.ssh/bsc-bluehost`, including the `BEGIN` and `END` lines |
   | `BLUEHOST_KNOWN_HOSTS` | Entire contents of the verified `~/.ssh/bsc-bluehost-known_hosts` file |
   | `BLUEHOST_DOCUMENT_ROOT` | Domain document root, such as `public_html` or `/home/username/public_html` |

   Do not add the private key to the repository or paste it into workflow files
   or logs. The workflow rejects hostnames, usernames, ports, and document-root
   values outside its expected formats. If deployment fails during validation,
   check the Actions error for the secret to correct; secret values are not
   displayed. Update the secret in repository settings, then rerun the workflow.
6. To manually back up and copy the site with `scp`, set the connection values
   below to the same values you used when creating the repository secrets. Run
   these commands from the directory containing `index.html`:

   ```sh
   HOST="BLUEHOST_HOST"
   PORT="BLUEHOST_PORT"
   USERNAME="BLUEHOST_USERNAME"
   DOCUMENT_ROOT="BLUEHOST_DOCUMENT_ROOT"
   SERVER="$USERNAME@$HOST"
   KEY="$HOME/.ssh/bsc-bluehost"
   KNOWN_HOSTS="$HOME/.ssh/bsc-bluehost-known_hosts"
   SCP_OPTIONS=(-P "$PORT" -i "$KEY" -o "UserKnownHostsFile=$KNOWN_HOSTS" \
     -o StrictHostKeyChecking=yes)
   SSH_OPTIONS=(-p "$PORT" -i "$KEY" -o "UserKnownHostsFile=$KNOWN_HOSTS" \
     -o StrictHostKeyChecking=yes)

   BACKUP_DIR="$HOME/bsc-bluehost-backup-$(date +%Y%m%d-%H%M%S)"
   mkdir -p "$BACKUP_DIR"
   scp "${SCP_OPTIONS[@]}" -r "$SERVER:$DOCUMENT_ROOT" "$BACKUP_DIR/"

   ssh "${SSH_OPTIONS[@]}" "$SERVER" "mkdir -p '$DOCUMENT_ROOT/static'"
   scp "${SCP_OPTIONS[@]}" index.html "$SERVER:$DOCUMENT_ROOT/"
   scp "${SCP_OPTIONS[@]}" static/style.css static/bsc-bock.svg \
     "$SERVER:$DOCUMENT_ROOT/static/"
   ```

   Replace each quoted placeholder with the corresponding actual value. The
   document-root value must use only letters, numbers, `.`, `_`, `-`, and `/`
   (no spaces). The backup is downloaded to a timestamped directory in
   your home folder, not stored in the publicly served document root. Check
   that the backup completed before copying files. These commands only replace
   the site's HTML, stylesheet, and logo; they do not delete other files on
   Bluehost.
7. For automated deployment, push to `main`, or choose **Deploy to Bluehost**
   in the Actions tab and run
   it for `main`. The workflow uploads `index.html` and the `static/` directory
   using SFTP over SSH, with strict host-key checking. It does not delete remote
   files. Other branches are not deployed.
8. Enable SSL for the domain in Bluehost and wait for the certificate to be
   issued. Visit `https://beachstorecafe.com/` and confirm the page, logo, and
   styling load. Also check the site on a phone-sized screen.

If using `www.beachstorecafe.com`, also configure its DNS and SSL in Bluehost
and verify that address separately.
