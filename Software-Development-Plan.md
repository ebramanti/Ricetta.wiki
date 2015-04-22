#Software Development Plan

##Table of Contents

  * **4.1   Plan Introduction**
     - 4.1.1 Project Deliverables
  * **4.2   Project Resources**
     - 4.2.1 Hardware Resources
     - 4.2.2 Software Resources
  * **4.3   Project Organization**
  * **4.4   Project Schedule**
     - 4.4.1 PERT / GANTT Chart
     - 4.4.2 Task / Resource Table
     - 4.4.3 Class Schedule (optional)

##4.1 Plan Introduction
This Software Development plan provides the details of the planned development for Ricetta. Ricetta is a web application for recipe management and curation. It allows users to digitize their own recipes into a personal list that syncs to their own personal account. If the recipe is publicly shared, it becomes part of the Curator: a global network of recipes created by users of Ricetta.

There are two primary justifications behind Ricetta's concepts and development. The first is a serious need on the internet for digital management of recipes, with a clean interface and personal recipe storage front-and-center. The second reason is Ricetta's focus on being a minimum viable product with potential to grow in functionality beyond final release.

Ricetta's development plan consists of two parts. The first portion of development is building the API for the app, which allows for extensibility of a mobile/native app if future work continues beyond the final delivery of Ricetta. The second stage of development is building the front-end web application for end-users of Ricetta. The web application allows users to access a responsive webpage across devices. Deliverables will include these two parts of the product, as well as subsequent unit testing, database queries, CSS/styling, and deployment to servers. 

<table cellpadding=10>
    <tr>
        <td align="justify"><strong>Item</strong></td>
        <td align="justify"><strong>Description</strong></td>
        <td align="justify"><strong>Delivery Week</strong></td>
    </tr>
    <tr>
        <td>API</td>
        <td>Ricetta's API (backend, queries & unit testing)</td>
        <td>Week 12</td>
    </tr>
    <tr>
        <td>Front-End JS App</td>
        <td>Front-end web app & alpha release</td>
        <td>Week 15</td>
    </tr>
    <tr>
        <td>CSS & Styling</td>
        <td>Improvement of web app look & beta release</td>
        <td>Week 16</td>
    </tr>
    <tr>
        <td>Final Release</td>
        <td>Completion and Delivery of Ricetta</td>
        <td>Week 17</td>
    </tr>
</table>

###4.1.1 Project Deliverables
* **API**
    - Completion by Week 12
    - Includes Go API and necessary Neo4j queries
    - Will include AT LEAST basic test coverage of API routes
        * API Routes - these describe the different resources needed for the front-end application to access, such as recipe creation and viewing
    - Simple front-end interface to demonstrate routes will be shipped with this deliverable
* **Front-End JavaScript Application**
    - Completion by Week 15 (Alpha Release)
    - Includes Backbone/Marionette front-end web application
    - Able to hit **major endpoints** (recipe creation, deletion, and editing) and be **minimally styled** (basic CSS colors, formatted to fit to screen size)
    - Any needed improvements to API & additional test coverage shipped with this deliverable
* **CSS & Styling**
    - Completion by Week 16 (Beta Release)
    - Includes improved CSS and styling
    - Logo and planned design paradigm will be shipped with this release
    - Any needed improvements to API (testing) & JS app shipped with this deliverable
* **Final Release**
    - Completion by Week 17
    - Final, polished release deployed and hosted at https://ricetta.io
    - Includes any final changes to API, JS app and CSS/styling

## 4.2 Project Resources
In this section, the necessary resources to complete Ricetta will be discussed, including the necessary hardware requirements for servers, development, and for the end-user. It will also touch on the necessary software requirements for the API, unit testing suite, and for the front-end web application. Keep in mind these are minimum requirements for final delivery of the software, and can be subject to change as needs are determined during development.
### 4.2.1 Hardware Resources
#### 4.2.1.1 API Server & Database (Neo4j)
There will be a separate computer required for the Ricetta API and Neo4j database, meeting a necessary separation of concerns as planned in Ricetta's development. The specs are listed below for the computer.

**DigitalOcean $10 Tier Droplet**
* 1 CPU
* 1 GB RAM
* 30GB SSD
* 2 TB Transfer Rate

####4.2.1.2 Web Application Server
The Ricetta web application will be served from its own server instance, and will fulfill the needs of serving a single page application that connects to the external Ricetta API. Specs for this server are listed below.

**DigitalOcean $10 Tier Droplet**
* 1 CPU
* 1 GB RAM
* 30GB SSD
* 2 TB Transfer Rate

