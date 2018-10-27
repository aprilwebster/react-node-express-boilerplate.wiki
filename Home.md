## Server-side

### Router (Express)
- routing middleware for Node.js
- provides HTTP utility methods and middleware to create an API (routes)
   - declarative routing - app.GET(), app.POST()

### Logging (Winston + Morgan)
- winston: general logging middleware
- morgan: HTTP request logging middleware

### Testing
#### Test runner (e.g., Mocha)
#### Assertion library (e.g., Chai)

### Other useful server-side middleware
- bodyparser.js: used to parse form data in POST requests into the req.body object
- dotenv.js: loads env variables from a .env file into process.env.  Storing configuration in the environment separate from code is based on The Twelve-Factor App methodology.

## Client-side

### Compiler (Babel)
- transpiles ES6 javascript to ES5 for backward compatibility with older browsers. 

### Bundler
(e.g., webpack, Browserify)
- let's you write modular code for your client and then bundle it together into small packages to optimize load time

### React Router
- standard routing library for React that provides a collection of navigational components
- features
   - keeps UI in sync with URL - how?
   - bookmarkable URLs for web app
   - lazy code loading - why?
   - dynamic route matching ?

