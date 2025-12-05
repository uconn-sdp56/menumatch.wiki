## 1. Overview
The HuskyEats API is a backend service that provides an accessible interface for utilizing UConn Dining Services data such as, dining hall locations, daily menus, and nutritional information. Currently, there is no developer-friendly way to access UConn Dining Services data and in order for our team to create any application involving UConn dining halls, we must have this information available to us. As a solution, we created the HuskyEats API which scrapes all of the aforementioned information from the UConn Dining Services websites daily.


## 2. System Architecture
The system is implemented using Node.js with Express.js and stores all data in a SQLite database. We scrape all of the information using a Python script, that utilizes the BeautifulSoup library, which executes daily using GitHub Actions.  

<p align="center">
  <img alt="HuskyEats API System Diagram" src="https://github.com/user-attachments/assets/c9bc4a42-be6a-48a5-ba0b-7b51d127625b" />
</p>

### 2.1 Backend Service Layer
The backend is hosted using Node.js and Express.js with TypeScript. It exposes a set of RESTful JSON endpoints that act as the single entry point for all user interactions. Each route is defined through Express routers and mapped to corresponding controllers that coordinate database access, response formatting, and validation. TypeScript is used across the codebase to ensure clear development among the team by using static typing.  
For example, the following is the dining hall router - [dininghall.ts](https://github.com/manos-alex/husky-eats/blob/master/apps/backend/src/routes/dininghall.ts), which defines two endpoints:
- `GET /dininghall` : Retrieve all dining hall data.
- `GET /dininghall:id` : Retrieve data for specific dining hall by id.
```typescript
import express from "express";
import { prisma } from "../prisma.js";

const router = express.Router();

router.get("/dininghall", async (req, res) => {
    try {
        const dininghalls = await prisma.diningHall.findMany({
            orderBy: { name: "asc" },
        });

        res.json(dininghalls);
    } catch (err) {
        console.error(err);
        res.status(500).json({ error: "Failed to fetch dininghalls" });
    }
});

router.get("/dininghall/:id", async (req, res) => {
    try {
        const id = Number(req.params.id);

        if (Number.isNaN(id)) {
            return res.status(400).json({ error: "Invalid dining hall id" });
        }

        const dininghall = await prisma.diningHall.findUnique({
            where: { id },
        });

        if (!dininghall) {
            return res.status(404).json({ error: "Dining hall not found" });
        }

        res.json(dininghall);
    } catch (err) {
        console.error(err);
        res.status(500).json({ error: "Failed to fetch dining hall" });
    }
});

export default router;
```
The respective routers for dining hall, menu item, and nutritional data are then centralized in a single parent router before being passed into the main `server.ts` file in which the backend service is ran from. We will go in more detail on specific endpoints in the next page [API Docs](https://github.com/uconn-sdp56/menumatch/wiki/HuskyEats-API-Documentation).

### 2.2 Database Layer
The HuskyEats API utilizes a SQLite database which is a good fit for this project because it is simple to manage, file-based, and well suited for the read-heavy workload expected for our applications. The file-based nature of SQLite allows us to deploy the API and the database together without the overhead of running a separate database server.  

Data access is handled through Prisma, which serves as the ORM (Object-Relational Mapping) layer between the Express application and the SQLite database. This allows us to query our database using JSON freely. The Prisma schema defines the core models for things like dining halls, menu items, and nutrition facts, as well as relationships between these models. For example, the following is the `MenuItem` model:
```prisma
model MenuItem {
  id      Int
  name    String
  meal    String
  hallid  Int
  date    DateTime
  station String

  @@id([id, name, meal, hallid, date])
}
```
You can find our full schema file with all three models [here](https://github.com/manos-alex/husky-eats/blob/master/apps/backend/prisma/schema.prisma).  

### 2.3 Web Scraping Script
To keep the API data current with UConn Dining Services, we utilize a Python-based ingestion pipeline. The script will fetch public dining information from UConn's official dining website daily and restructure it to be the format expected by our database. The scraper uses the `requests` library to download HTML pages and `BeautifulSoup` to parse through menus, meal times, menu items, and any available nutritional information. By automating this data collection process, we are able to avoid any missing data and ensure that the API reflects the latest menus.  

The script works by calling three functions in order: 
- `scrapeMenu` - Given a dining hall, meal time, and date, fetch the corresponding menu and scrape all menu items available.
- `scrapeNutrition` - Calling on each menu item scraped by the previous function, fetch and scrap the nutrition facts for that item.
- `push_menuitems` - Send all newly scraped data through the API into the database.

The script can be viewed [here](https://github.com/manos-alex/husky-eats/blob/master/jobs/scraper/scraper.py).

### 2.4 Deployment
The API is deployed as a managed web service on Render, which hosts the Node.js/Express application and the SQLite database. The service is built and started from the GitHub repository on each deploy, using a Node runtime specified in the project configuration. Environment variables are set on Render to configure database file path and API key. By packaging the API and database together on Render, the deployment is simple and cost effective.  

In order to have our web scraping script be automated, we need a service that can run scheduled jobs. We use a scheduled GitHub Actions workflow that runs the Python script on a daily basis. The workflow is triggered by a cron schedule and on each trigger, the workflow checks the code, sets up a Python environment, installs dependencies, and executes the script we described in the previous section. The workflow is given encrypted configuration values such as the API key in order to post to the database, stored as GitHub secrets. In order to see future menus with our API, we scrape two weeks ahead of the scraping date. We did this by initially scraping two weeks and now only scrape the day two weeks ahead.

### 2.5 Security
The HuskyEats API is intentionally designed to be mostly read-only for general usage, with all critical write operations restricted by an API key. All endpoints serving dining hall information, menus, and nutritional information are unauthenticated GET routes, allowing all users to access this data without managing user accounts or tokens. However any endpoint that modifies the database such as inserting new menu items or refreshing nutritional data requires credentials.  

This API key is stored securely as an environment variable and is only known to the automated Python web scraper. When the scraper needs to push new data into the system, it includes this secret in an authorization header with its requests. The backend then validates the credential on each request and will reject any attempt that does not have a matching secret. With this in place, we can allow users to freely access all read-only information while maintaining integrity with the data we store in our database.

## 3. Improvements
A consideration for future improvements is certainly migrating from a local SQLite database to a cloud-hosted solution such as MongoDB Atlas. The current SQLite setup couples the database tightly to the API service and limits options for things like scaling and backups. Moving to a NoSQL database would naturally align with the way the API already represents data as JSON objects. Hosting the database in the cloud would also bring operational benefits such as automatic backups, point-in-time recovery, monitoring, and easier scaling. While the current SQLite approach works, switching to NoSQL could help with developing in the future.