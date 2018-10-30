## Server-side

### Express
- routing middleware for Node.js
- provides HTTP utility methods and middleware to create an API (routes)
   - declarative routing - `app.GET()`, `app.POST()`

### Linting
- the `plugins key` must be added to the `.eslintrc.json`; it's required to enable the React plugin
```
"plugins": [
    "react"
  ]
```
- eslint modules
   - `eslint-plugin-react` - extends ESLint rules to cover React
   - `eslint-plugin-import` - 
   - `eslint-plugin-jsx-a11y` - plugin checker for a rule called react-a11y; identifies accessibility issues in React
- add in modules for testing
   - `mocha`
- rule levels
   - "off" or 0 - turn the rule off
   - "warn" or 1 - turn the rule on as a warning (doesn’t affect exit code)
   - "error" or 2 - turn the rule on as an error (exit code is 1 when triggered)

### `body-parser`
- used to parse form data in POST requests into the req.body object
- [parsers available with `body-parser`](https://www.npmjs.com/package/body-parser)
   - JSON body parser
   - Raw body parser
   - Text body parser
   - URL-encoded form body parser

### Logging (Winston + Morgan) (optional)
- winston: general logging middleware
- morgan: HTTP request logging middleware

### Testing (optional)
#### Test runner (e.g., Mocha)
#### Assertion library (e.g., Chai)

### Other useful server-side middleware
- dotenv.js: loads env variables from a .env file into process.env.  
- Storing configuration in the environment separate from code is based on The Twelve-Factor App methodology.

## Client-side
### Basic Setup: React + Webpack + Babel

#### React
- open source library to create reusable views

#### Compiler (Babel)
- transpiles ES6 javascript to ES5 for backward compatibility with older browsers. 

#### Weback: bundler
- alternative is Browserify?
- let's you write modular code for your client and then bundle it together into small packages to optimize load time
- under the hood it builds a dependency graph when it processes your application
   - it starts from a list of modules defined in its config file (webpack.config.js) and recursively builds a dependency graph that includes every module your application needs, then packages all of those modules into a small number of bundles to be loaded by the browser.
- let's you write client-side code that uses `require` in the same way that you would use it in Node; browsers don't have the `require` method defined
- https://auth0.com/blog/webpack-a-gentle-introduction/

Setup
- add a `dist` folder to the project root
- will contain everything you need to publish your web app to a hosting server: the HTML and JS files to serve your app.

### Additional middleware for the client side

### React Router: routing for the client side
- provides a collection of navigational components
- sample functionality:
   - keeps UI in sync with URL - how?
   - bookmarkable URLs
   - lazy code loading - why?
   - dynamic route matching ?

### Redux: application state management

#### 
store - object that stores immutable application state
actions - possible state changes
reducers - functions that update current state given a specified action
Reducers
one for each REST endpoint (benchmarks, benchmark, etc)
Actions
each reducer will map to a several possible actions (??)
4 types of async actions:
REQUEST: action that triggers the respective reducer and shows loading
SUCCESS: shows results of an action
FAILURE: shows an error
CLEAR: resets the redux state for a store object