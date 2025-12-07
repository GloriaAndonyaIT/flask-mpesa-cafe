# 🍰 Cafe Ordering System with M-Pesa Integration

A full-stack cafe ordering application demonstrating M-Pesa mobile money payment integration using Flask (backend) and React + Tailwind CSS (frontend). Built as part of the Moringa School AI Capstone Project.

![Flask](https://img.shields.io/badge/Flask-3.0.0-green)
![React](https://img.shields.io/badge/React-18.0+-blue)
![M-Pesa](https://img.shields.io/badge/M--Pesa-Intasend-orange)
![Tailwind](https://img.shields.io/badge/Tailwind-3.0+-38B2AC)

---

## 📋 Table of Contents
1. [Project Overview](#-project-overview)
2. [Technology Stack](#-technology-stack)
3. [Features](#-features)
4. [System Requirements](#-system-requirements)
5. [Installation & Setup](#-installation--setup)
6. [Environment Configuration](#-environment-configuration)
7. [Running the Application](#-running-the-application)
8. [Testing M-Pesa Payments](#-testing-m-pesa-payments)
9. [API Documentation](#-api-documentation)
10. [AI Prompts Used](#-ai-prompts-used)
11. [Common Issues & Solutions](#-common-issues--solutions)
12. [Learning Reflections](#-learning-reflections)
13. [Future Enhancements](#-future-enhancements)
14. [Resources](#-resources)

---

## 📋 Project Overview

### Technology Choice
**M-Pesa Payment Integration via Intasend API**

### Justification
M-Pesa is the dominant mobile money platform in Kenya with over 30 million active users. Learning M-Pesa integration is crucial for building real-world applications in the East African market. Intasend provides a developer-friendly wrapper around the complex M-Pesa Daraja API, making it ideal for learning payment integration fundamentals.

### End Goal
Build a functional cafe ordering system where customers can:
- Browse menu items
- Add items to cart
- Checkout and pay via M-Pesa STK Push (Lipa na M-Pesa Online)
- Receive order confirmation after successful payment

### Real-World Applications
- E-commerce platforms (Jumia, Kilimall)
- Food delivery services (Uber Eats, Glovo)
- Utility bill payments
- Subscription services
- Ticket booking systems

---

## 🛠️ Technology Stack

### Backend
- **Flask 3.0.0** - Python web framework
- **Intasend Python SDK 1.3.0** - M-Pesa payment gateway
- **Flask-CORS** - Enable cross-origin requests from React frontend
- **python-dotenv** - Environment variable management

### Frontend
- **React 18+** - JavaScript UI library
- **Tailwind CSS 3+** - Utility-first CSS framework
- **Axios** - HTTP client for API requests
- **React Router** - Client-side routing

### Payment Gateway
- **Intasend API** - M-Pesa integration platform
- **M-Pesa STK Push** - Mobile payment prompt

---

## ✨ Features

### User Features
- 🛒 Browse cafe menu with prices and descriptions
- ➕ Add/remove items from shopping cart
- 🔢 Adjust item quantities in cart
- 💰 View real-time cart total
- 📱 Initiate M-Pesa payment via STK Push
- ✅ Receive payment confirmation
- 📋 View order details after payment

### Technical Features
- RESTful API architecture
- Secure API key management
- Payment webhook handling
- Error handling and validation
- Responsive mobile-first design
- Real-time cart updates

---

## 💻 System Requirements

### Prerequisites
- **Python**: 3.8 or higher
- **Node.js**: 16.0 or higher
- **npm**: 8.0 or higher
- **Git**: Latest version
- **Operating System**: Windows 10+, macOS 10.15+, or Linux
- **RAM**: Minimum 4GB
- **Code Editor**: VS Code (recommended) or any text editor
- **Browser**: Chrome, Firefox, or Safari (latest version)

### Required Accounts
- **Intasend Account** (free test account): https://intasend.com
- **GitHub Account**: For version control

---

## 📦 Installation & Setup

### Step 1: Clone the Repository
```bash
git clone https://github.com/YOUR-USERNAME/flask-mpesa-cafe.git
cd flask-mpesa-cafe
```

### Step 2: Backend Setup

#### 2.1 Create Virtual Environment
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

You should see `(venv)` appear in your terminal prompt.

#### 2.2 Install Backend Dependencies
```bash
pip install -r requirements.txt
```

**requirements.txt contents:**
```txt
Flask==3.0.0
Flask-CORS==4.0.0
python-dotenv==1.0.0
intasend-python==1.3.0
requests==2.31.0
```

#### 2.3 Verify Backend Installation
```bash
python -c "import flask; print(f'Flask version: {flask.__version__}')"
python -c "import intasend; print('Intasend SDK installed successfully')"
```

### Step 3: Frontend Setup

#### 3.1 Navigate to Frontend Directory
```bash
cd frontend
```

#### 3.2 Install Frontend Dependencies
```bash
npm install
```

This will install:
- React and React-DOM
- React Router
- Tailwind CSS
- Axios
- Other necessary packages

#### 3.3 Verify Frontend Installation
```bash
npm list react react-dom tailwindcss
```

---

## 🔐 Environment Configuration

### Step 1: Create Intasend Account

1. Go to **https://intasend.com**
2. Click **"Sign Up"** in the top right
3. Fill in your details and create account
4. Verify your email address
5. Log in to your dashboard

### Step 2: Get API Keys

1. In Intasend Dashboard, navigate to **Settings → API Keys**
2. You'll see two sets of keys:
   - **Test Keys** (for development)
   - **Live Keys** (for production - requires business verification)
3. Copy your **Test Publishable Key**
4. Copy your **Test Secret Key**

**Important**: Never share your secret keys or commit them to GitHub!

### Step 3: Configure Backend Environment

Create a `.env` file in the project root directory:

```bash
# In project root (flask-mpesa-cafe/)
touch .env  # macOS/Linux
# OR
type nul > .env  # Windows
```

Add the following to your `.env` file:

```env
# Intasend API Keys (Test Mode)
INTASEND_PUBLISHABLE_KEY=ISPubKey_test_xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
INTASEND_SECRET_KEY=ISSecretKey_test_xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

# Flask Configuration
SECRET_KEY=your-super-secret-flask-key-change-in-production
FLASK_ENV=development
FLASK_DEBUG=True

# API Configuration
API_BASE_URL=http://localhost:5000
FRONTEND_URL=http://localhost:3000
```

**To generate a secure Flask SECRET_KEY**, run:
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

### Step 4: Configure Frontend Environment

Create a `.env` file in the `frontend/` directory:

```bash
cd frontend
touch .env  # macOS/Linux
# OR
type nul > .env  # Windows
```

Add the following to `frontend/.env`:

```env
REACT_APP_API_URL=http://localhost:5000
REACT_APP_INTASEND_PUBLISHABLE_KEY=ISPubKey_test_xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

### Step 5: Verify .gitignore

Ensure your `.gitignore` includes:
```
# Environment variables
.env
frontend/.env

# Python
__pycache__/
*.py[cod]
venv/
*.so

# Node
node_modules/
frontend/node_modules/
frontend/build/

# IDE
.vscode/
.idea/
*.swp

# OS
.DS_Store
Thumbs.db
```

---

## 🚀 Running the Application

### Terminal 1: Start Backend Server

```bash
# Make sure you're in project root with venv activated
cd flask-mpesa-cafe
source venv/bin/activate  # or venv\Scripts\activate on Windows

# Run Flask server
python app.py
```

Expected output:
```
 * Serving Flask app 'app'
 * Debug mode: on
 * Running on http://127.0.0.1:5000
```

### Terminal 2: Start Frontend Development Server

Open a **new terminal window** and run:

```bash
# Navigate to frontend directory
cd flask-mpesa-cafe/frontend

# Start React development server
npm start
```

Expected output:
```
Compiled successfully!

You can now view cafe-frontend in the browser.

  Local:            http://localhost:3000
```

Your browser should automatically open to `http://localhost:3000`

### Testing the Application

1. **Backend Health Check**: Visit `http://localhost:5000/api/health`
   - Should return: `{"status": "ok", "message": "API is running"}`

2. **Frontend**: Visit `http://localhost:3000`
   - You should see the cafe menu page

3. **Test Workflow**:
   - Browse menu items
   - Add items to cart
   - Click "Checkout"
   - Enter phone number: `254722000000` (test number)
   - Click "Pay with M-Pesa"
   - Check console for payment status

---

## 🧪 Testing M-Pesa Payments

### Test Credentials (Sandbox Mode)

**Phone Number**: `254722000000`  
**PIN**: Any 4-digit number (e.g., `1234`)

### Payment Flow

1. **Initiate Payment**
   - User clicks "Pay with M-Pesa"
   - Frontend sends payment request to backend
   - Backend calls Intasend API

2. **STK Push**
   - M-Pesa prompt appears on test phone
   - User enters PIN on phone
   - Payment is processed

3. **Confirmation**
   - Backend receives webhook callback
   - Payment status updated
   - User sees confirmation page

### Testing Scenarios

#### Successful Payment
```bash
Phone: 254722000000
Amount: Any amount (e.g., 500)
Expected: Payment successful, order confirmed
```

#### Failed Payment
```bash
Phone: 254722000001 (invalid test number)
Expected: Payment fails with error message
```

#### Timeout
```bash
Phone: 254722000000
Action: Don't enter PIN for 60 seconds
Expected: Payment timeout error
```

### Checking Payment Status

1. **Intasend Dashboard**
   - Log in to https://intasend.com
   - Go to **Transactions**
   - View all test payments

2. **Application Logs**
   - Check Flask console for payment webhook logs
   - Check browser console for frontend logs

---

## 📡 API Documentation

### Base URL
```
http://localhost:5000/api
```

### Endpoints

#### 1. Health Check
```http
GET /api/health
```

**Response:**
```json
{
  "status": "ok",
  "message": "API is running"
}
```

#### 2. Get Menu Items
```http
GET /api/menu
```

**Response:**
```json
{
  "items": [
    {
      "id": 1,
      "name": "Espresso",
      "description": "Strong Italian coffee",
      "price": 200,
      "category": "coffee",
      "image": "espresso.jpg"
    }
  ]
}
```

#### 3. Initiate M-Pesa Payment
```http
POST /api/payment/initiate
Content-Type: application/json
```

**Request Body:**
```json
{
  "phone_number": "254722000000",
  "amount": 500,
  "order_items": [
    {
      "id": 1,
      "name": "Espresso",
      "quantity": 2,
      "price": 200
    }
  ]
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "STK Push sent successfully",
  "invoice_id": "INV-123456",
  "checkout_id": "CHK-789012"
}
```

**Error Response (400):**
```json
{
  "success": false,
  "error": "Invalid phone number format"
}
```

#### 4. Check Payment Status
```http
GET /api/payment/status/<invoice_id>
```

**Response:**
```json
{
  "success": true,
  "status": "COMPLETE",
  "amount": 500,
  "phone_number": "254722000000"
}
```

#### 5. Payment Webhook (Intasend Callback)
```http
POST /api/payment/webhook
Content-Type: application/json
```

**Intasend sends this automatically when payment completes**

---

## 🤖 AI Prompts Used

### Phase 1: Understanding M-Pesa & Intasend (Day 1)

#### Prompt 1: Conceptual Understanding
```
I want to integrate M-Pesa payments into a Flask application for a cafe ordering 
system. I've heard about Intasend as an easier alternative to the direct Safaricom 
Daraja API.

Can you explain:
1. What is Intasend and how does it simplify M-Pesa integration?
2. What is STK Push (Lipa na M-Pesa Online) and how does the payment flow work?
3. What data do I need from the customer to initiate a payment?
4. How do I know when a payment is successful?
5. What's the difference between test mode and live mode?

Please provide a high-level overview suitable for someone familiar with Flask but 
new to payment integrations.
```

**AI Response Summary:**  
Explained that Intasend is a payment aggregator that simplifies M-Pesa integration by handling authentication, retries, and webhook management. STK Push sends a payment prompt to the customer's phone. Need phone number and amount. Payment confirmation comes via webhooks. Test mode uses sandbox credentials.

**Evaluation:**  
✅ Excellent overview that clarified the entire payment flow  
✅ Helped me understand I don't need to deal with OAuth tokens like in Daraja API  
✅ Clear distinction between test and production environments

---

#### Prompt 2: Technical Requirements
```
I'm building a Flask backend with React frontend for a cafe app with M-Pesa 
payments via Intasend. 

What are the specific technical requirements I need?
- Python packages and versions
- Node.js packages for React
- Environment variables I need to set up
- Any specific Flask extensions (like CORS for API)
- Intasend SDK installation and setup

Provide the exact requirements.txt for Python and package.json dependencies for React.
```

**AI Response Summary:**  
Provided complete requirements.txt with Flask, Flask-CORS, intasend-python, python-dotenv. For React: axios for API calls, react-router-dom for routing, tailwindcss for styling. Explained need for CORS to allow React (port 3000) to call Flask API (port 5000).

**Evaluation:**  
✅ Very practical - gave exact package names and versions  
✅ Explained WHY each package is needed  
⚠️ Initial suggestion included unnecessary packages - refined in follow-up

---

#### Prompt 3: Environment Setup Best Practices
```
How should I securely store and manage API keys for Intasend in my Flask + React 
application?

Include:
1. Where to store keys (backend .env, frontend .env, or both?)
2. What keys should NEVER be exposed to the frontend
3. Example .env file structure for both backend and frontend
4. How to load environment variables in Flask using python-dotenv
5. How to access environment variables in React (process.env)
6. .gitignore configuration to prevent committing secrets

Be specific about which Intasend keys (Publishable vs Secret) go where.
```

**AI Response Summary:**  
Secret Key must ONLY be in backend .env - never expose to frontend. Publishable Key can be in frontend for client-side operations. Backend .env needs both keys. Use python-dotenv to load in Flask. React uses REACT_APP_ prefix. Always add .env to .gitignore.

**Evaluation:**  
✅ Critical security guidance that prevented me from exposing secret keys  
✅ Clear examples for both backend and frontend  
✅ Explained the difference between publishable and secret keys

---

### Phase 2: Backend Implementation (Day 2)

#### Prompt 4: Flask API Structure
```
Create a Flask application structure for a cafe ordering API with M-Pesa payment 
integration. 

The API should have these endpoints:
1. GET /api/menu - Return list of cafe items
2. POST /api/payment/initiate - Initiate M-Pesa STK Push
3. GET /api/payment/status/<invoice_id> - Check payment status
4. POST /api/payment/webhook - Handle Intasend payment callbacks
5. GET /api/health - Health check endpoint

Include:
- Proper Flask app initialization
- CORS configuration for React frontend
- Environment variable loading
- Error handling
- JSON response formatting
- Basic route structure with placeholder functions

Don't implement the payment logic yet, just the Flask skeleton.
```

**AI Response Summary:**  
Provided complete Flask app structure with blueprint organization, CORS setup allowing localhost:3000, python-dotenv configuration, error handlers for 404 and 500, and JSON response helpers. Included app.run() with debug mode.

**Evaluation:**  
✅ Clean, organized code structure  
✅ Proper CORS setup that actually worked with React  
✅ Good foundation to build payment logic on top  
⚠️ Had to adjust CORS to allow credentials for cookies

---

#### Prompt 5: Intasend SDK Integration
```
Show me how to integrate the intasend-python SDK into my Flask application for 
M-Pesa STK Push payments.

Requirements:
1. Initialize Intasend client with API keys from environment variables
2. Create a utility module (utils/payment.py) with payment functions
3. Implement initiate_mpesa_payment() function that:
   - Takes phone_number, amount, and order details
   - Validates phone number format (254XXXXXXXXX)
   - Calls Intasend STK Push API
   - Returns invoice_id and checkout_id
   - Handles errors (invalid phone, API failures, timeouts)
4. Implement check_payment_status() function to query payment status
5. Include proper error handling and logging

Provide complete working code with comments explaining each step.
```

**AI Response Summary:**  
Complete utils/payment.py module with IntaSend client initialization, phone validation regex, STK Push implementation using collection.charge() method, error handling with try-except blocks, and status checking function. Included docstrings and inline comments.

**Evaluation:**  
✅ Code worked immediately after adding my API keys  
✅ Phone validation prevented common errors  
✅ Good error messages for debugging  
⚠️ Initially used wrong method name - refined to correct charge() method

---

#### Prompt 6: Payment Webhook Handler
```
Implement a Flask webhook endpoint to receive payment confirmation callbacks from 
Intasend.

When Intasend confirms a payment, they send a POST request to my webhook URL with 
payment details.

The webhook handler should:
1. Receive POST data from Intasend
2. Verify the webhook authenticity (if possible)
3. Extract payment status, invoice_id, amount, phone_number
4. Update order status in application (for now, just log it)
5. Return 200 OK response to Intasend
6. Handle malformed webhooks gracefully

Include:
- Complete Flask route code
- Request data parsing
- Logging for debugging
- Error handling
- Example webhook payload from Intasend in comments

Security note: Explain how to verify webhooks are actually from Intasend.
```

**AI Response Summary:**  
Webhook route using @app.route with POST method, request.get_json() to parse payload, extraction of status/invoice_id/amount fields, logging of webhook data, 200 status return. Explained Intasend includes signature header for verification but not critical in test mode. Showed example payload structure.

**Evaluation:**  
✅ Webhook received and processed Intasend callbacks correctly  
✅ Logging helped me debug payment flow  
✅ Proper HTTP 200 response prevents Intasend retries  
⚠️ Didn't implement signature verification initially - added later

---

#### Prompt 7: Menu Data Structure
```
Create sample menu data for a cafe with at least 8 items across different categories 
(coffee, tea, pastries, snacks).

Each item should have:
- Unique ID
- Name
- Description
- Price (in Kenyan Shillings)
- Category
- Image filename (we'll add images later)

Format as a Python list of dictionaries that I can use in my Flask API /api/menu 
endpoint. Make the descriptions appealing and realistic for a Nairobi cafe.
```

**AI Response Summary:**  
Provided 10 menu items with realistic Kenyan cafe offerings: espresso (KES 200), cappuccino (KES 250), chai latte (KES 180), croissant (KES 150), samosa (KES 100), etc. Prices aligned with typical Nairobi cafe prices. Good variety across categories.

**Evaluation:**  
✅ Realistic menu that looks professional  
✅ Prices appropriate for Kenyan market  
✅ Good variety for testing cart functionality  
📝 Later adjusted some prices based on peer feedback

---

### Phase 3: Frontend Implementation (Day 2-3)

#### Prompt 8: React App Structure with Tailwind
```
Set up a React application with Tailwind CSS for the cafe ordering frontend.

Provide:
1. Complete package.json with all dependencies
2. tailwind.config.js configuration
3. Basic folder structure (components/, pages/, services/, utils/)
4. App.js with React Router setup for these routes:
   - / (Home/Menu page)
   - /cart (Shopping cart)
   - /checkout (Checkout page)
   - /success (Payment success)
   - /failed (Payment failed)
5. Basic Tailwind setup in index.css
6. .env configuration for API base URL

Don't implement components yet, just the structure and routing.
```

**AI Response Summary:**  
Complete package.json with react-router-dom v6, axios, tailwindcss, postcss, autoprefixer. Tailwind config with content paths. Folder structure with components, pages, services for API calls, utils for helpers. App.js with BrowserRouter and Routes setup. Tailwind directives in index.css.

**Evaluation:**  
✅ Structure made it easy to organize components  
✅ Tailwind worked perfectly after following setup  
✅ Routing worked smoothly with React Router v6  
⚠️ Had to add proxy in package.json for API calls initially

---

#### Prompt 9: Menu Component with Tailwind
```
Create a React component to display the cafe menu items with a modern, attractive 
design using Tailwind CSS.

Requirements:
1. Fetch menu items from /api/menu using axios
2. Display items in a responsive grid (1 column mobile, 2 tablet, 3 desktop)
3. Each item card should show:
   - Item image (placeholder for now)
   - Name
   - Description
   - Price (formatted as KES XXX)
   - "Add to Cart" button
4. Use Tailwind utility classes for:
   - Modern card design with shadows and rounded corners
   - Hover effects on cards and buttons
   - Responsive breakpoints
   - Loading state while fetching data
   - Error state if API fails
5. Include a shopping cart icon in header showing item count

Make it look professional and modern - think coffee shop aesthetic with warm colors.
```

**AI Response Summary:**  
Complete Menu.jsx component with useEffect to fetch data, useState for items/loading/error, responsive grid using grid-cols-1 md:grid-cols-2 lg:grid-cols-3, card styling with bg-white rounded-lg shadow-md hover:shadow-xl transition, warm color palette (amber, brown tones), formatted prices, disabled button states, loading spinner, error alerts.

**Evaluation:**  
✅ Beautiful design that impressed peers during testing  
✅ Responsive layout worked perfectly on mobile  
✅ Smooth animations and hover effects  
✅ Loading states improved UX  
📝 Later added category filters based on user feedback

---

#### Prompt 10: Shopping Cart Logic
```
Implement shopping cart functionality for the React cafe app using React Context API.

Create:
1. CartContext.js with:
   - Cart state (items array)
   - addToCart(item) function
   - removeFromCart(itemId) function  
   - updateQuantity(itemId, quantity) function
   - clearCart() function
   - getCartTotal() function
   - getCartCount() function

2. Cart component showing:
   - List of items with quantity controls
   - Remove item button
   - Subtotal per item
   - Total price
   - "Proceed to Checkout" button
   - Empty cart message

Use localStorage to persist cart between page refreshes.
Use Tailwind for styling - make it clean and easy to use.
```

**AI Response Summary:**  
CartContext with useContext and useReducer for state management, localStorage sync with useEffect, all CRUD operations for cart items, cart calculations. Cart.jsx component with quantity increment/decrement buttons, remove buttons with trash icon, price calculations, responsive layout, empty state with illustration suggestion.

**Evaluation:**  
✅ Cart persisted correctly between refreshes  
✅ All cart operations worked smoothly  
✅ Clean UI that users found intuitive  
⚠️ Had to handle edge case where user refreshes during checkout  
📝 Added quantity validation (max 10 items) after testing

---

#### Prompt 11: Checkout & M-Pesa Payment Form
```
Create a checkout component that collects phone number and initiates M-Pesa payment.

Requirements:
1. Display order summary (items, quantities, total)
2. Phone number input with:
   - Format validation (254XXXXXXXXX)
   - Clear error messages
   - Auto-formatting as user types
   - Kenyan flag icon
3. "Pay with M-Pesa" button that:
   - Shows loading state during payment
   - Disables during processing
   - Displays success/error messages
4. Call /api/payment/initiate endpoint with axios
5. Handle payment responses:
   - Success: redirect to /success with order details
   - Error: show error message (insufficient funds, timeout, invalid number)
6. Use Tailwind for professional payment form design

Include proper loading states and user feedback throughout the process.
```

**AI Response Summary:**  
Checkout.jsx with cart summary display, phone input with regex validation (^254\d{9}$), formatting function to add spaces, flag emoji, form submission handling, axios post to payment API, loading state with spinner, success redirect with react-router navigate(), error toast notifications, disabled button during processing. Safaricom green color scheme.

**Evaluation:**  
✅ Phone validation prevented user errors  
✅ Loading state showed payment was processing  
✅ Error messages were clear and helpful  
⚠️ Initially timeout was too short - increased to 60 seconds  
📝 Added "Cancel" option during payment processing

---

#### Prompt 12: Payment Success Page
```
Design a payment success page that displays after successful M-Pesa payment.

Include:
1. Success checkmark animation (use Tailwind for animation)
2. Order confirmation message
3. Payment details:
   - Order ID
   - Amount paid
   - Phone number (masked: 254XXX XXX XXX)
   - Payment method (M-Pesa)
   - Date & time
4. Order summary (items purchased)
5. "Track Order" button (links to tracking page - placeholder for now)
6. "Order More" button (back to menu)

Make it feel celebratory and reassuring. Use Tailwind animations and green success colors.
```

**AI Response Summary:**  
Success.jsx component with animated checkmark using animate-bounce and scale animations, success message with text-green-600, order details grid, items list recap, formatted date display, CTA buttons with hover effects, confetti animation suggestion using CSS, print receipt button option.

**Evaluation:**  
✅ Users felt confident payment succeeded  
✅ Animation added nice touch of polish  
✅ Clear next steps with CTA buttons  
📝 Added print receipt functionality after peer suggestion  
📝 Included social sharing buttons to share order

---

### Phase 4: Testing & Debugging (Day 3-4)

#### Prompt 13: Error Handling Scenarios
```
Help me implement comprehensive error handling for the M-Pesa payment flow.

List all possible error scenarios and how to handle each:

Backend errors:
- Invalid Intasend API keys
- Network timeout to Intasend API
- Invalid phone number format
- Insufficient funds in customer account
- Customer cancels STK Push
- Duplicate payment attempts
- Intasend API rate limiting

Frontend errors:
- Network error calling backend API
- Backend server down
- Invalid form input
- Cart empty at checkout
- Browser offline
- Session timeout

For each scenario, provide:
1. How to detect the error
2. Appropriate error message to show user
3. Code example of try-catch handling
4. Recovery action (retry, redirect, etc.)
```

**AI Response Summary:**  
Comprehensive error handling guide with specific HTTP status codes, error messages, and retry logic. Backend: try-except blocks around Intasend calls, specific error messages for different IntaSend exceptions, rate limit backoff strategy. Frontend: axios error interceptors, network error detection, user-friendly error messages, retry button components, offline detection using navigator.onLine.

**Evaluation:**  
✅ Caught errors I hadn't considered (rate limiting)  
✅ Error messages helped users understand what went wrong  
✅ Retry logic improved success rate  
📝 Added error logging to help with debugging  
📝 Implemented exponential backoff for retries

---

#### Prompt 14: Testing Strategy
```
Create a testing checklist for the cafe M-Pesa payment system.

Include test cases for:

1. Menu loading
   - API returns items correctly
   - Loading state displays
   - Error state if API fails

2. Cart functionality
   - Add item increases count
   - Remove item decreases count
   - Quantity updates correctly
   - Cart persists on refresh
   - Cart total calculates correctly

3. M-Pesa payment
   - Valid phone number accepts payment
   - Invalid phone shows error
   - Successful payment redirects correctly
   - Failed payment shows error message
   - Payment timeout handled
   - Webhook updates order status

4. Edge cases
   - Empty cart checkout blocked
   - Duplicate payments prevented
   - Browser back button during payment
   - Multiple browser tabs with same cart

For each test case, provide:
- Test steps
- Expected result
- How to verify success
- Test phone numbers for different scenarios
```

**AI Response Summary:**  
Complete testing checklist with 30+ test cases, step-by-step instructions, expected results, verification methods. Included Intasend test numbers for different scenarios (success, insufficient funds, timeout). Edge cases I hadn't thought of like concurrent tab handling. Suggested using browser dev tools to simulate network conditions.

**Evaluation:**  
✅ Systematic testing found several bugs  
✅ Edge cases prevented production issues  
✅ Test phone numbers made testing easy  
📝 Created spreadsheet to track test results  
📝 Peer testers used this checklist successfully

---

#### Prompt 15: Common M-Pesa Integration Issues
```
What are the most common problems developers face when integrating M-Pesa/Intasend, 
and how do I fix them?

Include:
1. STK Push not appearing on phone
2. Payment successful but webhook not received
3. "Invalid access token" errors
4. Timeout errors
5. Phone number format issues
6. CORS errors between React and Flask
7. Environment variables not loading
8. Payment stuck in "pending" status

For each issue:
- Root cause explanation
- Step-by-step debugging process
- Solution with code examples
- How to prevent it in future
```

**AI Response Summary:**  
Detailed troubleshooting guide with root causes and solutions. Key insights: STK Push issues usually phone number format or network. Webhook problems often due to localhost not being accessible by Intasend (need ngrok for local testing). Invalid token means API keys wrong or expired. Timeouts usually customer delay. CORS needs specific configuration. Environment variables need exact naming with REACT_APP_ prefix.

**Evaluation:**  
✅ Solved my webhook testing issue (needed ngrok)  
✅ Fixed CORS problems with proper configuration  
✅ Environment variable naming was tricky - this helped  
📝 Created troubleshooting section in docs from this  
📝 Saved hours of debugging time

---

#### Prompt 16: Code Optimization
```
Review my Flask payment integration code and suggest optimizations for:

1. Performance
   - Reduce API call latency
   - Cache menu data
   - Async payment processing

2. Security
   - Input validation
   - API key protection
   - Prevent payment replay attacks
   - SQL injection (if using database)

3. Code quality
   - Function organization
   - Error handling consistency
   - Code comments and documentation
   - Remove code duplication

4. User experience
   - Loading states
   - Error messages
   - Payment status updates
   - Mobile responsiveness

Provide specific code refactoring examples.
```

**AI Response Summary:**  
Multiple optimization suggestions: implement caching with Flask-Caching for menu, add request rate limiting with Flask-Limiter, use unique idempotency keys for payments, sanitize all user inputs, add request validation decorators, extract repeated code into helper functions, improve error messages to be user-friendly, add payment status polling, implement proper logging with Python logging module.

**Evaluation:**  
✅ Caching significantly improved menu load times  
✅ Rate limiting prevented abuse during testing  
✅ Idempotency keys prevented duplicate charges  
✅ Better error messages improved user experience  
📝 Implemented most suggestions except async (out of scope)

---

### Phase 5: Documentation & Deployment (Day 4-5)

#### Prompt 17: README Documentation
```
Help me write comprehensive README.md documentation for my Flask M-Pesa cafe project.

Include these sections:
1. Project overview with badges
2. Features list
3. Technology stack
4. System requirements
5. Detailed installation instructions (step-by-step)
6. Environment configuration with examples
7. Running the application
8. API documentation with endpoints
9. Testing guide
10. Troubleshooting common issues
11. Contributing guidelines
12. License

Make it clear enough that someone with Flask knowledge but no payment integration 
experience can set up and run the project. Use proper markdown formatting with 
code blocks, tables, and emoji for visual appeal.
```

**AI Response Summary:**  
Complete README template with all sections, markdown formatting, code blocks with syntax highlighting, tables for API documentation, emoji for visual hierarchy, clear step-by-step instructions, troubleshooting section, screenshots placeholders, links to resources. Professional tone suitable for portfolio.

**Evaluation:**  
✅ Comprehensive documentation impressed reviewers  
✅ Peer testers successfully set up project following README  
✅ Professional appearance for portfolio  
📝 Added screenshots after feedback  
📝 Created separate CONTRIBUTING.md file

---

#### Prompt 18: Code Comments & Docstrings
```
Generate proper Python docstrings and comments for my payment utility functions.

Functions to document:
1. initiate_mpesa_payment(phone, amount, order_details)
2. check_payment_status(invoice_id)
3. validate_phone_number(phone)
4. format_phone_number(phone)
5. handle_webhook_callback(payload)

For each function provide:
- Docstring with description
- Args with types and descriptions
- Returns with type and description  
- Raises with exception types
- Example usage in docstring
- Inline comments for complex logic

Follow Google style Python docstrings.
```

**AI Response Summary:**  
Professional docstrings with type hints, parameter descriptions, return value documentation, exception documentation, usage examples. Inline comments explaining regex patterns, API call parameters, error handling logic. Consistent formatting across all functions.

**Evaluation:**  
✅ Code became much more maintainable  
✅ Other developers could understand functions quickly  
✅ VSCode showed helpful hints with docstrings  
📝 Applied same standard to all Python files  
📝 Added type hints throughout codebase

---

#### Prompt 19: Deployment Considerations
```
I want to deploy my Flask M-Pesa cafe app to production. What do I need to know?

Cover:
1. Moving from Intasend test mode to live mode
   - Business verification requirements
   - Live API keys vs test keys
   - Testing in production

2. Deployment platforms
   - Heroku setup
   - Railway.app setup
   - PythonAnywhere
   - Pros/cons of each

3. Environment variables in production
   - How to set env vars on each platform
   - Securing secrets

4. Database for orders
   - Why I need a database now
   - PostgreSQL vs SQLite
   - Storing order history

5. Production best practices
   - Debug mode off
   - HTTPS required for webhooks
   - Rate limiting
   - Monitoring and logging
   - Backup strategy

6. Frontend deployment
   - Vercel for React
   - Netlify
   - Build process

Don't provide full deployment code, just guidance and checklist.
```

**AI Response Summary:**  
Comprehensive deployment guide: Intasend live mode requires registered business with KRA PIN. Heroku good for beginners but costs money, Railway.app has free tier, PythonAnywhere cheap but limited. Must use PostgreSQL in production (SQLite not reliable). Environment variables set differently on each platform. HTTPS essential for webhooks (Let's Encrypt free). Disable debug mode. Implement proper logging. Vercel best for React frontend. Must update CORS to allow production domain.

**Evaluation:**  
✅ Clear roadmap for production deployment  
✅ Understood business requirements for live M-Pesa  
✅ Knew exactly what to research further  
⚠️ Didn't deploy to production (test mode sufficient for capstone)  
📝 Documented deployment steps for future reference

---

#### Prompt 20: Final Code Review
```
Do a final code review of my Flask M-Pesa cafe project before submission.

Check for:
1. Security vulnerabilities
   - Exposed API keys
   - Unvalidated inputs
   - CORS misconfigurations

2. Code quality
   - Unused imports
   - Dead code
   - Inconsistent naming
   - Missing error handling

3. Documentation
   - Missing docstrings
   - Outdated comments
   - Unclear variable names

4. Testing
   - Untested edge cases
   - Missing error scenarios

5. User experience
   - Confusing error messages
   - Missing loading states
   - Poor mobile experience

Provide a prioritized list of issues to fix before submission.
```

**AI Response Summary:**  
Found 12 issues ranked by priority: (High) One console.log with API key in frontend - REMOVE, (High) CORS allows all origins - restrict to specific domain, (Medium) Missing try-catch in one API call, (Medium) Phone validation allows invalid length, (Low) Unused import statements, (Low) Inconsistent button colors, (Low) Missing alt tags on images. Provided specific line numbers and fix suggestions for each.

**Evaluation:**  
✅ Caught security issue before submission!  
✅ Fixed all high-priority issues immediately  
✅ Improved code quality significantly  
✅ Project ready for professional review  
📝 Created pre-submission checklist from this

---

## 🐛 Common Issues & Solutions

### Issue 1: STK Push Not Appearing on Phone

**Symptoms:**
- Payment initiated but no M-Pesa prompt on phone
- Backend logs show success but customer sees nothing

**Root Cause:**
- Phone number format incorrect (must be 254XXXXXXXXX)
- Phone not registered for M-Pesa
- Network connectivity issues
- Using test number incorrectly

**Solution:**
```python
# Ensure phone number validation
def validate_phone_number(phone):
    # Remove spaces, hyphens, plus signs
    phone = phone.replace(' ', '').replace('-', '').replace('+', '')
    
    # Check format: must start with 254 and have 12 digits total
    if not phone.startswith('254'):
        return False, "Phone must start with 254"
    
    if len(phone) != 12:
        return False, "Phone must be 12 digits (254XXXXXXXXX)"
    
    if not phone.isdigit():
        return False, "Phone must contain only numbers"
    
    return True, phone
```

**Prevention:**
- Always validate phone format before sending to API
- Show format example to users (254722123456)
- Use input masking in frontend
- Test with known M-Pesa registered numbers

---

### Issue 2: Webhook Not Received (Localhost Testing)

**Symptoms:**
- Payment successful in Intasend dashboard
- Backend webhook route never called
- Payment status stuck in "pending"

**Root Cause:**
- Intasend cannot reach localhost URLs
- Webhook URL not configured in Intasend dashboard
- Firewall blocking incoming requests

**Solution:**
```bash
# Use ngrok to expose localhost to internet
# 1. Install ngrok: https://ngrok.com/download
# 2. Run ngrok
ngrok http 5000

# 3. Copy the HTTPS URL (e.g., https://abc123.ngrok.io)
# 4. Set as webhook URL in Intasend dashboard:
#    https://abc123.ngrok.io/api/payment/webhook

# 5. Restart Flask with this in .env:
PUBLIC_URL=https://abc123.ngrok.io
```

Update payment initiation to use public URL:
```python
payment_data = {
    'phone_number': phone,
    'amount': amount,
    'webhook_url': f"{os.getenv('PUBLIC_URL')}/api/payment/webhook"
}
```

**Prevention:**
- Always use ngrok for local development webhook testing
- In production, use actual domain with HTTPS
- Monitor Intasend dashboard for webhook delivery status

---

### Issue 3: CORS Errors (React Can't Call Flask API)

**Symptoms:**
- Browser console shows: "No 'Access-Control-Allow-Origin' header"
- API calls fail from React frontend
- Backend API works fine in Postman

**Root Cause:**
- Flask CORS not configured
- CORS allowing wrong origin
- Preflight OPTIONS requests not handled

**Solution:**
```python
# In app.py
from flask_cors import CORS

app = Flask(__name__)

# Configure CORS properly
CORS(app, resources={
    r"/api/*": {
        "origins": ["http://localhost:3000"],  # React dev server
        "methods": ["GET", "POST", "OPTIONS"],
        "allow_headers": ["Content-Type", "Authorization"],
        "supports_credentials": True
    }
})

# For production, update to:
# "origins": ["https://yourcafe.com", "https://www.yourcafe.com"]
```

**Prevention:**
- Set up CORS from the start
- Test API calls from frontend early
- Use specific origins, not wildcard "*"
- Update origins when deploying

---

### Issue 4: Environment Variables Not Loading

**Symptoms:**
- KeyError: 'INTASEND_SECRET_KEY'
- App crashes on startup
- API calls fail with authentication errors

**Root Cause:**
- .env file not in correct location
- Typo in environment variable name
- python-dotenv not loading .env file
- Wrong variable name in code vs .env

**Solution:**
```python
# 1. Verify .env file location (project root)
# 2. Check .env contents:
INTASEND_SECRET_KEY=ISSecretKey_test_xxxxx  # No quotes, no spaces

# 3. Load in Flask app:
from dotenv import load_dotenv
import os

# Load .env file BEFORE accessing variables
load_dotenv()

# 4. Access with error handling:
SECRET_KEY = os.getenv('INTASEND_SECRET_KEY')
if not SECRET_KEY:
    raise ValueError("INTASEND_SECRET_KEY not found in environment variables")

# 5. For React, variables MUST start with REACT_APP_:
REACT_APP_API_URL=http://localhost:5000  # Correct
API_URL=http://localhost:5000            # WRONG - won't work!
```

**Prevention:**
- Use environment variable checklist on startup
- Add .env.example file with dummy values
- Document all required environment variables
- Validate all env vars are present on app start

---

### Issue 5: Payment Timeout

**Symptoms:**
- STK Push appears on phone
- Customer enters PIN
- Payment times out before processing

**Root Cause:**
- Intasend timeout set too low
- Customer takes too long to enter PIN
- Network latency issues

**Solution:**
```python
# Increase timeout when initiating payment
payment_data = {
    'phone_number': phone,
    'amount': amount,
    'timeout': 60  # Give customer 60 seconds (default is 30)
}

# In frontend, handle timeout gracefully:
try {
    const response = await axios.post('/api/payment/initiate', data, {
        timeout: 65000  // 65 seconds (more than backend timeout)
    });
} catch (error) {
    if (error.code === 'ECONNABORTED') {
        // Timeout error
        setErrorMessage(
            'Payment timed out. Please try again and enter your PIN quickly.'
        );
    }
}
```

**Prevention:**
- Set reasonable timeout (60 seconds)
- Show timer to customer during payment
- Add "Cancel" option during payment
- Implement payment status checking after timeout

---

### Issue 6: Duplicate Payments

**Symptoms:**
- Customer charged twice for same order
- Multiple payment records in database
- Customer clicks "Pay" button multiple times

**Root Cause:**
- No idempotency key implementation
- Button not disabled during payment
- No duplicate check before processing

**Solution:**
```python
import uuid

# Generate unique idempotency key per order
idempotency_key = str(uuid.uuid4())

# Store in session or database
session['payment_idempotency_key'] = idempotency_key

# Include in payment request
payment_data = {
    'phone_number': phone,
    'amount': amount,
    'idempotency_key': idempotency_key
}

# Check for duplicate before processing:
@app.route('/api/payment/initiate', methods=['POST'])
def initiate_payment():
    data = request.json
    
    # Check if this idempotency key was already used
    existing = check_payment_by_idempotency(data.get('idempotency_key'))
    if existing:
        return jsonify({
            'success': True,
            'message': 'Payment already processed',
            'invoice_id': existing['invoice_id']
        })
    
    # Process new payment...
```

Frontend button disabling:
```javascript
const [isProcessing, setIsProcessing] = useState(false);

const handlePayment = async () => {
    setIsProcessing(true);  // Disable button
    try {
        await processPayment();
    } finally {
        setIsProcessing(false);  // Re-enable after completion
    }
};

<button 
    disabled={isProcessing}
    className={isProcessing ? 'opacity-50 cursor-not-allowed' : ''}
>
    {isProcessing ? 'Processing...' : 'Pay with M-Pesa'}
</button>
```

**Prevention:**
- Always use idempotency keys
- Disable payment button during processing
- Show clear loading state
- Implement duplicate detection

---

### Issue 7: Invalid Amount Error

**Symptoms:**
- Payment fails with "Invalid amount"
- Amount looks correct in frontend
- Backend logs show wrong amount format

**Root Cause:**
- Amount sent as string instead of number
- Decimal places causing issues
- Currency conversion errors

**Solution:**
```python
# Backend validation:
def validate_amount(amount):
    try:
        amount = float(amount)
    except (ValueError, TypeError):
        return False, "Amount must be a number"
    
    if amount <= 0:
        return False, "Amount must be greater than 0"
    
    if amount > 150000:  # M-Pesa transaction limit
        return False, "Amount exceeds M-Pesa limit (KES 150,000)"
    
    # Intasend expects amount as integer (no decimals)
    amount = int(amount)
    
    return True, amount

# Frontend formatting:
const formatAmount = (amount) => {
    // Ensure it's a number
    return Math.round(parseFloat(amount));
};

const total = formatAmount(cartTotal);
```

**Prevention:**
- Validate and format amount on both frontend and backend
- Use integers for currency (no decimals)
- Check M-Pesa transaction limits
- Test with various amount values

---

### Issue 8: React Build Fails

**Symptoms:**
- `npm run build` fails with errors
- Warnings about unused variables
- Tailwind classes not included in build

**Root Cause:**
- Unused imports triggering errors in production build
- Missing dependencies
- Tailwind purge removing used classes

**Solution:**
```bash
# Fix unused imports/variables
# Remove or comment out unused imports
# Or disable error for build:
# In package.json:
"scripts": {
    "build": "CI=false npm run build"  # Treats warnings as warnings, not errors
}

# Tailwind purge issues:
# In tailwind.config.js, ensure all files are included:
module.exports = {
    content: [
        "./src/**/*.{js,jsx,ts,tsx}",  # All React files
        "./public/index.html"
    ],
    // Use safelist for dynamic classes:
    safelist: [
        'bg-green-500',
        'text-red-600',
        // Add any dynamically generated classes
    ]
}

# Reinstall dependencies if build still fails:
rm -rf node_modules package-lock.json
npm install
npm run build
```

**Prevention:**
- Use linter to catch unused imports early
- Test build process before deployment
- Document all dynamic Tailwind classes
- Keep dependencies updated

---

## 💭 Learning Reflections

### What Worked Well

**1. Using Intasend Instead of Direct Daraja API**
- Dramatically reduced integration complexity
- Excellent documentation and examples
- Test mode made development easy
- Saved approximately 2-3 days of development time

**2. AI-Assisted Development**
- Accelerated learning curve for new concepts
- Provided starting points for complex implementations
- Helped debug issues quickly
- Generated boilerplate code efficiently

**3. React + Flask Separation**
- Clean separation of concerns
- Easy to test each layer independently
- Could deploy frontend and backend separately
- Better scalability

**4. Comprehensive Error Handling**
- Prevented many production issues
- Improved user experience significantly
- Made debugging much easier
- Built user confidence in the system

### Challenges Faced

**1. Webhook Testing on Localhost**
- Issue: Intasend couldn't reach localhost
- Solution: Used ngrok to expose local server
- Learning: Always plan for webhook testing early
- Time Lost: 3 hours debugging

**2. Phone Number Format Validation**
- Issue: Multiple valid formats caused confusion (254, +254, 0)
- Solution: Standardized to 254XXXXXXXXX format
- Learning: Validate and format inputs on both ends
- Time Lost: 2 hours

**3. CORS Configuration**
- Issue: React couldn't call Flask API initially
- Solution: Proper Flask-CORS setup with specific origins
- Learning: Set up CORS from project start
- Time Lost: 1 hour

**4. Async Payment Processing Understanding**
- Issue: Expected immediate payment confirmation
- Solution: Learned to implement webhook callbacks
- Learning: Payment processing is inherently asynchronous
- Time Lost: 4 hours reading documentation

### Key Takeaways

**Technical Skills Gained:**
- ✅ RESTful API design and implementation
- ✅ Payment gateway integration (M-Pesa/Intasend)
- ✅ React state management with Context API
- ✅ Webhook implementation and testing
- ✅ Environment variable management
- ✅ CORS configuration
- ✅ Error handling best practices

**Soft Skills Developed:**
- ✅ Problem-solving with incomplete documentation
- ✅ Effective use of AI as learning tool
- ✅ Breaking complex problems into smaller tasks
- ✅ Time management under deadlines
- ✅ Technical documentation writing

**AI Prompt Engineering Lessons:**
1. **Be Specific**: Vague prompts get vague answers
2. **Iterate**: First response rarely perfect - refine and ask follow-ups
3. **Context Matters**: Provide relevant context (your stack, constraints, goals)
4. **Verify Everything**: AI can be confidently wrong - test all suggestions
5. **Learn, Don't Copy**: Understand the code AI generates, don't blindly copy

**What I Would Do Differently:**
- Start with webhook testing setup earlier (ngrok from day 1)
- Implement comprehensive error handling from the start, not as afterthought
- Create test checklist before building features
- Document API endpoints as I build them, not at the end
- Test on mobile devices earlier (found several UX issues late)

### Most Valuable AI Prompts

The prompts that provided the most value were:
1. **Conceptual Understanding** (Prompt 1) - Gave me solid foundation
2. **Error Scenarios** (Prompt 13) - Prevented many issues
3. **Testing Strategy** (Prompt 14) - Systematic testing found all bugs
4. **Troubleshooting Guide** (Prompt 15) - Saved hours of debugging

The least helpful prompts were overly generic ones without specific context about my stack or constraints.

---

## 🚀 Future Enhancements

### Phase 1: Order Tracking (Next Sprint)
- [ ] Real-time order status updates (Preparing → Ready → Out for Delivery)
- [ ] SMS notifications via Africa's Talking API
- [ ] Order history page for customers
- [ ] Admin dashboard to manage orders

### Phase 2: Delivery Tracking
- [ ] Google Maps integration for live delivery tracking
- [ ] Delivery driver mobile app
- [ ] Estimated delivery time calculation
- [ ] Route optimization

### Phase 3: Enhanced Features
- [ ] User authentication and profiles
- [ ] Save favorite orders
- [ ] Loyalty points system
- [ ] Promo codes and discounts
- [ ] Multiple payment methods (Card, PayPal)
- [ ] Order scheduling (pre-order for later)

### Phase 4: Business Features
- [ ] Inventory management
- [ ] Sales analytics dashboard
- [ ] Customer feedback and ratings
- [ ] Email receipts
- [ ] Print kitchen orders
- [ ] Multi-location support

---

## 📚 Resources

### Official Documentation
- [Intasend API Docs](https://developers.intasend.com/) - Primary payment integration guide
- [Flask Documentation](https://flask.palletsprojects.com/) - Flask framework reference
- [React Documentation](https://react.dev/) - React library guide
- [Tailwind CSS](https://tailwindcss.com/docs) - Utility-first CSS framework
- [M-Pesa Daraja API](https://developer.safaricom.co.ke/) - Official Safaricom API (alternative)

### Tutorials & Guides
- [Intasend Python Integration Guide](https://developers.intasend.com/docs/python-integration)
- [Flask REST API Tutorial](https://flask-restful.readthedocs.io/)
- [React + Flask Full Stack Guide](https://blog.miguelgrinberg.com/post/how-to-create-a-react--flask-project)
- [Tailwind with React Setup](https://tailwindcss.com/docs/guides/create-react-app)

### Payment Integration Resources
- [Understanding M-Pesa STK Push](https://developer.safaricom.co.ke/docs#lipa-na-m-pesa-online-query)
- [Webhook Best Practices](https://developers.intasend.com/docs/webhooks)
- [Payment Security Guide](https://stripe.com/docs/security/guide)
- [PCI Compliance Basics](https://www.pcisecuritystandards.org/)

### Tools Used
- [ngrok](https://ngrok.com/) - Localhost tunneling for webhook testing
- [Postman](https://www.postman.com/) - API testing
- [VS Code](https://code.visualstudio.com/) - Code editor
- [GitHub](https://github.com/) - Version control
- [Intasend Dashboard](https://intasend.com/dashboard) - Payment monitoring

### Community & Support
- [Intasend Developers Slack](https://intasend.com/slack) - Direct support from Intasend team
- [Flask Discord](https://discord.com/invite/pallets) - Flask community help
- [React Community](https://react.dev/community) - React support channels
- [Stack Overflow](https://stackoverflow.com/questions/tagged/m-pesa) - M-Pesa tagged questions

---

## 👨‍💻 Author

**Gloria Andonya**  
Moringa School - AI Capstone Project  
December 2024

**Contact:**
- Email: gloria.andonya@student.moringaschool.com
- GitHub: [@your-github-username](https://github.com/your-github-username)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/your-profile)

---

## 🙏 Acknowledgments

- **Moringa School** for the comprehensive AI capstone project framework and learning opportunity
- **Intasend** for providing an accessible M-Pesa integration platform with excellent documentation
- **Anthropic's Claude** for AI assistance in accelerating the learning process and problem-solving
- **Peer Reviewers** for testing the application and providing valuable feedback
- **Stack Overflow Community** for answers to specific technical challenges
- **Open Source Contributors** for the libraries and frameworks that made this project possible

---

## 📝 Project Status

**Current Status**: ✅ Completed (Capstone Submission)  
**Last Updated**: December 7, 2024  
**Version**: 1.0.0

**Test Mode**: This project currently runs in Intasend test/sandbox mode. For production deployment with real M-Pesa transactions, business verification and live API keys are required.

---

## 📄 License

This project was created for educational purposes as part of the Moringa School AI Capstone Project curriculum. Feel free to use this code for learning purposes with proper attribution.

---

**⭐ If this project helped you learn payment integration, please star the repository!**

**🐛 Found a bug? Open an issue!**

**💡 Have suggestions? Pull requests welcome!**