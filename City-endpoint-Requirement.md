`/city` returns list of all cities surrounded by city name

output format: `[ { id, city } ]` where `id` is an integer city is a string having the name of city

To modify your Node.js application so that the `/city` endpoint returns a list of all cities in the format `[ { id, city } ]`, where `id` is an integer and `city` is a string representing the name of the city, you'll need to adjust your SQL query and response handling in your Express route. Here's an updated version of the route handling for `/city`:

```javascript
const express = require('express');
require('dotenv').config();
const { Pool } = require('pg');
const app = express();
const port = 3000;

const pool = new Pool({
  connectionString: process.env.DATABASE_URL
});

app.get('/city', async (req, res) => {
  try {
    let query = 'SELECT id, name AS city FROM uscitymapapi_us_cities_ovokpus';
    const queryParams = [];
    
    // Additional query parameters handling for pagination, filtering by id or state_id
    // ...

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
```

### Key Points:

1. **SQL Query**: The query `SELECT id, name AS city FROM uscitymapapi_us_cities_ovokpus` fetches the `id` and `name` columns from your database, with the `name` column aliased as `city`. This ensures that the JSON response is in the format `[ { id, city } ]`.

2. **Error Handling**: The `try...catch` block is used to handle any potential errors that might occur during the database query execution.

3. **Environment Variable for Database Connection**: The database connection string is obtained from an environment variable for better security and configurability.

4. **Response**: The `res.json(rows)` sends the result of the query as a JSON response to the client.

5. **Pagination and Filtering**: You can add additional logic to handle pagination and filtering by `id` or `state_id` as per your earlier requirements.

6. **Running the Server**: The application listens on the specified port and is ready to handle requests to the `/city` endpoint.

Make sure to test this endpoint using a tool like Postman or a browser for simple GET requests, and ensure that your database is correctly set up and accessible.