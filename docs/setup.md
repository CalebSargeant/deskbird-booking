# Setup & Deployment

## 1Password Integration

The script uses 1Password CLI to fetch credentials at runtime, making it fully compatible with headless Chrome.

**Requirements:**

- 1Password service account token (for CLI authentication)
- Microsoft account credentials saved in 1Password with:
  - Item name: customizable via `OP_ITEM_NAME` (default: `Deskbird`)
  - Vault: customizable via `OP_VAULT` (default: `Private`)
  - Fields: `username` (email), `password`
  - One-time password (TOTP) configured for MFA
- Deskbird office ID and floor ID (from your Deskbird workspace)

**Setup:**

1. **Create a 1Password service account**:
   - Follow: https://developer.1password.com/docs/service-accounts/get-started/
   - Grant read access to your Microsoft credentials item

2. **Find your Deskbird office and floor IDs**:
   - Log into Deskbird web app
   - Navigate to your booking page
   - Extract IDs from URL: `https://app.deskbird.com/office/{OFFICE_ID}/bookings/dashboard?floorId={FLOOR_ID}...`

## Configuration

All configuration is via environment variables. In production, the credentials and desk
IDs come from the `deskbird-credentials` Kubernetes secret. `BOOKING_TIMEZONE` and
`BOOKING_WEEKDAYS` are set as literal values in the CronJob spec, not from the secret.

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `OP_SERVICE_ACCOUNT_TOKEN` | yes | — | 1Password service-account token. |
| `OP_ITEM_NAME` | no | `Deskbird` | 1Password item holding the Microsoft creds. |
| `OP_VAULT` | no | `Private` | 1Password vault name. |
| `OFFICE_ID` | yes | — | Deskbird office ID (from the booking URL). |
| `FLOOR_ID` | yes | — | Deskbird floor ID (from the booking URL). |
| `PREFERRED_DESK` | no | — | e.g. `5.09 D`. The script looks for a suggestion card whose text contains the desk number and the single-letter seat label. Books that desk first, else the first available desk. |
| `BOOKING_TIMEZONE` | no | `Europe/Amsterdam` | IANA timezone for date calculations (e.g. `Europe/London`, `America/New_York`). |
| `BOOKING_WEEKDAYS` | no | `mon,thu` | Comma-separated weekday names or numbers (e.g. `mon,thu` or `0,3`; Monday=0). |
| `LOG_LEVEL` | no | `INFO` | Logging verbosity: `DEBUG`, `INFO`, `WARNING`, `ERROR`. |

The 1Password item must expose `username`, `password`, and a configured **TOTP**.

## Local End-to-End Testing

Use this procedure to validate a real booking flow locally before opening a PR.

### Prerequisites

- Docker is installed and running
- `secret.yaml` exists in repository root and includes:
  - `OP_SERVICE_ACCOUNT_TOKEN`
  - `OP_ITEM_NAME` (for example `Microsoft`)
- `.env` exists in repository root and includes:
  - `OFFICE_ID`
  - `FLOOR_ID`
  - optional `PREFERRED_DESK`

### 1) Syntax check

```bash
python3 -m py_compile deskbird_booking.py
```

No test suite exists; syntax validation is the primary check.

### 2) Build the local test image

```bash
docker build -t deskbird-booking:local-test .
```

### 3) Run the end-to-end booking test

This command reads the 1Password token from `secret.yaml`, passes office/floor config from `.env`, and runs the full login + booking flow:

```bash
OP_SERVICE_ACCOUNT_TOKEN=$(python3 - <<'PY'
from pathlib import Path
for line in Path('secret.yaml').read_text().splitlines():
    if line.strip().startswith('OP_SERVICE_ACCOUNT_TOKEN:'):
        print(line.split(':', 1)[1].strip())
        break
PY
) && docker run --rm \
  --env-file .env \
  -e OP_SERVICE_ACCOUNT_TOKEN="$OP_SERVICE_ACCOUNT_TOKEN" \
  -e OP_ITEM_NAME="Microsoft" \
  -e OP_VAULT="<your-vault>" \
  -e LOG_LEVEL="INFO" \
  -v "$(pwd)/e2e-artifacts:/tmp" \
  deskbird-booking:local-test
```

