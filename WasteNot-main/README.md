                                                WasteNot-Let's Share

### Introduction ###
WasteNot is a website for redistribution of leftover food , intended to help those who are in grave danger of food scarcity. It acts as a bridge between those who have excess and those who need it the most...

### Background and Problem Statement ###
While working with the NGO "kar bhala so ho bhala", I observed that many organisations and volunteer groups, actively participate in food redistribution. However, most of them rely on WhatsApp groups or personal contacts to coordinate donations. This often leads to delays, miscommunication, and missed opportunities to save food from going to waste.

To solve this, I developed a centralized web platform where donors can register and list surplus food, and redistribution groups can easily view available donations and arrange collection directly from the donor. This improves coordination, speeds up the process, and helps ensure that surplus food reaches those in need on time.

### Features ###
Donor Registration
Claimer Registration
Food listing along with expiry date, Quantity, Availability address
City wise filtration of available food
History of Donated food
History of Claimed food

### Tech Stack ###
Frontend Technologies
    HTML5 - For structure and content
    CSS3 - For styling and responsive design
    Vanilla JavaScript - For client-side interactivity and DOM manipulation

Backend Technologies
    Node.js - JavaScript runtime environment
    Express.js - Web application framework for Node.js

Database
    MySQL as the primary database
    Custom database schema for food donations, users, and claims
    SQL-based queries and operations

### Setup ###
1. Install dependencies: `npm install`
2. Configure MySQL in `backend/db.js`
3. Run backend: `node backend/server.js`
4. Open `frontend/index.html` in your browser 

### Core System Workflow ###
1. User Registration and authentication flow
    User Registration → Account Creation → JWT Token Generation
     ↓
    User Login → Credential Validation → Session Management → Access Control

2. Food donation workflow
    Donor Login → Food Listing Form → Validation → Database Storage → Confirmation
     ↓
    Food becomes available for claiming by other users

3. Food claiming workflow
    User Browse Available Food → Select Food → Claim Request → Validation → Claim Confirmation
     ↓
    Food marked as claimed

4. History and Tracking Workflow
    User Dashboard → View Donation History → View Claim History → Track Status
     ↓
    Complete audit trail of all food transactions

5. 🔐 Security & Middleware Flow
    Request → CORS Check → Body Parser → Route Handler → Auth Middleware → Database Query
        ↓
    Response → JWT Validation → User Context → Protected Resource Access

6.  📊 Database Transaction Flow
    User Action → API Request → Database Transaction → Commit/Rollback → Response
     ↓
    Data Consistency maintained across all operations

7.  Frontend-Backend Integration Flow
    HTML Pages → Express Endpoints → Database Operations
     ↓
    Real-time updates → Responsive UI → User Experience


                                                 Thanks for reading