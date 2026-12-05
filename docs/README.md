# Edit the project website

Open `index.html` to preview. Replace bracketed text in the HTML.

Upload figures to `static/images/` and video clips to `static/videos/`. Replace the relevant placeholder element with markup like this:

```html
<img src="static/images/framework.png" alt="Describe the framework diagram">
<video src="static/videos/demo.mp4" controls playsinline preload="metadata"></video>
```

In the resource row, change each `span` to an `a` element once the public URL is known, for example `<a href="YOUR_PAPER_URL">Paper</a>`.

If you upload through the GitHub website, Finder can reveal hidden files with Command–Shift–Period. Empty asset folders can also be created later by uploading the corresponding media files.
