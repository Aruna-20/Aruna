File: src/server.js

Description:

Implemented the main server configuration for the TenantOS Multi-Tenant B2B SaaS Architecture project using Node.js and Express.js. 
This file initializes the Express application, configures middleware, establishes the MongoDB database connection, and starts the application on the configured port. 
It also connects the required backend routes and handles incoming HTTP requests from the frontend. 
The server supports tenant-based application access through subdomains, allowing different companies to access their respective workspaces. 
This file acts as the central connection point between the frontend, backend routes, and database.
