HOW TO EDIT THE WEBSITE
1. Open the folder. Double-click index.html to see the site in your browser.
2. To change anything, open content.js with Notepad (or any text editor).
   - Add a publication: copy one line in "publications", paste it above, edit the text.
   - Add a job, project, talk, etc.: copy one { ... } line and edit it.
   - Add a photo: put photo.jpg in the "assets" folder and set "photo": "assets/photo.jpg".
   - Add a new section (e.g. Awards): use "extra", like
       {"title":"Awards","items":["Award 1","Award 2"]}
   - Keep every quote mark and comma (every line ends with a comma except the last one in a list).
3. Save, then refresh index.html in the browser.
The numbers in the top cards update by themselves.
Nothing is published: the site only exists on your computer until you choose a host.

- Top banner picture: put institute.jpg in the "assets" folder and set "heroImage": "assets/institute.jpg" (or use the editor). Empty shows the built-in sea artwork.

PHOTO CREDIT (top banner): "Stunning Sunrise on Egyptian Beach with Boat" by Dragan Cenic, from Pexels.
https://www.pexels.com/photo/stunning-sunrise-on-egyptian-beach-with-boat-30547808/
Licensed under the Pexels License (free to use, attribution not required but given here).
To use your own institute photo instead, replace assets/hero.jpg with your picture (same name) or use the editor.

Arabic: you can write any item in Arabic (title, detail, publication, membership, etc.). Each item aligns right automatically. Optional Arabic about-text: set "aboutAr" in content.js or use the editor field "نبذة بالعربي".

EASY WAY TO UPDATE (recommended): open editor.html, add or change things, then press the gold button "نزّلي الموقع كامل". It downloads a complete index.html with all your changes inside (no other file needed). Double-click it to see it. To publish, put that index.html in a folder (with the assets folder if you use your own photos) and upload the folder.
