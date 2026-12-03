# SpaceCraft

Scroll-scrubbed video website. A plain static site: no build step.

## Files
- `index.html` — the whole site (HTML, CSS and JavaScript)
- `scene.mp4` — the scroll video (every frame is a keyframe so scrubbing stays smooth)
- `vercel.json` — caching for the video

## Run locally
    python3 -m http.server 8000
Then open http://localhost:8000

## Deploy on Vercel
1. Push this folder to a GitHub repository.
2. In Vercel choose Add New, then Project, and import the repository.
3. Framework Preset: Other. Leave the build command and output directory empty. Deploy.

## Backend (Supabase)
The "Start a mission" form saves enquiries to the `leads` table of the Supabase project `spacecraft`.
The public key in `index.html` can only insert rows; it cannot read them. View leads in the
Supabase dashboard under Table Editor, then `leads`.
