# Production deployment fixes

## Catalogue price and warranty update
- [ ] Reconcile the corrected 2026–27 catalogue with bundled and live product rows without merging distinct models.
- [ ] Add missing catalogue models with their own detail URLs and catalogue images.
- [ ] Display exact catalogue MRPs and warranty terms, including size and bearing variants.
- [ ] Verify every catalogue entry and run the production build.

- [x] Remove the production sign-in handoff to `csifans.lovable.app`; use same-origin Google OAuth on Pages and preserve the Lovable preview broker.
- [x] Keep database-backed admin authorization unchanged and verify the configured Site URL/redirect allow-list.
- [x] Surface sanitized provider errors from assistant streams in the website and production logs; confirm the live Pages request returns Gemini HTTP 401 Unauthorized.
- [x] Run the static production build and compile the Pages Function; verify the generated artifacts.
- [ ] Confirm the production Gemini credential remains healthy. The first live request returned HTTP 401 Unauthorized, but the final live API and browser checks returned a real answer; the connected Cloudflare account does not expose the `csifans` Pages project or its secret settings.
- [ ] Verify Google sign-in end-to-end. Blocked: a real authorized Google session is unavailable; the configured auth allow-list and Site URL have been read, and `csifans.pages.dev/admin` is allowed.