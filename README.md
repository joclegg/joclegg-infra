# joclegg-infra

Everything the joclegg account runs on, as Terraform: the GitHub repositories, the `joclegg.dev` domain and its Cloudflare Workers, email through Mailgun, "Sign in with Microsoft", the Puzzles Supabase project, and HCP Terraform itself.

Each top-level folder is its own root, with its own state in an HCP Terraform workspace. HCP only stores the state: every plan and apply runs in GitHub Actions.

- Pull requests: format check, validate and plan for each changed folder. The plans are in the run summary.
- Merges to `main`: plan, then apply, for each changed folder.
- Every Monday, and when run by hand: plan and apply every folder, which picks up the Azure secret rotation and shows drift.
- Folders run one at a time, each after the folders whose outputs it reads.
- The `terraform` check passes when every folder that ran passed.

## Folders

| Folder | Workspace | What it manages |
| --- | --- | --- |
| `hcp/` | `joclegg-hcp` | The HCP Terraform organisation and workspaces. `joclegg-hcp` was made by hand and imported; the organisation and it have `prevent_destroy`, because it holds this state. |
| `azure/` | `joclegg-azure` | The `Puzzles` Microsoft Entra ID app registration, for "Sign in with Microsoft": personal and work accounts, the Supabase callback, the `email` and `xms_edov` claims, and a client secret replaced every 180 days. Signs in as `joclegg-infra-github`, which was made by hand with GitHub OIDC credentials and `Application.ReadWrite.OwnedBy`, made an owner of itself, and imported: its federated credentials and permissions are managed here too, but admin consent is granted by hand. |
| `cloudflare/` | `joclegg-cloudflare` | The `joclegg.dev` zone (imported), DNSSEC, always-HTTPS, a minimum TLS version, and its DNS records: Mailgun's records from `mailgun/`'s outputs, DMARC, and an SPF record saying the root domain sends no email. Every Worker is a `modules/worker` call, with its script in `workers/`. The `puzzles-keep-alive` Worker, whose daily cron trigger calls puzzles-backend's `keep_alive()` so the free Supabase project never pauses. The `puzzles-daily-word` Worker, which serves Five Letters' second daily word to the Puzzles apps at `puzzles-daily.joclegg.dev/word/<yyyy-mm-dd>`, with its Wordle number, read from a public answers page and cached a day. The `actions-auth` Worker, which finishes "Sign in with GitHub" for actions-dashboard at `actions-auth.joclegg.dev`. And the `joclegg-pages` Worker, which serves the CV at `joclegg.dev`, Puzzles at `puzzles.joclegg.dev` and actions-dashboard at `actions.joclegg.dev` by fetching them from GitHub Pages, so their `joclegg.github.io` addresses keep working too. It serves each site's `well-known/` files at `/.well-known/` as JSON, since GitHub Pages leaves dot folders out: Puzzles' app-link association files live there. The registration (bought through Cloudflare Registrar; auto-renew and transfer lock) is set in the dashboard: the provider has no resource for it. |
| `github/` | `joclegg-github` | Every repository on the account: settings, `main` protection and Pages, through `modules/repository`. All imported; repositories have `prevent_destroy` and are archived, not deleted, if removed. Also puzzles-android's `PLAY_WORKLOAD_IDENTITY_PROVIDER` and `PLAY_SERVICE_ACCOUNT` Actions variables, from `google/`'s outputs, for publishing to Google Play. |
| `google/` | `joclegg-google` | The Puzzles Google Cloud project (`puzzles-513020`): its APIs, the `github` Workload Identity pool and provider (only joclegg's repositories), and the `terraform` service account Actions signs in as for this folder, all made by hand in Cloud Shell and imported. Also the `play-publisher` service account, which only puzzles-android's `main` branch can use, for publishing to Google Play; it's invited in the Play Console by hand. Outputs the provider's name and that account's email. No secrets: both sign in with GitHub's OIDC token. |
| `mailgun/` | `joclegg-mailgun` | Sending email from `mg.joclegg.dev` through Mailgun (community provider `wgebis/mailgun`; there's no official one), and the SMTP login Supabase uses. Outputs the DNS records `cloudflare/` publishes. |
| `supabase/` | `joclegg-supabase` | The Puzzles Supabase project and its auth settings, and outputs for its public API address and publishable key: site URL, redirect URLs, sign-ups, email sign-in (a magic link with a code), the Google provider (not its secret), the Apple provider (the Services ID `com.joclegg.puzzles.signin` for Android and web, with a client secret the workflow makes from `APPLE_SIGN_IN_KEY` each run and Terraform swaps in monthly, and the iPhone app's bundle ID), the Azure provider (client ID and secret from `azure/`'s outputs), SMTP through Mailgun (from `mailgun/`'s outputs), and token lifetimes. Imported. The email subjects and templates are in `supabase/templates/`. Only the auth keys listed are managed; the database schema stays in puzzles-backend. |

`modules/` holds the shared modules: `repository` for every GitHub repository, `worker` for every Cloudflare Worker. A change there runs every folder.

## Secrets

Every secret is a GitHub Actions secret in this repository, stored once. `github/secrets.tf` copies the ones other repositories need into them, so to change one, set it here and run the workflow (or merge any change to `github/`).

| Secret | Used for |
| --- | --- |
| `TF_API_TOKEN` | HCP Terraform team token (owners): state and the `tfe` provider |
| `REPO_DISPATCH_APP_KEY` | Private key of the `joclegg-repo-dispatch` GitHub App, installed on each repository that lists `submodules`, with Contents write. The Worker in `cloudflare/merge_webhook.tf` turns it into a 1-hour token to tell those repositories to move their submodules. Its Client ID is the `REPO_DISPATCH_APP_CLIENT_ID` variable. |
| `ACTIONS_DASHBOARD_APP_CLIENT_SECRET` | Client secret of the `joclegg-actions-dashboard` GitHub App (read-only Actions and Metadata), made by hand. The `actions-auth` Worker in `cloudflare/actions_auth.tf` adds it when exchanging sign-in codes. Its Client ID is the `ACTIONS_DASHBOARD_APP_CLIENT_ID` variable. |
| `MAILGUN_API_KEY` | For `mailgun/`. |
| `CLOUDFLARE_API_TOKEN` | For `cloudflare/`: zone, zone settings, DNS and Workers Routes write on `joclegg.dev`, and Workers Scripts write on the account. Expires 29 October 2027. |
| `SUPABASE_ACCESS_TOKEN` | Used by `supabase/`, and copied to puzzles-backend for pushing migrations. |
| `PUZZLES_KEYSTORE_BASE64`, `PUZZLES_KEYSTORE_PASSWORD`, `PUZZLES_KEY_ALIAS`, `PUZZLES_KEY_PASSWORD` | The Android release keystore, base64-encoded, and its passwords. Copied to puzzles-android. Keep a copy outside GitHub: secrets can't be read back. |
| `APP_STORE_CONNECT_API_KEY` | The App Store Connect API key `ABTC5P8RWX` (Admin), its `.p8` file base64-encoded, made by hand in App Store Connect. Copied to puzzles-ios, which signs and uploads to TestFlight with it; its Key ID, Issuer ID and team are Actions variables there. Apple only lets you download it once, so keep a copy outside GitHub. |
| `APPLE_SIGN_IN_KEY` | The Sign in with Apple key `2HM3T7GKDB`, its `.p8` file base64-encoded, made by hand on developer.apple.com for the Services ID `com.joclegg.puzzles.signin`. The workflow turns it into the six-month client secret `supabase/` gives Supabase. Apple only lets you download it once, so keep a copy outside GitHub. |
| `INFRA_GITHUB_TOKEN` | Fine-grained token for `github/`: all repositories, with Actions, Administration, Contents, Environments, Pages, Secrets, Variables and Webhooks write. A GitHub App can't create repositories on a personal account, so this is a token. It expires after a year. |

## Running locally

```sh
terraform login   # once
cd hcp
terraform init
terraform plan
```

For `github/`, sign in with your own GitHub login: `GITHUB_TOKEN=$(gh auth token) terraform plan`. For `supabase/`, set `SUPABASE_ACCESS_TOKEN` to a Supabase access token.

Locally, only plan. Changes are applied by the workflow after merging.
