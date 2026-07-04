# Zinda Connect 💍

**Zinda Connect** is a matrimony and social networking platform built with Django REST Framework.  
It helps users create profiles, find matches, chat, subscribe to premium plans, and verify identity with Aadhaar.

---

## 🚀 Features

- **User Authentication**: JWT based Register, Login, Refresh Token
- **Multi-step Profile Creation**: Personal, Religion, Education, Location, Family details
- **Match & Like System**: Like profiles, get matches, add to favourites
- **Subscription & Payments**: Razorpay integration for premium plans
- **Chat System**: 1-to-1 chat with text, image, voice support
- **Aadhaar Verification**: For trusted profiles
- **Notifications**: Real-time likes, matches, messages
- **Admin Panel**: Manage users, verify profiles, view stats
- **Advertisements & Success Stories**

---

## 🛠️ Tech Stack

- **Backend**: Django 5.x, Django REST Framework
- **Database**: PostgreSQL / SQLite
- **Authentication**: SimpleJWT
- **Payments**: Razorpay
- **Media Storage**: Django Media
- **Other**: python-decouple, Pillow

---

## 📦 Installation & Setup

### 1. Clone the repository

git clone https://github.com/your-username/zinda_connect.git
cd zinda_connect2. Create virtual environmentbashpython -m venv
source venv/bin/activate  # For Mac/Linux
venv\Scripts\activate     # For Windows3. Install dependenciesbashpip install -r requirements.txt4. Create .env file
Create a .env file in root directory:envSECRET_KEY=your_django_secret_key_here
DEBUG=True

DB_NAME=zinda_db
DB_USER=postgres
DB_PASSWORD=yourpassword
DB_HOST=localhost
DB_PORT=5432

RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret5. 
Run migrations
python manage.py makemigrations
python manage.py migrate
6. Create superuser
python manage.py createsuperuser
7. Run server
python manage.py runserver  Server will run at: http://127.0.0.1:8000

📌 API Documentation

Base URL: http://127.0.0.1:8000
Auth: Authorization: Bearer <access_token>
Auth
```
Method             Endpoint               Description     
 POST         /api/auth/register/        Register new user
 POST         /api/auth/login/           Login and get JWT
 POST        /api/auth/token/refresh/    Refresh access token
```
 Profile
``` 
Method             Endpoint                        Description 
 GET       /api/auth/profile/                     Get my profile
 POST     /api/auth/profile/basic-details/       Step 1: Basic details 
 POST     /api/auth/profile/religion/            Step 2: Religion
 POST     /api/auth/profile/education/           Step 3: Education
 POST     /api/auth/profile/location/            Step 4: Location
 POST     /api/auth/profile/personal-details/    Step 5: Personal details
```
 Subscription & Payment
```
 Method             Endpoint                        Description 
 GET             /api/plans/                     Get all subscriptio plans
 GET            /api/auth/subscription/           Get my subscription
 POST           /api/auth/payment/create-order/   Create Razorpay order
 POST           /api/auth/payment/verify/         Verify payment
```
 Match & Chat
 ```
 Method             Endpoint                        Description
 POST           /api/auth/like-profile/            Like a profile
 GET            /api/auth/my-matches/              Get my matches
 GET            /api/auth/chat-rooms/              Get chat rooms
 POST           /api/auth/chat/send-message/       Send message
```
 Other
```
 Method              Endpoint                          Description
 POST           /api/auth/aadhaar-verification/        Submit Aadhaar
 GET            /api/auth/user-notifications/          Get notifications
 GET            /api/success-stories/                  Get success stories
 GET            /api/auth/ads/                         Get advertisements
 ```
 
Full Postman Collection: 
ZindaConnect_API.postman_collection.json

👨‍💼 Admin Panel

Access: http://127.0.0.1:8000/admin/
Admin can:
```
Verify/Reject
user profiles
Manage subscription plans
View payments and reports 
Manage ads and success stories
```
📁 Project Structure
```
zinda_connect/
├── accounts/          # User, Profile, Auth, Subscription
├── chat/              # ChatRoom, Message
├── payments/          # Razorpay Integration
├── notifications/     # Notifications
├── core/              # Settings, URLs
├── media/             # Uploaded files
├── .env               # Environment variables
├── requirements.txt
└── manage.py
```
🔒 Security

Use strong SECRET_KEY in productionSet DEBUG=False in productionUse HTTPS and proper CORS settingsNever commit .env file to git

🤝 Contributing

Fork the repoCreate feature branch: git checkout -b feature-nameCommit: git commit -m 'Add feature'Push: git push origin feature-nameCreate Pull Request

📄 License

This project is licensed under the MIT License.

```
📞 Contact
Developer: Shabna
Email: shabnap40@gmail.com
```
Made with ❤️ in Kerala
