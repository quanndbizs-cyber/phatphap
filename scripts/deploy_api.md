# Deploy from Web Console and API

The Web Console/API deploys `scripts/deploy_server.sh` as `quannd` with the `--from-web` flag. This flag skips reloading PHP-FPM so the worker holding the SSE stream can send its final `done` event. The script still validates and reloads Nginx. Running the script directly over SSH without this flag keeps the normal PHP-FPM reload behavior.

## Syncing the deploy script

In Settings for site `phatphap`, save the site configuration first. Choose **Get script from site** or **Push script to site** to view a unified diff. Confirm only after reviewing the diff. The API checks both file hashes again at confirmation time and rejects the operation if either copy changed.

The project reference is `/var/www/html/dpl/scripts/deploy_server.sh`; the installed script is `/var/www/html/phatphap/scripts/deploy_server.sh`. Pull updates the project reference. Push atomically replaces the installed script.

## Enabling Web/API access

After updating the console project at `/var/www/html/dpl`, run the helper as an administrator with `sudo` access:

```bash
cd /var/www/html/dpl
./scripts/repair_phatphap_deploy_api.sh
```

The helper installs narrow sudoers entries for the API runner and local script push, repairs Git metadata ownership for both repositories, and checks that `quannd` can fetch. It backs up `deploy_server.sh` as `deploy_server.sh.bak` before adding `--from-web` handling when needed.