####4.2.1.3 End User Resources
Ricetta is a web application, and will need to be accessed through some form of web browser. At launch, Chrome and select mobile browsers will be supported. Here are some more detailed hardware specs for desktop and mobile.
##### 4.2.1.3.1 Desktop
Chrome is supported across different operating systems. Here are the minimum hardware requirements for Chrome:

    Category           Requirement
    ----------------   -----------------
    Processor          Intel Pentium 4 or later
    Hard Drive Space   350 MB
    RAM                512 MB
    OS                 Win XP or later, 
                       OS X 10.6 or later,
                       Ubuntu 12.04+, 
                       Debian 7+, 
                       OpenSuSE 12.2+, 
                       Fedora Linux 17
##### 4.2.1.3.2 Mobile
Ricetta will support Safari on iOS, Chrome on Android, and Internet Explorer on Windows Phone. It will support:
* iOS 8.0+
* Android 4.4+
* Windows Phone 8.1+

###4.2.2 Software Resources
Software resources used in Ricetta are defined in this section of the development plan. This section divides up software by stack components, with general software used in the final section.
####4.2.2.1 API (Go, Neo4j, Javascript)
* go-json-rest: RESTful JSON API framework for Golang
* Neo4j - Java-based graph database with a RESTful API for accessing data
* Jasmine-Node: spec-driven testing framework written in Node
* Frisby.js: RESTful API test framework

####4.2.2.2 Web (HTML, CSS and Javascript)
* Backbone.js - Javascript library for connecting and managing data from RESTful JSON APIs
* Marionette.js - Backbone extension for composite Javascript web applications
* Require.js - Javascript file loader for modularizing Javascript
* Handlebars.js - Templating language used with Backbone data models
* Skeleton.css - Minimal, responsive CSS boilerplate

####4.2.2.3 Miscellaneous
* Sublime Text - Primary Text Editor and IDE
* GoSublime - package that provides IDE-like functionality for Go development
* Github for Mac - version control
* Dash - API Documentation Browser
* Quiver - Note app for programmers

## 4.3 Project Organization
As outlined above, this project will have three major deliverables, prior to final release. Project development will be organized in a similar fashion, with the second and third deliverable being reorganized into one big portion of the project:
1. API
2. JS Web Application

These two components make up the full stack of Ricetta, and are both essential to completion and release of this application.
### 4.3.1 API
The API is the core of all data manipulation, persistence, and retrieval of Ricetta. Therefore, it is being developed first before the front-end interface. The API allows for user sign-in, viewing of all public recipes in the Curator, and personal persistence and sorting of recipes. Development will be approached in this order, with subsequent unit tests written at each step:

1. User Accounts: Signup, Login
2. Recipe Manipulation: Creation, Retrieval, Update, Deletion
3. Curator functionality: Retrieval of public recipes
4. Search functionality: Personal and Curator search

### 4.3.2 Javascript Web App
After the API is delivered, work will be primarily focused on finishing up the front-end data retrieval and functionality of the Backbone/Marionette application. Ricetta will be accessed by users through this application, and necessarily depends on a complete API for functionality. However, the Javascript app has its own logic to write and implement, so development shall be approached in this order:

1. Personal Recipe View: full-fledged functionality according to API routes
2. Curator View: viewing public recipes, and sorting of these recipes
3. Account/Settings View: Account Management
4. Profile View: Viewing profiles of other cooks

## 4.4 Schedule
This section provides schedule information for Ricetta.

###4.4.1 GANTT Chart
The project's GANTT chart can be found on my current Github Pages-hosted link [here](http://ricetta.io/gantt.html). Upon final delivery of software, the website will no longer be hosted by Github; however, the source code for the GANTT chart will be viewable on the [gh-pages branch here](https://github.com/jadengore/Ricetta/blob/gh-pages/gantt.html).

###4.4.2 Task/Resource Table
<table cellpadding=10>
    <tr>
        <td align="justify"><strong>Task</strong></td>
        <td align="justify"><strong>Resource</strong></td>
    </tr>
    <tr>
        <td>Initial Planning</td>
        <td>Sublime Text, Quiver (note application for programmers)</td>
    </tr>
    <tr>
        <td>Dependency Research</td>
        <td>Github, Dash, Sublime Text</td>
    </tr>
    <tr>
        <td>API Planning</td>
        <td>Github, Dash, Neo4j</td>
    </tr>
    <tr>
        <td>API: Data Modeling</td>
        <td>Golang</td>
    </tr>
    <tr>
        <td>API: Routes</td>
        <td>go-json-rest, Jasmine-Node, Frisby.js</td>
    </tr>
    <tr>
        <td>Front End JS Application</td>
        <td>Backbone/Marionette/Handlebars/Require.js</td>
    </tr>
    <tr>
        <td>CSS/Styling</td>
        <td>SkeletonCSS</td>
    </tr>
    <tr>
        <td>Final Delivery</td>
        <td>DigitalOcean (for hosting)</td>
    </tr>
</table>