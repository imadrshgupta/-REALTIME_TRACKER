# 🌍 REALTIME_TRACKER  
### **Real-Time Location Sharing App (Node.js + Socket.io + Leaflet)**

A production-ready, real-time live location tracking system built using **Node.js, Express, Socket.io, and Leaflet**.  
This project lets multiple users share their **live GPS location**, updated instantly on a beautiful interactive map.

---

## 📸 Screenshots  
> (Add your map screenshot here)
```
/screenshots/home.png
```

---

# 🚀 Live Demo  
🔗 **(Paste deployed link after hosting)**

---

# ⭐ Key Features  

### 🛰️ **Real-Time GPS Tracking**
- High-accuracy location updates using Geolocation API  
- Instantly broadcasts updated positions to all connected users

### 👥 **Multi-User Tracking**
- Every user gets a unique marker  
- Marker auto-deletes when user disconnects

### 🗺️ **Map Display with Leaflet**
- Clean OpenStreetMap tiles  
- Smooth marker movement  

### ⚡ **WebSockets (Socket.io)**
- Ultra-fast, real-time communication  
- Efficient event-handling for connect/disconnect events

### 🧱 **Clean & Scalable Architecture**
- Separation of client, views, public, and backend  
- Use of EJS templating for server-rendered UI

---

# 🛠️ Tech Stack  

### **Backend**
- Node.js  
- Express.js  
- Socket.io  

### **Frontend**
- HTML  
- CSS  
- Leaflet.js  
- EJS (templates)

### **Tools**
- nodemon (development)  
- Git + GitHub for version control  

---

# 📂 Project Folder Structure  

```
REALTIME_TRACKER/
│── public/
│   ├── css/
│   ├── js/
│   └── assets/
│── views/
│   └── index.ejs
│── app.js
│── package.json
│── README.md
│── .gitignore
│── Procfile (if deploying to Heroku)
```

---

# ⚙️ Installation & Setup (Local Machine)

### 1️⃣ Clone the Repository  
```bash
git clone https://github.com/<your-username>/REALTIME_TRACKER.git
cd REALTIME_TRACKER
```

### 2️⃣ Install Dependencies  
```bash
npm install
```

### 3️⃣ Start the Server  
```bash
npm start
```

### 4️⃣ Open Your Browser  
```
http://localhost:3000
```

---

# 🧪 Testing the App  

### ✔ Allow location permissions  
### ✔ Keep two tabs open  
You will see **two markers** moving — representing two live users.

---

# 🌐 Deployment Guide (Render, Railway, Heroku)

### 🔹 **Important: Use Dynamic PORT**
```js
const PORT = process.env.PORT || 3000;
server.listen(PORT, () => console.log("Server live on " + PORT));
```

---

## 🚀 Deploy on Render (Recommended)
1. Push code to GitHub  
2. Create new Render Web Service  
3. Set:
   - **Build Command:** `npm install`  
   - **Start Command:** `npm start`  
4. Deploy 🎉

---

## 🚀 Deploy on Railway
1. Connect GitHub repo  
2. Railway auto-detects Node  
3. Set start command → `npm start`  

---

## 🚀 Deploy on Heroku
1. Install Heroku CLI  
2. Create `Procfile`:
```
web: node app.js
```
3. Run:
```bash
heroku create
git push heroku main
```

---

# ⚠️ Important Notes

### 🔹 Match Socket Event Names  
Use same event name on client/server:
```
"user-disconnected"
```

### 🔹 Do NOT Commit Node Modules  
Use `.gitignore`:
```
node_modules/
.env
```

### 🔹 Keep Code Modular  
Future improvements become easier.

---

# 🔮 Future Enhancements (Roadmap)

- Usernames & profile pictures  
- Route history tracking  
- Geo-fencing  
- Real-time speed calculation  
- Custom animated markers  
- Dark mode map  

---

# 🤝 Contributing  
Pull requests are welcome.  
For major changes, open an issue first to discuss.

---

# 📄 License  
This project is licensed under the **MIT License** — free for personal & commercial use.

---

# 💖 Support  
Give a ⭐ on GitHub if you like this project!

---

### **Made with ❤️ by Adarsh Gupta**

