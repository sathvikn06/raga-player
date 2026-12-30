# Raga Player

An AI Studio-exported music-player interface for managing a personal song library. The available source contains React/TypeScript interface work, but the current repository is an incomplete source snapshot.

## Preview of the intended experience

The checked-in interface and component files describe song browsing and search, playlists, liked songs, the playback queue, equalizer, sleep timer, custom backgrounds and mobile navigation. Firebase and Supabase appear in the project dependencies. These should not be interpreted as verified working features of this checkout.

## Repository status

**Incomplete source snapshot — not ready to deploy.** The current `src/App.tsx` references files including `src/hooks/useAuth.ts`, `src/components/UploadModal.tsx` and `src/services/songService.ts` that are missing on the default branch; `src/main.tsx` is also missing.

To continue development, restore the author's complete source export (the history contains an earlier nested app snapshot), review all configuration and imports, and verify the build before advertising a release. This documentation does not automatically restore or redistribute any material.

## Intended local development

After restoring the missing files, install Node.js and npm:

```sh
git clone https://github.com/sathvikn06/raga-player.git
cd raga-player
npm install
npm run dev
npm run lint
npm run build
```

The configured Vite development port is 3000. Configure your own Firebase and Supabase projects as required by the restored source. The original AI Studio export mentions `GEMINI_API_KEY` in `.env.local`; never commit that key or expose a production Gemini key through client-side Vite code. Verify environment files are excluded from version control.

## Existing source

- [src/App.tsx](src/App.tsx): intended player interface
- [src/components/](src/components/): checked-in UI components
- [public/manifest.json](public/manifest.json) and [public/sw.js](public/sw.js): installable web-app scaffolding
- [package.json](package.json): dependencies and project scripts

## Original AI Studio project

[Open in Google AI Studio](https://ai.studio/apps/e06e3b84-6373-46e0-ba4c-dc703ace9917).

<div align="center">
<img width="1200" height="475" alt="Original AI Studio banner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

Use only audio recordings you own or have permission to share. Build and live playback have not been verified for this snapshot.
