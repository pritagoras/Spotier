# Spotier

A personal Spotify-powered tier list workspace.

## Current status

This repository contains the first frontend foundation for Spotier:
- Create and rename tier lists.
- Add tracks manually by Spotify URL or URI.
- Organize tracks into S, A, B, C and D tiers.
- Reorder tracks within a tier.
- Autosave tier lists in the current browser.
- Export a tier list as PNG and JSON.

Spotify OAuth, playlist import/write operations, and Supabase cloud persistence are planned next. They are not yet connected; the UI must not imply that a Spotify or Supabase account is connected.

## Run locally

Open `index.html` in a modern browser, or serve the repository with any static HTTP server.

## Deploy to GitHub Pages

In GitHub, open **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/(root)**, then save.

## Security

Never commit Spotify client secrets, Supabase service-role keys, access tokens, or refresh tokens. The eventual browser integration must use Spotify Authorization Code with PKCE and Supabase Row Level Security.
