HAN Video Editor — Starter MVP

What it does
- Static browser app for Android Chrome.
- Select up to 10 local video clips.
- Center portrait video with blurred landscape side-fill.
- Optional logo overlay on left and right edges.
- 3–4 minute target runtime, 720p/1080p export.
- Attempts to normalize and concatenate original clip audio.
- Processing is local in the browser; files are not uploaded.

Deploy free
1. Create a GitHub repository named han-video-editor.
2. Upload index.html to the repository root.
3. In Cloudflare dashboard, open Workers & Pages > Create > Pages > Connect to Git.
4. Select the repository. Framework preset: None.
5. Build command: leave empty. Build output directory: / (root).
6. Deploy. Open the generated Pages URL in Android Chrome.

Important MVP limitations
- This is a first working scaffold, not a production-tested mobile editor.
- FFmpeg.wasm is large and can exceed Android browser memory limits, especially with many/large clips.
- Clip segments are allocated evenly; automatic best-moment detection is not implemented yet.
- Logo is currently overlaid at both upper outer corners; size/opacity controls are placeholders in this first scaffold.
- Input audio tracks must exist and be compatible; mixed clips without audio may fail.
- YouTube monetization is not guaranteed. Use only footage you own or are licensed to use.
