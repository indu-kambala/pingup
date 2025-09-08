**PINGUP**

Pingup is a cutting-edge social media platform designed to bring people closer by enabling seamless connections, content sharing, and real-time communication. Users can create and share posts, stories, and multimedia content while interacting with friends through a robust messaging system. Built with React, Express, and MongoDB, Pingup leverages modern web technologies to deliver a fast, responsive, and secure user experience. Its intuitive interface, real-time features, and customizable profiles make it an engaging platform for both casual users and active social communities.
<img width="1909" height="996" alt="image" src="https://github.com/user-attachments/assets/dfd78ef7-7cd4-4d9f-ab74-de3e5d2bb423" />
<img width="1679" height="731" alt="image" src="https://github.com/user-attachments/assets/74c04fb3-b80d-4a09-a17b-f77c6242cf34" />
<img width="1057" height="818" alt="image" src="https://github.com/user-attachments/assets/ec15bc75-d32a-403f-8bb2-e812ad6557c0" />
<img width="1688" height="721" alt="image" src="https://github.com/user-attachments/assets/1ea6b476-0047-4891-b19a-630ef19deb70" />
<img width="1678" height="742" alt="image" src="https://github.com/user-attachments/assets/c29ccd8e-3d72-47aa-9aaa-31bcf7d92da9" />
<img width="1670" height="731" alt="image" src="https://github.com/user-attachments/assets/ca5b86b0-5744-407b-800f-067884bb9d1c" />
<img width="1686" height="726" alt="image" src="https://github.com/user-attachments/assets/06684395-660b-48f0-a6cf-c6f1fb5c0949" />
<img width="1687" height="556" alt="image" src="https://github.com/user-attachments/assets/549e4a61-236b-4a4c-8ef7-2cfbf86986b3" />
## ✨ Features  

### 🔗 **Core Features**  
- **Feed** – Browse posts (text, images, videos).  
- **Stories** – Create temporary stories that disappear after 24 hours.  
- **Create Post** – Share text, images, videos with hashtags & mentions.  
- **Messages** – Real-time one-to-one messaging powered by **Socket.IO**.  
- **Connections** – Friend system (mutual connections).  
- **Profile** – Customizable profile with bio, profile picture, and personal details.  
- **Discover** – Explore new users and trending content *(future update)*.  

### 🎨 **Additional Features**  
- **Dark Mode** – Smooth theme toggle between light/dark mode.  
- **Authentication** – Secure login with **Email/Password** & **Google OAuth**.  
- **Responsive UI** – Optimized for mobile and desktop.  

---

## 🛠️ Tech Stack  

### **Frontend**  
- React  
- Redux Toolkit (for state management)  
- Tailwind CSS (for styling)  

### **Backend**  
- Node.js  
- Express.js  
- MongoDB with Mongoose  
- Socket.IO (for real-time chat)  

### **Authentication & Security**  
- JWT (JSON Web Tokens)  
- Google OAuth 2.0  
- bcrypt.js (for password hashing)  

### **Other Tools**  
- Vercel (for hosting frontend)  
- Cloudinary / AWS S3 (for media storage, optional)

## ⚙️ **Installation & Setup**  

### 1️⃣ **Clone the Repository**  
git clone https://github.com/indu-kambala/pingup.git  
cd pingup  

### 2️⃣ **Backend Setup (Express + MongoDB)**
cd server
npm install


Create a .env file inside server/:

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret


Start backend:

npm run dev

### **3️⃣ Frontend Setup (React)**
cd ../client
npm install


Create a .env file inside client/:

REACT_APP_API_URL=http://localhost:5000


Start frontend:

npm start

## 🚀 **Usage**  
- Open `http://localhost:3000` in browser.  
- Register or login using **Email/Password** or **Google**.  
- Create posts, share stories, and connect with friends.  
- Start real-time chats with your connections.  
- Toggle between **light 🌞 and dark mode 🌙**.  

---

## 🔮 **Future Improvements**  
- Add **Discover tab** for trending posts & user suggestions.  
- Add **Notifications system**.  
- Add **Group chats**.  
- Deploy full app (frontend + backend) to **Vercel / Render / AWS**.  

---

## 🤝 **Contributing**  
Pull requests are welcome! For major changes, please open an **issue** first to discuss what you’d like to improve.  

---

## 📜 **License**  
This project is licensed under the **MIT License**.  


