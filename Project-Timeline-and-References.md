# Process Timeline
* Hosted database on Amazon AWS RDS. Credit to Daniel L. Followed the instructions and links he found to host the database (30 minutes)
* Created initial frontend project.
* Had to troubleshoot localhost connection issues, finally resolved using [this](https://github.com/vercel/next.js/discussions/47670) thread by uninstalling and reinstalling correct version of node.js. (2 hours)
* Created a backend using node.js and mysql2 which connects to and queries the database. Referenced [this](https://www.sitepoint.com/using-node-mysql-javascript-client/) tutorial (1 hour)
* Connected placeholder frontend to this backend using fetch commands. Debugged issue where HTML was being returned instead of JSON (issue with API URL) (2 hours)
* Designed and sketched website structure, pages, and functionality (30 minutes)
* Created SQL queries for different pages (30 minutes)
* Implemented website functionality (4.5 hours)
  * Created basic page and component structure. Implemented routing, navbar, and page structure (1.5 hours)
  * Fleshed out restaurant info page with SQL queries and visualizations (2 hours)
    * Menu items with high/low amounts of a nutrient (1 hour)
    * Dashboard with average amounts of nutrients per menu item (1 hour)
  * Fleshed out nutrition page with SQL queries and visualizations (1.5 hours)
    * Restaurant leaderboard (1 hour)
    * Item tables (30 minutes)
* Formatting and styling other intermediate pages (45 minutes)
* Deploying website and backend without breaking connection. Ended up trying to deploy on vercel, AWS Lambda, firebase, glitch.io, and render while searching for other options as well. I ended up needing to separate the two, deploying the frontend on vercel and the backend on render using [this](https://www.youtube.com/watch?v=poXp9uP8TfM) tutorial. This is not something I have done before, so I was initially under the impression that I needed to deploy to a serverless backend in order to have an option that did not cost any money. After trying to manipulate my original code unsuccessfully, I realized I could deploy the backend to render using a server, and deploy the frontend to vercel, as I was encountering issues with the frontend on render. (...4.5 hours)
* Write up (1.5 hours)

# References
Besides the references noted above, I also used the [React docs](https://react.dev/), ChatGPT, and StackOverflow/GitHub/other forums.
  