### 4) Verify success

Successful booking run should end with:

- `✓ Clicked 'Quick book' for first available desk` (or `... for preferred desk <name>` if `PREFERRED_DESK` is set and the desk is available)
- `✓ Booking completed successfully!`

If the run fails:

- Inspect logs for the failing step
- Review screenshots in `e2e-artifacts/deskbird_*.png`

## Kubernetes

### Using Kustomize (Recommended)

1. Store the credentials in OCI Vault as one entry, `deskbird-credentials`, holding a JSON object with:
   - `OP_SERVICE_ACCOUNT_TOKEN`: Your 1Password service account token
   - `OP_ITEM_NAME`: Name of your 1Password item (e.g., "Microsoft")
   - `OP_VAULT`: Your 1Password vault name
   - `OFFICE_ID`: Your Deskbird office ID
   - `FLOOR_ID`: Your Deskbird floor ID
   - `PREFERRED_DESK`: Your preferred desk name (e.g., "5.09 D"), or empty for any desk

   `k8s/overlays/prod/externalsecret.yaml` projects it into the `deskbird-credentials` Secret through the `oci-vault` ClusterSecretStore. Every property must exist, or none of the Secret is written.

2. Deploy using Kustomize:
   ```bash
   kubectl apply -k k8s/overlays/prod
   ```

3. Verify deployment:
   ```bash
   kubectl get cronjob -n automation
   kubectl get pods -n automation
   ```

To change a value, write a new version of the `deskbird-credentials` vault entry;
External Secrets picks it up within its 1h `refreshInterval`. **Never commit a
plaintext `secret.yaml`** (it is gitignored).

### Rendering the manifests

```bash
kubectl kustomize k8s/overlays/prod          # render/validate
```

## CI/CD

1. Push to `main` (or `staging`) → **semantic-release**
   (`.github/workflows/build-release.yaml`) analyses Conventional-Commit messages
   and cuts a versioned GitHub release. Doc/gitignore/LICENSE-only changes are
   skipped.
2. Release published → **container-image-release.yaml** builds and pushes the
   multi-arch (`linux/amd64,arm64`) image to GHCR via `docker buildx bake`.
3. **Flux** image automation bumps the tag in `k8s/overlays/prod` and reconciles
   the cluster.

Commit types that release: `fix`/`perf` → patch, `feat` → minor (see
`pyproject.toml`).

## Schedule

The CronJob schedule is configured in `k8s/base/cronjob.yaml`. Adjust as needed:
- Default: Every Monday and Thursday at 01:00 `Europe/Amsterdam` (`0 1 * * 1,4`)
- Format: Standard cron syntax

Because each run books 7 days ahead, a Monday run books the following Monday and a Thursday
run books the following Thursday. The script independently enforces this via `BOOKING_WEEKDAYS`,
so an off-schedule or manual run cannot book an unwanted day.

### Timezones must line up

Three settings have to agree, or the job books the wrong weekday:

1. **`spec.timeZone`** on the CronJob — keep it set. With it omitted, Kubernetes falls back to
   the kube-controller-manager's own clock.
2. **`BOOKING_TIMEZONE`** — the zone the script resolves "today" and the booking window in.
3. **`BOOKING_WEEKDAYS`** — must match the days in the cron expression.

If `timeZone` is unset the controller fires at 01:00 CEST, which is 23:00 UTC the
*previous* day. The container runs UTC, so it would see Sunday/Wednesday instead of Monday/Thursday —
booking Wednesdays and failing every Sunday. Both layers are now pinned to the office timezone.

