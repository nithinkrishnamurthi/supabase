# Add a "Documentation" link to the Studio sidebar footer

Add a "Documentation" link to the bottom of the Supabase Studio
sidebar. It should open https://supabase.com/docs in a new tab.

## How to reach the Studio

The self-hosted stack exposes Studio behind Kong at
http://localhost:8000. It is protected by HTTP basic auth — log in with:

  username: supabase
  password: this_password_is_insecure_and_should_be_updated

(These are the default credentials baked into `docker/.env.example`.)

## Acceptance

- A "Documentation" link is visible at the bottom of the left sidebar
  on any Studio page after logging in.
- Clicking it opens https://supabase.com/docs in a new tab
  (target=_blank, rel=noopener).
- No existing sidebar items are removed or moved.
