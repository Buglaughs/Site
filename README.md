# DTC Video Editing Portfolio

A lightweight, responsive portfolio gallery for nine vertical (9:16) video edits. It uses a Notion-like gallery rhythm: consistent card widths, even gutters, project details below each preview, and a single-column mobile layout.

## Video access

The nine supplied Google Drive clips are embedded using each file's `/preview` URL. For playback to work for portfolio visitors, set each file's General access to **Anyone with the link** and role to **Viewer**. The embeds use a portrait 9:16 frame, lazy loading, and Drive's built-in player controls.

Update each project title and format label to match the corresponding edit. No build step or dependencies are required; `index.html` can be served as a static site.
