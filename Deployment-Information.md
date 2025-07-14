This page documents how the IntelliMock application is deployed across its three major components:

- **Frontend** (Netlify)
- **Backend** (Render with Docker)
- **Database** (MongoDB Atlas)


## Netlify (Frontend)

<img width="1436" alt="image" src="https://github.com/user-attachments/assets/0a72f177-ddaa-4a40-8ab2-877de3af2301" />

Netlify was chosen for frontend hosting due to its free tier plan, which suited the project’s limited resource requirements. It also provides fast static hosting, easy CLI-based deployment, and instant preview URLs.

<img width="697" alt="image" src="https://github.com/user-attachments/assets/64bcd2a1-15bf-46ef-875e-7561afb0fe0c" />

Netlify CLI was used to manually deploy the site. I opted for manual deployment using the CLI. This means we have to rebuild and redeploy manually whenever the frontend is updated (auto CI/CD and main branch integration was not available).

to deploy a new build for the frontend:


   ```sh
   cd frontend

   # 1. Build the app (using Vite, React, etc.)
   npm run build

  # 2. Deploy the built files to Netlify (usually from the /dist directory)
  npx netlify deploy --prod --dir=dist
   ```


## Render (Backend)

<img width="1438" alt="image" src="https://github.com/user-attachments/assets/2c62403d-7d0d-47ac-b271-5502a227a37b" />

Render was chosen for backend hosting due to its free tier plan, much like Netlify. However, unlike Netlify, Render allows CI/CD integration even with private GitHub repositories. Once linked, it automatically detects changes pushed to the main branch and triggers a rebuild and redeploy, removing the need for any manual deployment configuration. Since the backend is built with Spring Boot (Java), Render did not offer a built-in Java environment like it does for Node.js or Python. Thus, we leveraged Render’s Docker support by writing a custom Dockerfile which performs a multi-stage build: it first compiles the application using Maven, then runs the .jar in a OpenJDK 17 environment and sets up basic runtime environment variables.

## MongoDB Atlas (Database)


<img width="1437" alt="image" src="https://github.com/user-attachments/assets/6fe8777d-98f0-4a30-a91c-600b222bdcfc" />

Since the project uses MongoDB as the database, it was a natural choice to use MongoDB Atlas for cloud hosting. Atlas offers also offers a free tier, making it suitable for our project. It also integrates smoothly with Render, as connecting the backend simply involves setting the MONGODB_URI environment variable with the Atlas connection string. This made setup straightforward without needing to host or manage a local database server.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/55977b75-b491-4f70-beac-e4f81577a6d8" />
<img width="600" alt="image" src="https://github.com/user-attachments/assets/e50533d7-3116-41a4-9159-f9f56ba967cf" />

MongoDB Atlas is configured to **only allow incoming connections from the backend service hosted on Render**.

The Render backend is assigned **static outbound IP addresses**, which are:

- `52.41.36.82`
- `54.191.253.12`
- `44.226.122.3`

These IPs have been **whitelisted in the Atlas Network Access panel** to ensure secure and restricted access to the database.

> This setup ensures that **only the deployed backend** (and not the public internet) can access the database cluster.
