ElementLab
An interactive periodic table and chemistry toolkit for students. No installs, no build step: it is a single web page that also works offline.
Features
Periodic table of all 118 elements with the valency shown on every tile
Colour the table by category, valency, state at room temperature or block
Search by name, symbol or atomic number, and star your favourite elements
Element details: valency explained in plain words, typical ion, electron arrangement, Bohr model, electron configuration, melting and boiling points, electronegativity and more
Calculator: molar mass (brackets and hydrates such as Ca(OH)2 and CuSO4.5H2O work), mole converter (grams, moles, particles, gas volume at STP), molarity, and dilution
Make Formula: criss-cross method with step-by-step working and the compound's name
Compare any two elements side by side
Trends charts of mass, electronegativity, melting point and more
Quiz on symbols, valency, atomic numbers and categories
Light and dark theme, works on phones, installable as an app, works offline
Use it on your computer
Open index.html in any browser. That is all.
Publish it on GitHub Pages (free)
You do not need the command line. Everything can be done on the GitHub website.
Sign in to github.com and click New repository.
Name it, for example elementlab, keep it Public, and click Create repository.
Click uploading an existing file, then drag in everything inside this folder (index.html, sw.js, manifest.webmanifest, icon.svg, favicon.ico, .nojekyll and the icons folder). Click Commit changes.
Open Settings > Pages. Under Build and deployment, set Source to Deploy from a branch, choose the main branch and the / (root) folder, then click Save.
Wait about a minute and refresh. Your site will be live at https://YOUR-USERNAME.github.io/elementlab/.
Optional: in Settings > General > Social preview, upload social-preview.png so links to your repository show a nice picture.
Or with the command line
git init
git add .
git commit -m "Add ElementLab"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/elementlab.git
git push -u origin main
Then turn on Pages as in step 4 above.
Install it like an app
Once the site is live, open it on your phone or in Chrome or Edge and choose Add to Home screen or Install app. It will use the ElementLab icon and keep working without internet.
Updating the site later
After you change index.html, open sw.js and change elementlab-v1 to elementlab-v2 (then v3 and so on) so that visitors receive the new version.
Files
File
What it is
index.html
The whole app (HTML, CSS and JavaScript)
manifest.webmanifest
Makes the site installable as an app
sw.js
Lets the site work offline
icon.svg, favicon.ico, icons/
App icon in all the sizes browsers and phones need
social-preview.png
Picture for link previews (upload in repository settings)
.nojekyll
Tells GitHub Pages to serve the files as they are
Notes on the data
Atomic masses are standard values rounded to three decimals. Valencies are the usual textbook values; elements 104 to 118 are synthetic and their valencies are not known, so they show a "?". For radioactive elements the mass is the mass number of the most stable isotope. Please double check anything important against your textbook.
Licence
MIT, see LICENSE.
