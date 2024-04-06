Certainly! Based on our discussion, I'll reorganize the entire codebase into a more modular structure, including routes for `/city` and `/state` and their respective controllers. This structure assumes you have a `db.js` for managing the database connection. Here’s how the restructured codebase would look:

### Project Structure
- `app.js` - Entry point of the application.
- `db.js` - Database connection setup.
- `/routes`
  - `cityRoutes.js`
  - `stateRoutes.js`
- `/controllers`
  - `cityController.js`
  - `stateController.js`

### db.js (Database Connection)
```javascript
const { Pool } = require('pg');
require('dotenv').config();

const pool = new Pool({
  connectionString: process.env.DATABASE_URL
});

module.exports = { pool };
```

### /routes/cityRoutes.js
```javascript
const express = require('express');
const router = express.Router();
const cityController = require('../controllers/cityController');

router.get('/', cityController.getCities);

module.exports = router;
```

### /routes/stateRoutes.js
```javascript
const express = require('express');
const router = express.Router();
const stateController = require('../controllers/stateController');

router.get('/', stateController.getStates);

module.exports = router;
```

### /controllers/cityController.js
```javascript
const { pool } = require('../db');

exports.getCities = async (req, res) => {
  try {
    let query = 'SELECT id, city FROM uscitymapapi_us_cities_ovokpus';
    const queryParams = [];
    
    const page_num = parseInt(req.query.page_num, 10);
    const page_size = parseInt(req.query.page_size, 10);
    const id = parseInt(req.query.id, 10);
    const state_id = req.query.state_id;

    if (!isNaN(id) && id > 0) {
      query += ' WHERE id = $1 ORDER BY city';
      queryParams.push(id);
    } else if (state_id) {
      query += ' WHERE state_id = $1 ORDER BY city';
      queryParams.push(state_id);
    } else if (!isNaN(page_num) && !isNaN(page_size) && page_num > 0 && page_size > 0) {
      const offset = (page_num - 1) * page_size;
      query += ' ORDER BY city LIMIT $1 OFFSET $2';
      queryParams.push(page_size, offset);
    } else {
      query += ' ORDER BY city';
    }

    const { rows } = await pool.query(query, queryParams);
    res.json(rows);
  } catch (err) {
    console.error(err);
    res.status(500).send('Server Error');
  }
};
```

### /controllers/stateController.js
```javascript
const { pool } = require('../db');

exports.getStates = async (req, res) => {
  try {
    let query = 'SELECT id, name AS state FROM your_states_table'; // Adjust the table name accordingly
    const queryParams = [];
    
    const id = parseInt(req.query.id, 10);
    const page_num = parseInt(req.query.page_num, 10);
    const page_size = parseInt(req.query.page_size, 10);

    if (!isNaN(id) && id > 0) {
      query += ' WHERE id = $1';
      queryParams.push(id);
    } else if (!isNaN(page_num) && !isNaN(page_size) && page_num > 0 && page_size > 0) {
      const offset = (page_num - 1) * page_size;
      query += ' ORDER BY id LIMIT $1 OFFSET $2';
      queryParams.push(page_size, offset);
    } else {
      query += ' ORDER BY id';
    }

    const { rows } = await pool.query(query, queryParams);
    res.json(rows);
  } catch (err) {
    console.error(err);
    res.status(500).send('Server Error');
  }
};
```

### app.js (Application Entry Point)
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
```

Make sure to replace `'your_states_table'` with the actual table name in your database in the `stateController.js`. This modular structure organizes your code into logical segments, making it easier to manage and extend.