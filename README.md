
# 🐳 Multi-Container App with Docker Compose

This project demonstrates how to set up a simple **multi-container web application** using **Docker Compose**, with a **Node.js** web server connected to a **MongoDB** database — both running in separate containers.

---

## 📂 Project Structure

multi-container-app/
│
├── docker-compose.yml        # Docker Compose configuration
├── web/
│   ├── Dockerfile            # Web app Docker image definition
│   ├── package.json          # Node.js dependencies
│   ├── package-lock.json
│   └── server.js             # Main application server

---

## 🚀 Features
- Node.js + Express backend
- MongoDB database running in its own container
- Docker Compose orchestration
- Automatic network linking between web and database containers
- Volume for persistent MongoDB data

---

## ⚙️ Getting Started

### 1️⃣ Clone the Repository
git clone https://github.com/<your-username>/multi-container-docker-compose-app.git
cd multi-container-docker-compose-app

### 2️⃣ Run the Application

Build and start the containers:


docker-compose up --build

This will:

* Build the Node.js app from the `web` directory
* Start the MongoDB container
* Connect both containers together in a shared network

---

## 🌐 Access the App

Once containers are running, open your browser and go to:

http://localhost:3000

You should see:

> “Hello from Node.js + MongoDB Docker setup!”

---

## 🧱 Stopping Containers

To stop the app:

docker-compose down
To remove containers, images, and volumes:

docker-compose down --rmi all -v

---

## ⚡ How the App Connects to MongoDB

The web app connects to MongoDB using the connection string defined in the environment variable:

MONGO_URL=mongodb://mongo:27017/mydb

This connection is automatically handled inside `server.js` using **Mongoose**:

mongoose
  .connect(MONGO_URL)
  .then(() => console.log("Connected to MongoDB"))
  .catch((err) => console.log(err));

Once connected, you can define models and create simple routes to interact with the database.

### Example: Add and Retrieve Data

Add this example to your `server.js` to test MongoDB interaction:

const ItemSchema = new mongoose.Schema({ name: String });
const Item = mongoose.model("Item", ItemSchema);

app.post("/items", async (req, res) => {
  const newItem = new Item({ name: req.body.name });
  await newItem.save();
  res.send("Item saved to database!");
});

app.get("/items", async (req, res) => {
  const items = await Item.find();
  res.json(items);
});

Now, you can:

* **POST** to `http://localhost:3000/items` with `{ "name": "Test Item" }`
* **GET** from `http://localhost:3000/items` to view saved items

---

## 🧰 Technologies Used

* **Node.js** – Server-side JavaScript runtime
* **Express.js** – Web framework for Node
* **MongoDB** – NoSQL database
* **Mongoose** – ODM for MongoDB
* **Docker & Docker Compose** – Containerization and orchestration tools

---

## 📘 Environment Variables

The web service connects to MongoDB using this variable:

MONGO_URL=mongodb://mongo:27017/mydb

This is already configured in the `docker-compose.yml` file.

---

## 🧑‍💻 Author

**Victoria Audu**
Frontend & DevOps Enthusiast
🌐 [GitHub](https://github.com/<your-username>)

---

## 🪣 License

This project is open-source and available under the [MIT License](LICENSE).


