Vishweeshwara P — Portfolio Website (Cleaned & Verified Package)
================================================================

What changed in this update:
1. FIXED PROFILE PHOTO PATH:
   Your file inside GitHub `assets/` is named `vishweeshwara-profile.jpg.jpg`
   (double `.jpg.jpg` extension), which caused a 404 when `index.html` requested
   `assets/vishweeshwara-profile.jpg`.
   `index.html` now points to `assets/vishweeshwara-profile.jpg.jpg` so your photo
   shows up immediately as soon as you replace `index.html`!
   (Optional: if you later rename the photo on GitHub to `vishweeshwara-profile.jpg`,
   update that single `src=` line in `index.html` to match.)

2. REMOVED ALL DEFAULT / UNVERIFIED ACHIEVEMENTS & CLAIMS:
   Removed:
   - Final Hackathon — Tamil Nadu Skill (First Prize)
   - NEXUS HOME — ZYNEX (Runner-Up)
   - MEDVIOS (Runner-Up)
   - IDEATHON 1.0 — Health Innovators (Top 15)
   - Second Rank — First Year
   - Advanced Diploma in Java Programming (2024)
   - Industry 4.0 & IIoT certification
   Kept ONLY confirmed information:
   - BSNL, Chennai Industrial Visit (8 Oct 2025)
   - 5 GHz Microstrip Patch Antenna (23EC553 Mini Project-III, Nov 2026) + 6 real images
   - 10 unique verified certifications (7 Infosys Springboard + 3 IIT Bombay Spoken Tutorial)
   - Education (Mepco Schlenk Engineering College CGPA 7.67; AKV Matric HSS 84.67%) & Athlete

3. SHARP HERO LOAD:
   Above-the-fold hero elements now load immediately at full contrast instead of
   fading in slowly from opacity 0.

How to publish these updates on GitHub Pages
--------------------------------------------
1. Open https://github.com/Vishweeshwara/portfolio
2. Upload & replace `index.html`, `style.css`, and `README.txt` at the root of `main`.
   (You do NOT need to re-upload `assets/projects/` or `script.js` — they are already
   live and returning HTTP 200!)
3. Commit changes, wait 1–2 minutes, and hard-refresh (Ctrl+Shift+R):
   https://vishweeshwara.github.io/portfolio/
