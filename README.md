# cs465-fullstack
CS 465 Full Stack Developement(MEAN)

# Architecture

# Compare and contrast the types of frontend development you used in your full stack project, including Express HTML, JavaScript, and the single-page application (SPA).
In the development of a specific section of the website, we employed a combination of Express, HTML, and JavaScript to effectively present the content to users. We crafted routes and controllers with Express and JavaScript to handle incoming requests from the browser, directing them to the appropriate pages. When a request was received, Express would either dynamically generate the desired page by utilizing a Handlebars template filled with data retrieved from the database or serve a pre-defined static HTML page. This collaborative approach among the various tools not only facilitated the management of server queries but also ensured seamless delivery of the final output to the frontend client, enhancing the overall user experience. The project's Angular component operated in a different way. The client receives the whole single page application (SPA) when the page loads for the first time. Once there, the browser's client side handles all site rendering and code execution. Only the retrieval of data from the database requires calls to the backend. Every time the page loads or is refreshed, Express makes several calls to the server. It takes longer to load all of the code from the backend when using an SPA. However, after that initial load, switching between pages within the SPA doesn't require any more server requests.

# Why did the backend use a NoSQL MongoDB database?
MongoDB is known for its rapid querying capabilities and excellent scalability, making it a perfect choice for modern front-end applications. Its document-oriented structure aligns seamlessly with the JSON format, allowing developers to easily store and manage data in a way that mirrors the structure of their applications. This compatibility facilitates a more intuitive data retrieval process, enhancing overall development efficiency and performance.

# Functionality

# How is JSON different from JavaScript and how does JSON tie together the frontend and backend development pieces?
JSON is a format definition for data. Numerous programming languages are compatible with it. JSON is used by JavaScript, a programming language, to specify objects. JSON and APIs are used to connect the frontend and backend. JSON is used by RESTful APIs to send and receive queries.

# Provide instances in the full stack process when you refactored code to improve functionality and efficiencies and name the benefits that come from reusable user interface (UI) components
Using Handlebars to replace parts of the static HTML pages with templates is one way to improve functionality through refactoring. This made it possible to modify the content displayed on a page while still reusing its structure. Moving the content used to fill the templates from static JSON files stored within the codebase to MongoDB was another refactor. This makes it possible to add or modify content data without having to update the website's code.

# Testing
In addition to the challenges of testing with additional security levels, methods for request and retrieval require different kinds of API testing of endpoints.

# Explain your understanding of methods, endpoints, and security in a full stack application
A client can communicate with a server in a variety of ways using HTTP methods. GET, POST, PUT, and DELETE are a few of the most popular HTTP methods. The client can use these HTTP methods to communicate with the server using the API endpoints. In order for a user to access some of the endpoints in this full stack application, security involved authenticating them and providing them with a valid JWT.

# Reflection

# How has this course helped you in reaching your professional goals?
My understanding of full stack programming has grown as a result of this course, which has also exposed me to new technologies like Express. As a full stack developer, I have worked only on pre-existing projects throughout my career. I haven't got the chance to start a full stack application from scratch. This made it easier for me to see and comprehend how the many components of a full stack application work together.

# What skills have you learned, developed, or mastered in this course to help you become a more marketable candidate in your career field?
The experience I obtained in this training has helped me become more proficient in JavaScript. Additionally, it allowed me to leverage Node.js and Express with JavaScript on the backend. Knowing the fundamentals of an in-demand talent is beneficial, since I have seen Node.js knowledge listed as a must or desirable ability for numerous employment.
