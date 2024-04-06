To run and test your Node.js application with the API endpoint you've created, follow these steps:

### 1. Install Dependencies
First, ensure that you have Node.js installed on your system. Then, install the necessary packages (`express`, `pg`, and `dotenv` if you haven't already) using npm:

```bash
npm install express pg dotenv
```

### 2. Set Up Your Environment File
Create a `.env` file in your project's root directory (if you haven't already) and add your database connection string:

```plaintext
# .env file
DATABASE_URL=your_database_connection_string
```

Remember to replace `your_database_connection_string` with your actual PostgreSQL connection string.

### 3. Start the Application
Run your application using Node.js:

```bash
node your_app_filename.js
```

Replace `your_app_filename.js` with the name of your main application file.

### 4. Testing the API
You can test your API using different methods:

#### Using a Browser
For simple GET requests, you can test the API directly from a web browser. Just navigate to `http://localhost:3000/city` (or the appropriate endpoint you've set up).

#### Using cURL
From the command line, you can use cURL to test your API:

```bash
curl http://localhost:3000/city
```

This will send a request to your `/city` endpoint.

#### Using Postman
Postman is a popular application for testing APIs. You can create GET requests and include query parameters like `page_num`, `page_size`, `id`, or `state_id` to test different aspects of your API.

### 5. Checking the Output
Ensure that your API returns the expected results. This might be a list of cities, a single city, or cities filtered by state, depending on your query parameters.

### 6. Debugging
If things don't work as expected, check the following:

- Ensure your database is accessible and the connection string is correct.
- Check for any error messages in the console where you're running your Node.js application.
- Make sure the query parameters are correctly implemented in your API code.
- Validate the SQL queries if they are correctly fetching data from your database.

### 7. Further Testing (Optional)
For more comprehensive testing, you might consider writing automated tests using a framework like Jest or Mocha.

By following these steps, you should be able to run and test your Node.js application and the API you've created.