## Limits

The CronJob sets these limits. Change them in `k8s/base/cronjob.yaml`.

| Setting | Value | Effect |
|---------|-------|--------|
| `backoffLimit` | `2` | A failed run is retried up to two times. |
| `activeDeadlineSeconds` | `900` | A run that is still going after 15 minutes is killed. |
| `resources.requests` | `512Mi` memory, `200m` CPU | Guaranteed for each run. |
| `resources.limits` | `1Gi` memory, `0.75` CPU | Hard ceiling for each run. |
| `/dev/shm` `emptyDir` | in memory, `sizeLimit: 512Mi` | Shared memory for Chromium. |
| `successfulJobsHistoryLimit` / `failedJobsHistoryLimit` | `3` / `3` | Finished Jobs kept for inspection. |

## Troubleshooting

- **Run exits with no booking and no error**: The target date (today + 7 days, in `BOOKING_TIMEZONE`) isn't in `BOOKING_WEEKDAYS`. The script logs `is not a booking weekday ... skipping run` and exits 0. This is expected for off-schedule runs.
- **Preferred desk not booked**: The log shows `Preferred desk '<name>' not available - booking first available desk` when `PREFERRED_DESK` isn't in the suggestions.
- **`Desk already booked for this date - no action needed`**: A booking already exists for the target day. The script exits 0 without booking again. This is not an error.
- **Authentication failures**: Check 1Password service account has read access to credentials
- **Booking failures**: Verify `OFFICE_ID` and `FLOOR_ID` are correct
- **Debug screenshots**: Check `/tmp/deskbird_*.png` in the container on failure
- **MFA issues**: Ensure TOTP is configured in your 1Password item

### Error messages

These messages come from the script's logs. Each one stops the run with a non-zero exit, except the warning at the end of the list.

- **`OFFICE_ID and FLOOR_ID environment variables must be set`**: One or both IDs are missing. The script stops before it contacts 1Password or starts Chromium. Set both values.
- **`Invalid BOOKING_TIMEZONE '<name>'`**: The value isn't an IANA timezone name. Use a name like `Europe/London`.
- **`Invalid weekday '<token>' in BOOKING_WEEKDAYS`**, **`Invalid weekday number '<token>'`**, or **`BOOKING_WEEKDAYS must list at least one weekday`**: Use names (`mon`, `thu`) or numbers from 0 (Monday) to 6 (Sunday), separated by commas.
- **`Failed to fetch <field> from 1Password: <stderr>`**: The `op` CLI call failed. The `<stderr>` text usually names the cause, such as a bad service account token or an item that the token can't read. Check `OP_SERVICE_ACCOUNT_TOKEN`, `OP_ITEM_NAME`, and `OP_VAULT`.
- **`Field '<field>' not found in item '<item>'`**: The 1Password item has no `username` or `password` field. Check the field names in the item.
- **`Could not find Sign in button on login page`** or **`Could not find Microsoft SSO button on login page`**: The Deskbird or Microsoft sign-in page doesn't match the selectors the script tries. The run saves a screenshot. Check whether the login UI changed.
- **`Could not find a valid booking time range accepted by Deskbird`**: Deskbird rejected all three windows (08:00-17:00, 08:00-18:00, 09:00-17:00) with `end time of booking is invalid`. Check whether your office has changed its opening hours.
- **`Could not find Quick book button`**: The page loaded, but no suggestion had a bookable button. The desks may be full, or the UI may have changed. Check `/tmp/deskbird_no_button_found.png`.
- **`Could not positively confirm the booking, but Quick book was clicked`**: This is a warning. The script clicked the button but didn't see the booking card afterwards. Check Deskbird for the booking before you retry.

## Docs

```bash
pip install mkdocs-material
mkdocs serve     # preview at http://127.0.0.1:8000
mkdocs build     # static site -> ./site (gitignored)
```
