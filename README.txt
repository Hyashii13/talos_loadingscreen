PROJECT TALOS - LOADING SCREEN

Put this folder on GitHub Pages (free):
1. GitHub Desktop: File > New repository. Name: talos-loading. Local path: this folder's parent. Create.
   (Or drag this folder in with File > Add local repository, then "create a repository".)
2. Commit to main, then Publish repository. Untick "Keep this code private".
3. On github.com open the repository > Settings > Pages.
   Source: Deploy from a branch. Branch: main, folder / (root). Save.
4. After a minute the page is live at https://<your-github-name>.github.io/talos-loading/
5. Add this line to C:\server\garrysmod\cfg\server.cfg and restart the server:
   sv_loadingurl "https://<your-github-name>.github.io/talos-loading/"

Changing it later: edit the CONFIG block near the bottom of index.html
(Discord link, rules, tips, picture list). Swap pictures by replacing the files
in img/ (1920x1080 JPEGs, ideally under 400 KB each). Commit and push in
GitHub Desktop; the live page updates within a minute or two.
