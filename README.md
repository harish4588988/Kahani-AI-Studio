# Kahani AI Studio — Starter Web App

A responsive Hindi-first story-to-animation workspace built with React + Vite.

## Included in this starter
- Hindi story editor and automatic sentence-based scene breakdown
- Two visual styles: realistic 3D animation and photorealistic AI movie (plus both)
- Voice/audio upload with local playback
- Persistent character description injected into scene prompt context
- Aspect ratio and output quality controls
- Editable scene visual prompts
- Downloadable JSON project plan
- Responsive layout for mobile and desktop

## Run locally
1. Install Node.js 18 or newer.
2. In this folder run `npm install`.
3. Run `npm run dev`.
4. Open the local URL printed by Vite.

## Important: current prototype boundary
This is a functional front-end starter. It does **not** yet generate AI images, animate video, clone/synthesize voices, or render an MP4. The quality selector is a project setting only; 4K output is not produced by this prototype. Those capabilities require a backend, secure provider API keys, storage, job queue, and a video rendering pipeline. Never put provider secrets in browser code.

## Recommended next implementation stages
1. Add authenticated backend and project database.
2. Add a story-to-shot planner endpoint and editable character bible.
3. Connect an image generation provider with reference-image/character consistency support.
4. Connect a video generation provider for image-to-video scene animation.
5. Add user-voice alignment, subtitles, music licensing metadata, and FFmpeg-based MP4 assembly.
6. Add job progress, retries, storage cleanup, export presets, and usage/cost limits.

## Licensing
Generated output rights depend on the chosen image/video/audio providers and their current terms. Use only assets with a license that permits your intended YouTube use; this starter does not bundle third-party stock assets.
