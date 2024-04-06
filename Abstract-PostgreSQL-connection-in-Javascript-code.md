To abstract the PostgreSQL connection string in your JavaScript code, you can use environment variables. This approach enhances security by keeping sensitive information like the database connection string out of your source code. You can achieve this by using the `dotenv` package in Node.js, which loads environment variables from a `.env` file into `process.env`.

Here's how you can do it:

1. **Install dotenv**: First, you need to install the `dotenv` package. You can do this by running `npm install dotenv`.

2. **Create a .env File**: In your project root, create a file named `.env`. In this file, you will store your PostgreSQL connection string and any other environment variables.

   ```
   DATABASE_URL=postgres://yourUsername:yourPassword@yourHost/yourDatabase
   ```

3. **Update Your Code**: Modify your JavaScript code to use the environment variable.

   ```javascript
   require('dotenv').config();

   const express = require('express');
   const { Pool } = require('pg');
   const app = express();
   const port = 3000;

   // Use the environment variable
   const pool = new Pool({
     connectionString: process.env.DATABASE_URL
   });

   // ... rest of your code remains the same
   ```

4. **Exclude .env File from Version Control**: Make sure to add `.env` to your `.gitignore` file to prevent it from being committed to version control. This is crucial for maintaining the security of your sensitive data.

5. **Setting Environment Variables in Production**: In your production environment, you should set the environment variable (`DATABASE_URL` in this case) through your hosting service's configuration settings.

By following these steps, you abstract your database connection string from your codebase, enhancing the security and maintainability of your application.