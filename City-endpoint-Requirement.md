# `/city` returns list of all cities surrounded by city name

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

# /city accepts id and returns an array with single city
To modify your `/city` endpoint to accept an `id` parameter and return an array with a single city when this `id` is provided, you need to update the logic in your route handler. Here’s how you can do it:

1. **Extract `id` from the Request Query**: Check if the `id` parameter is provided in the request query.

2. **Modify the SQL Query for Filtering by ID**: If `id` is present, adjust your SQL query to fetch only the city with the specified `id`.

3. **Return the Result**: Since you are looking for a single city, the result should be an array containing only one object, or an empty array if no city matches the given `id`.

Here's the updated route code:

```javascript
app.get('/city', async (req, res) => {
  try {
    let query = 'SELECT id, name AS city FROM uscitymapapi_us_cities_ovokpus';
    const queryParams = [];
    
    const id = parseInt(req.query.id, 10);

    if (!isNaN(id) && id > 0) {
      query += ' WHERE id = $1';
      queryParams.push(id);
    } else {
      // Handle pagination or other query parameters here
      // ...
    }

    const { rows } = await pool.query(query, queryParams);
    res.json(rows);
  } catch (err) {
    console.error(err);
    res.status(500).send('Server Error');
  }
});
```

### Explanation:

- **Parsing `id`**: The `id` parameter is obtained from `req.query.id` and parsed to an integer.
- **SQL Query with `id` Filter**: If `id` is a valid number and greater than 0, the SQL query is modified to include a `WHERE` clause that filters the results by this `id`.
- **Parameterized Query**: `$1` in the query is a placeholder for the `id` value to protect against SQL injection.
- **Return Result**: The `rows` returned by the query will either contain a single city if a matching `id` is found, or be an empty array if no match is found.

### Testing:

- Test the endpoint with a valid `id` to see if it returns the correct city.
- Test with an `id` that doesn't exist in your database to check if it returns an empty array.
- Ensure that the endpoint still supports other functionalities (like pagination) when `id` is not provided.
