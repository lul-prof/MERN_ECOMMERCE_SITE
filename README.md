E-Commerce Platform
A full-stack e-commerce application built with the MERN stack (MongoDB, Express.js, React.js, Node.js). This platform provides a complete shopping experience with user authentication, product management, shopping cart functionality, and multiple payment gateway integrations.
Features

User Authentication & Authorization: Secure login and registration system with role-based access (Admin/User)
Product Management: Browse products, view details, and search functionality
Shopping Cart: Add, remove, and manage items before checkout
Multiple Payment Gateways: Integrated with PayPal, Stripe, and Razorpay for flexible payment options
Admin Dashboard: Manage products, orders, and users (admin access only)
Toast Notifications: Real-time feedback for user actions using react-toastify
Responsive Design: Mobile-friendly interface that works across all devices

Tech Stack
Frontend:

React.js
React Router for navigation
React-Toastify for notifications
Axios for API calls

Backend:

Node.js
Express.js
MongoDB with Mongoose
JWT for authentication

Payment Integrations:

PayPal
Stripe
Razorpay

Getting Started
Prerequisites
Make sure you have the following installed:

Node.js (v14 or higher)
MongoDB
npm or yarn

Installation

Clone the repository

git clone <repository-url>
cd <project-directory>

Install dependencies for both frontend and backend

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

3. Set up environment variables
Create a `.env` file in the backend directory with your configuration:
```
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PAYPAL_CLIENT_ID=your_paypal_client_id
STRIPE_SECRET_KEY=your_stripe_secret_key
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret

Start the development servers

# Start backend server
cd backend
npm run dev

# Start frontend server (in a new terminal)
cd frontend
npm start
The application should now be running on http://localhost:3000
Test Credentials
User Accounts
Regular User:

Email: user@gmail.com
Password: user12345

Admin:

Email: admin@gmail.com
Password: admin12345

Payment Testing
PayPal Test Account

Email: sb-znjwa47817861@personal.example.com
Password: UEv5>/Id

Stripe Test Cards
US Bank Account:

Account Number: 000123456789
Routing Number: 110000000
Token: pm_usBankAccount_success

Visa:

Card Number: 4242 4242 4242 4242
CVC: Any 3 digits
Expiry: Any future date

Mastercard:

Card Number: 5555 5555 5555 4444
CVC: Any 3 digits
Expiry: Any future date

Note: When using Mastercard (5105 1051 0510 5100) for international payments, you may need to provide an address. Use:

Address: 21 Applegate Apartment, Rockledge Street
City: New York
State: New York
Country: US
Zipcode: 11561

Razorpay Test Cards (Indian cards only)
Visa:

Card Number: 4386 2894 0766 0153
CVV: 254
Expiry: Any future date

Toast Notifications
This project uses react-toastify for user feedback. Notifications appear for various actions throughout the app:

Success messages: "Item added to cart", "Order placed successfully"
Error messages: "Failed to process payment", "Invalid credentials"
Info messages: "Please login to continue"
Warning messages: "This action cannot be undone"

Toast notifications provide immediate feedback without disrupting the user experience, making the app feel more responsive and intuitive.
Contributing
Feel free to fork this project and submit pull requests. For major changes, please open an issue first to discuss what you would like to change.
License
This project is open source and available under the MIT License.



Backend URL=https://foreverbackend-tau.vercel.app

Admin_frontend=https://forever-market-place-i2ew.vercel.app

frontend_url=https://forever-market-place.vercel.app