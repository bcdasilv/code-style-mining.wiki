Welcome to the code-style-mining wiki!

# Motivation and Goals

**Context:**

Code style is a set of rules or guidelines used when writing the source code for a computer program. It is often claimed that following a particular programming style will help programmers read and understand source code conforming to the style, and help to avoid introducing errors. For programmers, following conventional code styles, from an internal or external guidelines, can helps future development efforts become easier and more maintainable as more programmers work on the project overtime.

**Goal In this project:**

Software Development has become an increasingly collaborative process. Employees from one team may collaborate with each other, another team, or independent developers on the other side of the globe. As more and more files are written by more and more coders, the importance of program comprehension and code readability have also grown. Moreover, little is known about how developers around the world actually use different coding styles. 

In order to solve this problem, the goal of the project is to mine a large dataset of thousands of software repositories from GitHub to provide a broad view of developers’ coding style choices in various projects and programming languages. GitHub is a web-based hosting service for version control. It’s mostly used by programmers around the world to allow work and issues to be tracked on a project so that small or large teams working together can collaborate more efficiently. 

Furthermore, the project will also aim to analyze whether developers’ coding styles comply with well-known coding style sources, such as Google’s and Oracle’s style guidelines. By the end of the year, the project aims to be the first to mine developers’ coding style over an expansive dataset of public projects and showcase that data to enable future analysis work.


# Implementation Details

### Architecture

### Webapp
**Frontend**:
* **[React.js](https://reactjs.org/)** (v16.7.0) - _a JavaScript library for building user interfaces_
* **[Node.js](https://nodejs.org/)** (v10.13.0) - _JavaScript runtime built on Chrome's V8 JavaScript engine_
* **[Material UI](https://material-ui.com/)** (version: 3.8.3) - _React components that implement Google's Material Design_

**Backend**:
* **[Express.js](https://expressjs.com/)** (v4.16.4) - _Fast, unopinionated, minimalist web framework_
* **[Mongoose](https://mongoosejs.com/)** (v5.4.6) - _Mongoose MongoDB ODM, an elegant mongodb object modeling for node.js_
* **[dotenv](https://www.npmjs.com/package/dotenv)** (v6.2.0) - _Loads environment variables from .env file_
* **[Node.js](https://nodejs.org/)** (v10.13.0) - _JavaScript runtime built on Chrome's V8 JavaScript engine_

**Hosting service**:
* **[Heroku](https://www.heroku.com/)** - _a platform as a service (PaaS) that enables developers to build, run, and operate applications entirely in the cloud_

The backend uses Mongoose to connect to the project's mongodb database in order to query and fetch JSON documents that were saved as analysis output from the Java and Python analyzers. In addition, Express creates the API endpoints for outputting JSON data to be consumed by the frontend. The frontend's React web client, in turn, takes the JSON data and presents the code style analysis with charts and other logistics about each analyzed repositories.

Development/Build instructions:
https://github.com/tonyc856/code-style-data-vis/blob/master/README.md


# What we analyzed so far

