Steps to Run MongoDB as a Docker Container on Windows 11

1. **Install Docker Desktop**:

   - Download Docker Desktop from the [official website](https://www.docker.com/products/docker-desktop).
   - Run the installer and follow the on-screen instructions.
   - After installation, start Docker Desktop.

2. **Pull the MongoDB Docker Image**:

   - Open a terminal (Command Prompt or PowerShell).
   - Run the following command to pull the MongoDB image:
     ```sh
     docker pull mongo
     ```

3. **Run the MongoDB Container**:

   - Use the following command to run a MongoDB container:
     ```sh
     docker run --name mongodb -d -p 27017:27017 mongo
     ```
   - This command does the following:
     - `--name mongodb`: Names the container "mongodb".
     - `-d`: Runs the container in detached mode.
     - `-p 27017:27017`: Maps port 27017 on your host to port 27017 on the container.

4. **Verify the MongoDB Container is Running**:

   - Run the following command to list running containers:
     ```sh
     docker ps
     ```
   - You should see the MongoDB container listed.

5. **Connect to MongoDB shell in container**:
   - You can connect to MongoDB using a MongoDB client like MongoDB Compass or via the command line using `mongo` shell:
     ```sh
     docker exec -it mongodb mongosh
     ```

### Docker Commands

```sh
# Pull MongoDB image
docker pull mongo

# Run MongoDB container
docker run --name mongodb -d -p 27017:27017 mongo

# List running containers
docker ps

# Connect to MongoDB using mongo shell
docker exec -it mongodb mongosh

# List all databases
show dbs

# Create a new database
use Library

# Create a new User admin to access the database
db.createUser({
  user: "libAdmin",
  pwd: "securePassword123",
  roles: [{ role: "dbOwner", db: "library" }]
})

```

### Using MongoDB Compass

1. **Download and Install MongoDB Compass**:

   - Download MongoDB Compass from the [official website](https://www.mongodb.com/try/download/compass).
   - Install MongoDB Compass by following the on-screen instructions.

2. **Connect to MongoDB**:

   - Open MongoDB Compass.
   - In the "New Connection" dialog, enter the connection string: `mongodb://libAdmin:securePassword123@localhost:27017/library`.
   - Click "Connect".
