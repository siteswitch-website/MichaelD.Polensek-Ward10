Michael D. Polensek - Ward 10 website
=====================================

WHAT IS IN THIS FOLDER
- index.html  : the whole website (Home, About, Ward 10, News, Contact)
- img/        : all photos
- v/          : all videos
- robots.txt  : lets Google read the site
- sitemap.xml : tells Google where the site is

BEFORE YOU UPLOAD (1 minute)
Open robots.txt and sitemap.xml in Notepad.
Replace  YOUR-DOMAIN.com  with your real domain (example: ward10cleveland.com). Save.

PUT IT ONLINE WITH VERCEL
1. github.com -> New repository -> Upload files -> drag in everything inside this folder.
2. vercel.com -> Add New -> Project -> Import your repository.
   Framework Preset: Other -> Deploy.
3. Project -> Settings -> Domains -> add your domain -> copy the DNS records
   into your domain company (GoDaddy, Namecheap...). Wait for "Valid".
4. search.google.com/search-console -> Add property -> Domain -> verify with the TXT record
   -> Sitemaps -> type sitemap.xml -> Submit.

TEST ON YOUR COMPUTER
Double-click index.html to open it in your browser.
(Videos and fonts need internet the first time.)
