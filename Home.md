Welcome to the CoDrive wiki!

What you need to do:
* Sign in to Cloud 9 (https://c9.io)
* Check out the CoDrive project in Cloud 9 (using `https://github.com/ingvildodegard/CoDrive.wiki.git`)
* Create a folder called `data` in the root of the project
* In a cloud 9 terminal, run: `mongod --bind_ip=$IP --dbpath=data --nojournal --rest "$@"` to start the database
* [Set up database](Set up database)
* Run `npm install`
* Start the application by running `npm start`
* Open the application in a web browser: https://codrive-ingvild1976-1.c9.io (replace ingvild1976 with your username)
* Use [Advanced Rest Client](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo/related) to post rest calls. [Example](Advanced Rest Client example)