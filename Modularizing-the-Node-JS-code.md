Yes, modularizing your Express application is a best practice that helps in maintaining a clean codebase, making it easier to manage, understand, and extend. You can achieve this by splitting your application into smaller, reusable modules such as routes, controllers, and services. Here’s a basic example of how you could modularize your application:

### Step 1: Create a Routes Directory
Create a `routes` directory in your project. Inside this directory, create two files: `cityRoutes.js` and `stateRoutes.js`.

### cityRoutes.js
```javascript
const express = require('express');
const router = express.Router();
const { getCities } = require('../controllers/cityController');

// Define the route for cities and attach controller function
router.get('/', getCities);

module.exports = router;
```

### stateRoutes.js
```javascript
const express = require('express');
const router = express.Router();
const { getStates } = require('../controllers/stateController');

// Define the route for states and attach controller function
router.get('/', getStates);

module.exports = router;
```

### Step 2: Create a Controllers Directory
Create a `controllers` directory. Inside this directory, create `cityController.js` and `stateController.js`.

### cityController.js
```javascript
const { pool } = require('../db'); // Assuming you have a db.js that exports your pool

exports.getCities = async (req, res) => {
  // Your existing /city endpoint logic here
};
```

### stateController.js
```javascript
const { pool } = require('../db'); // Reuse the same pool connection

exports.getStates = async (req, res) => {
  // Your /state endpoint logic here
};
```

### Step 3: Set Up Your Express Application
Modify your main application file (e.g., `app.js`) to use the modular routes.

### app.js
```javascript
const express = require('express');
require('dotenv').config();
const cityRoutes = require('./routes/cityRoutes');
const stateRoutes = require('./routes/stateRoutes');

const app = express();
const port = 3000;

app.use('/city', cityRoutes);
app.use('/state', stateRoutes);

app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});

module.exports = app;
```

### Step 4: Create a Database Connection Module (Optional)
It's a good practice to have a separate module for your database connection. For instance, create a `db.js` in your project root.

### db.js
```javascript
const { Pool } = require('pg');
require('dotenv').config();

const pool = new Pool({
  connectionString: process.env.DATABASE_URL
});

module.exports = { pool };
```

### Advantages of Modularization:
- **Separation of Concerns**: Each part of your application (e.g., routing, business logic) is kept separate, making the code easier to navigate and maintain.
- **Reusability**: Components like database connections can be reused across different parts of your application.
- **Scalability**: Adding new features or endpoints becomes easier, as you can simply add new routes and controllers without cluttering existing files.

Remember to adjust the paths and implementations according to your project structure and specific needs.