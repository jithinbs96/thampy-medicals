# Thampy Medicals Website

Single-file static pharmacy website for **Thampy Medicals** (Chalakkuzhi, near Medical College, Thiruvananthapuram).

## Quick Launch on GitHub Pages
1. Create a public GitHub repository (e.g. `thampy-medicals`).
2. Upload all files in this zip to the repository root (`index.html`, `robots.txt`, `.nojekyll`, `README.md`).
3. Go to **Settings -> Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.

## Updating Details Later
Open `index.html` and edit the three lines near the top of the `<script>` tag:
- `PHONE`: currently `'+919746104494'`
- `FOUNDING_YEAR`: currently `1993` (also update `foundingDate` in the JSON-LD `<script>` inside `<head>` if changed)
- `PHOTOS`: add filenames (e.g. `['shop-front.jpg', 'counter.jpg']`) after uploading the images beside `index.html`.
