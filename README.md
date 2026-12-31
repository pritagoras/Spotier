# Spotier

A personal Spotify-powered tier list workspace.

## Current features

- Sign in with Spotify through Supabase Auth.
- Synchronize personal Tier Lists through Supabase and Row Level Security.
- Browse the playlists available to the connected Spotify account.
- Select one or multiple playlists and import their tracks into a new Tier List.
- Add more playlists to an existing Tier List without replacing its current ranking.
- Combine duplicate tracks only once when importing multiple playlists.
- Organize tracks into S, A, B, C and D tiers, plus a Pending area.
- Drag tracks between tiers and place them before or after another track.
- Start track playback on a Spotify Desktop computer through Spotify Connect.
- Preview a tier ranking and create a new Spotify playlist in S → A → B → C → D order.
- Detect available Spotify devices and target the computer device when available.
- Export a tier list as PNG and JSON.

Importing playlist tracks into Spotier does not modify the original Spotify playlists. Saving a tier ranking creates a separate Spotify playlist; tracks in Pending and local-only tracks are excluded. The new playlist is private by default, with an option to make it public. Playback control requires Spotify Premium and the `user-read-playback-state` and `user-modify-playback-state` scopes; sign out and reconnect after enabling these permissions.

## Run locally

Serve the repository with a static HTTP server, for example on `http://localhost:8080/`. Add that local URL to Supabase Authentication → URL Configuration before using OAuth locally. Opening the HTML file directly with `file://` is not supported for Spotify sign-in.

## Deploy to GitHub Pages

GitHub Actions deploys the `main` branch to GitHub Pages. In GitHub, open **Settings → Pages** and check that the source is **GitHub Actions**.

## Security

Never commit Spotify client secrets, Supabase service-role keys, access tokens, or refresh tokens. The browser uses the Supabase publishable key and the provider token returned for the signed-in Spotify session. Supabase Row Level Security restricts each user's Tier Lists to their own `auth.uid()`.
