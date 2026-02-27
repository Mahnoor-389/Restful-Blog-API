# 📘 Blog Posts API — MongoDB & Mongoose ODM
### Lecture Demo Project

---

## 🗂️ Project Structure

```
blog-api/
│
├── src/
│   ├── config/
│   │   └── db.js              ← MongoDB connection
│   │
│   ├── models/
│   │   └── BlogPost.js        ← Mongoose Schema & Model
│   │
│   ├── controllers/
│   │   └── blogController.js  ← CRUD Logic
│   │
│   ├── routes/
│   │   └── blogRoutes.js      ← API Endpoints
│   │
│   ├── middleware/
│   │   └── errorHandler.js    ← Error Handling
│   │
│   ├── app.js                 ← Express App Setup
│   └── server.js              ← Entry Point
│
├── .env                       ← Environment Variables
├── .env.example               ← Template for .env
├── .gitignore
├── package.json
└── README.md
```

---

## ⚡ Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Make sure MongoDB is running (Windows)
# Press Win+R → type: services.msc → find MongoDB → Start

# 3. Start development server
npm run dev

# 4. Seed demo data (open browser or Postman)
POST http://localhost:5000/api/posts/seed
```

---

## 📡 API Endpoints

| Method | Endpoint                    | Description         |
|--------|-----------------------------|---------------------|
| GET    | /api/posts                  | Get all posts       |
| POST   | /api/posts                  | Create a new post   |
| GET    | /api/posts/:id              | Get post by ID      |
| PUT    | /api/posts/:id              | Update a post       |
| DELETE | /api/posts/:id              | Delete a post       |
| PATCH  | /api/posts/:id/publish      | Toggle publish      |
| POST   | /api/posts/seed             | Seed demo data      |

---

## 🧪 Test with Postman / Thunder Client

### 1️⃣ Seed Demo Data
```
POST http://localhost:5000/api/posts/seed
```
No body needed.

---

### 2️⃣ Get All Posts
```
GET http://localhost:5000/api/posts
```

With filters:
```
GET http://localhost:5000/api/posts?category=Technology
GET http://localhost:5000/api/posts?published=true
GET http://localhost:5000/api/posts?page=1&limit=2
```

---

### 3️⃣ Create a New Post
```
POST http://localhost:5000/api/posts
Content-Type: application/json

{
  "title": "My First Blog Post",
  "content": "This is the content of my very first blog post. It has enough text.",
  "author": "Your Name",
  "category": "Education",
  "tags": ["nodejs", "mongodb", "lecture"],
  "isPublished": false
}
```

---

### 4️⃣ Get Single Post by ID
```
GET http://localhost:5000/api/posts/PASTE_ID_HERE
```

---

### 5️⃣ Update a Post
```
PUT http://localhost:5000/api/posts/PASTE_ID_HERE
Content-Type: application/json

{
  "title": "Updated Post Title Here",
  "content": "This content has been updated during the lecture demo.",
  "author": "Your Name",
  "category": "Technology"
}
```

---

### 6️⃣ Toggle Publish Status
```
PATCH http://localhost:5000/api/posts/PASTE_ID_HERE/publish
```
No body needed.

---

### 7️⃣ Delete a Post
```
DELETE http://localhost:5000/api/posts/PASTE_ID_HERE
```

---

## 🏗️ Blog Post Schema

```javascript
{
  title:       String  (required, 5-100 chars)
  content:     String  (required, min 10 chars)
  author:      String  (required)
  category:    Enum    [Technology, Education, Health, Travel, Food, Other]
  tags:        [String]
  isPublished: Boolean (default: false)
  views:       Number  (auto-incremented on GET)
  createdAt:   Date    (auto by timestamps)
  updatedAt:   Date    (auto by timestamps)
}
```

---

## 💡 Key Mongoose Concepts Covered

| Concept             | Where Used                          |
|---------------------|-------------------------------------|
| Schema Definition   | models/BlogPost.js                  |
| Model Creation      | models/BlogPost.js                  |
| Validation          | Schema field rules                  |
| Model.create()      | createPost controller               |
| Model.find()        | getAllPosts controller               |
| Model.findById()    | getPostById controller              |
| Model.findByIdAndUpdate() | updatePost controller         |
| Model.findByIdAndDelete() | deletePost controller         |
| Model.insertMany()  | seedDemoData controller             |
| .sort() .skip() .limit() .select() | getAllPosts query      |
| timestamps option   | Schema options                      |
