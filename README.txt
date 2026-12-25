Sherbiny Code - Website Builder Upgrade

Upload index.html and sw.js to the ROOT of your existing GitHub repository and replace the old files.
Do NOT delete manifest.json, icon-192.png, or icon-512.png.

This update preserves the existing Firebase Authentication configuration and login flow.
It adds:
- Website Builder page
- Description-based local starter generation
- Editable index.html, style.css, script.js
- Live preview
- ZIP export of generated website files (requires internet for JSZip CDN)
- Manual editor remains available

Important:
The description generator in this first version selects and fills editable starter layouts locally. It is not yet connected to a generative AI model. A real AI integration requires a secure backend endpoint; never put a private AI API key in index.html.
