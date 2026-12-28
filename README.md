# OSCE visual question bank

Emergency medicine OSCE stations with pictures, model answers, timed mock exams and progress tracking. A static site for GitHub Pages, with no build step.

The questions, pictures and videos in `data/` are encrypted with AES-256-GCM. The key comes from a passphrase (PBKDF2-SHA256, 1,000,000 rounds) and is worked out in the browser. Ask the owner for the passphrase. Do not write it in this repository.

- `index.html`: the app
- `data/`: encrypted content

Marks, notes and exam results stay in your own browser. Use **Progress > Save progress to a file** to move them to another device.

To run it on your own computer: `python3 -m http.server 8000`, then open `http://localhost:8000`.

For exam revision only. Check answers against current guidelines and local protocols.
