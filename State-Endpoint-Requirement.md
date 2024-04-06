Create API to get state data
Create an API to get a list of states. The structure of a state is defined as follows:

type State = {
  id: number;
  state: string;
}
The response format is an array of State objects:

State[]
For pagination, the accepted parameters are page_size and page_num:

page_num is the number of the page.
page_size is the number of records to return.
For example, if this route is called: /state?page_num=1&page_size=10, it should return the first ten states sorted by ID like:

```json
[
  { "id": 1, "state": "ABC" },
  { "id": 2, "state": "DEF" },
  ...
  { "id": 10, "state": "XYZ" }
]
```

Additionally, ID is another search parameter. If this route is called: /state?id=2, it should return the state with ID 2, like:

```json
[
  { "id": 2, "state": "DEF" }
]
```

To add the `/state` endpoint functionality to your existing Express module, you'll extend the application by adding a new route handler for handling state data retrieval requests. This new route will support fetching a list of states, pagination, and fetching a specific state by ID, as per your requirement. Here's how to integrate it into your module:

```javascript
const express = require('express');
require('dotenv').config();
const { Pool } = require('pg');
const app = express();
const port = 3000;

const pool = new Pool({
  connectionString: process.env.DATABASE_URL
});

// Existing /city endpoint
app.get('/city', async (req, res) => {
  // Your existing /city endpoint code
});

// New /state endpoint
app.get('/state', async (req, res) => {
  try {
    let query = 'SELECT id, name AS state FROM your_states_table'; // Replace 'your_states_table' with the actual table name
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
});

app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});

module.exports = app;
```

### Notes:
- **Integration**: This code integrates directly into your existing module, adding a new `/state` route while keeping your `/city` route unchanged.
- **Table Name**: Make sure to replace `'your_states_table'` with the actual name of your table that contains the state data.
- **Error Handling**: The route includes basic error handling, similar to your `/city` route, to catch and respond to any errors that occur during query execution.
- **Pagination and ID Filtering**: The `/state` route supports fetching all states, paginated lists of states, or a specific state by ID, based on the provided query parameters.

Remember to replace placeholders like `'your_states_table'` with actual values relevant to your database schema. This code should now enable your Express application to serve both city and state data as per the defined requirements.