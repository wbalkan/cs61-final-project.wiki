# Process Timeline
* Hosted database on Amazon AWS RDS. Credit to Daniel L. Followed the instructions and links he found to host the database (30 minutes)
* Created initial frontend project.
* Had to troubleshoot localhost connection issues, finally resolved using [this](https://github.com/vercel/next.js/discussions/47670) thread by uninstalling and reinstalling correct version of node.js. (2 hours)
* Created a backend using node.js and mysql2 which connects to and queries the database. Referenced [this](https://www.sitepoint.com/using-node-mysql-javascript-client/) tutorial(1 hour)
* Connected placeholder frontend to this backend using fetch commands. Debugged issue where HTML was being returned instead of JSON (issue with API URL) (2 hours)
* Designed and sketched website structure, pages, and functionality (30 minutes)
* Created SQL queries for different pages (30 minutes)
* Implemented website functionality
  * Created basic page and component structure. Implemented routing, navbar, and page structure (1.5 hours)
  * Fleshed out restaurant info page with SQL queries and visualizations
    * Menu items with high/low amounts of a nutrient
    * Dashboard with average amounts of nutrients per menu item

  