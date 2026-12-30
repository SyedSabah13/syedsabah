# Syed Sabah Bin Mannan - portfolio website

This folder is the whole website:

- `index.html` is the main page: the 3D production-line tour.
- `simple.html` is the simple version (no 3D, quick to load). The two pages link to each other.
- The `assets` folder holds the photos, video clips, CV and the two 3D models (`assets/models`).

## Put it online with GitHub Pages (free)

1. Sign in to github.com (or make a free account).
2. Click **+** (top right) > **New repository**. Name it exactly `YOUR-USERNAME.github.io` (for example `syedsabah.github.io`). Choose **Public**, then click **Create repository**.
3. On the new repository page, click **uploading an existing file**.
4. Drag in `index.html`, `simple.html` **and** the `assets` folder (keep the folder as it is). Wait for the upload to finish, then click **Commit changes**.
5. Go to **Settings > Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main** and the folder to **/ (root)**. Click **Save**.
6. After a minute or two, the site is live at `https://YOUR-USERNAME.github.io`.

## Updating it later

- The same text is in both pages. If you change something, change it in `index.html` **and** `simple.html` (on GitHub: open the file > pencil icon > Commit changes).
- Your own intro words: in `index.html`, find the line that starts "Welcome to my production line." (just under a note that says "Intro: replace this paragraph") and replace that sentence.
- To swap your CV, upload a new PDF with the same name: `assets/Syed_Sabah_Bin_Mannan_CV.pdf`.
- Photos are in `assets/img`. Each gallery photo has a large file and a small `-sm` file.

## Good to know

- The 3D tour loads its 3D engine (three.js) from cdn.jsdelivr.net, so it needs the internet. If 3D cannot start on a device, the page says so and offers the simple version.
- Opening `index.html` straight from your computer may leave the photo frames on the factory wall blank and the two 3D models missing. They show once the site is online.
- The CAD bay shows the real models side by side: the Brick Clamper from its STEP file and the F-22 Raptor from the group's SolidWorks assembly. Each model is a `.json` file in `assets/models` (a GLB 3D model stored as text, so any web host serves it). The F-22's camouflage picture, `f22-jet-camo.jpg`, sits beside them.
- The tour opens on the day shift. The switch at the top changes to the night shift and remembers the choice in that browser.

## Before you share the link

- Ask your thesis supervisor whether the thesis numbers on the site can be public.
- The CV on the site has no phone number, and its References section says "Available on request".
- 
  
