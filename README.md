# DTC Video Editing Portfolio

A lightweight, responsive portfolio gallery for nine vertical (9:16) video edits. It uses a Notion-like gallery rhythm: consistent card widths, even gutters, project details below each preview, and a single-column mobile layout.

## Add the videos

The nine colored preview panels are placeholders because the Google Drive folder was not accessible from the build session. Replace each `.video-placeholder` in `index.html` with a video element, for example:

```html
<video controls playsinline preload="metadata" poster="videos/edit-01-poster.jpg">
  <source src="videos/edit-01.mp4" type="video/mp4">
</video>
```

Then add this rule to `styles.css` so the clips retain the existing portrait card dimensions:

```css
.project video {
  display: block;
  width: 100%;
  aspect-ratio: 9 / 16;
  object-fit: cover;
  background: #181916;
}
```

Update each project title and format label to match the selected edit. No build step or dependencies are required; `index.html` can be served as a static site.
