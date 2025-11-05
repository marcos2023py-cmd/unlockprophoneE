# UnlockPhone X - Telegram Order Management System

## Overview

UnlockPhone X is a web-based e-commerce application for selling phone unlocking software licenses. The system features a multi-step checkout process (product page → shipping form → payment form) and integrates with Telegram to send order notifications. The application uses a Flask backend to handle order processing and static file serving, with a vanilla JavaScript frontend for the user interface.

## Recent Changes

**November 5, 2025**
- Implemented Telegram integration for order notifications
- Added Flask backend with `/send-to-telegram` endpoint
- Enhanced security with comprehensive request validation
- Added type checking for all incoming JSON payloads
- Ensured only shipping data (not payment card data) is sent to Telegram

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Single Page Application (SPA) Design**
- The application uses vanilla JavaScript to implement a page-switching mechanism without actual navigation
- Three main views: product display, shipping information form, and payment processing
- Chosen for simplicity and lightweight deployment without framework overhead
- Pros: Fast loading, no build process required, minimal dependencies
- Cons: Limited scalability for complex features, manual DOM manipulation

**Client-Side Form Handling**
- Progressive data collection across multiple steps
- Form validation occurs before transitioning to next step
- Data stored in JavaScript objects (`shippingData`, `paymentData`) during checkout flow
- Rationale: Improves user experience with immediate feedback and maintains state during multi-step process

**CSS-Only Animations**
- Page transitions and UI effects handled entirely with CSS animations
- No animation libraries required
- Chosen to maintain lightweight footprint and improve performance

### Backend Architecture

**Flask Microframework**
- Minimal Python web server handling both API endpoints and static file serving
- Single-file application structure (`app.py`)
- Chosen for rapid development and simplicity given the limited scope of backend requirements
- Alternatives considered: Express.js (rejected due to team Python familiarity), Django (too heavy for this use case)

**Static File Serving**
- Flask serves HTML, CSS, and JavaScript files directly from root directory
- Routes configured to handle both root path and arbitrary static assets
- Rationale: Eliminates need for separate web server in development, simplifies deployment
- Cons: Not optimal for production scale, but suitable for expected traffic volume

**RESTful API Endpoint**
- Single POST endpoint `/send-to-telegram` for order submission
- Accepts JSON payload containing shipping and order details
- Returns JSON responses with success/failure status
- Designed for simplicity and clear separation of concerns

### Authentication & Authorization

**Environment-Based Configuration**
- Telegram credentials stored in environment variables (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`)
- No user authentication required (public-facing checkout flow)
- Backend validates presence of credentials before processing requests
- Rationale: Security through environment isolation, prevents credential exposure in code

**Request Validation**
- Server-side validation of incoming JSON payload structure
- Checks for required shipping data fields
- Returns appropriate HTTP status codes (400, 500) for errors
- Chosen to prevent malformed data from reaching external services

### Data Flow

**Order Processing Pipeline**
1. User completes multi-step checkout form in frontend
2. JavaScript collects and validates data client-side
3. Data submitted to Flask backend via POST request
4. Backend formats order details into Telegram message
5. Message sent to configured Telegram chat via Bot API
6. Success/failure response returned to frontend

**No Persistent Storage**
- Application does not store order data in database
- All order information forwarded directly to Telegram
- Rationale: Reduces complexity, relies on Telegram as notification and record-keeping system
- Tradeoff: No built-in order history or analytics capabilities

## External Dependencies

### Telegram Bot API
- **Purpose**: Order notification delivery system
- **Integration Method**: HTTP POST requests to Telegram Bot API
- **Required Credentials**: Bot token and chat ID (environment variables)
- **Message Format**: Markdown-formatted text with order and shipping details
- **Rationale**: Provides instant notifications, familiar interface for order management, no additional database required

### Python Libraries

**Flask** (Web Framework)
- Handles HTTP routing and request/response management
- Serves static files and API endpoints
- Lightweight and suitable for small-scale applications

**flask-cors** (CORS Middleware)
- Enables Cross-Origin Resource Sharing
- Allows frontend to make API calls during development
- Required for local development when frontend and backend on different ports

**requests** (HTTP Client)
- Makes HTTP requests to Telegram Bot API
- Standard Python library for external API communication
- Provides reliable error handling and response parsing

### Frontend Dependencies

**No External Libraries**
- Pure HTML5, CSS3, and vanilla JavaScript
- No npm packages or bundlers required
- Chosen to minimize complexity and deployment requirements
- Suitable given the limited interactive features needed

### Deployment Environment

**Replit Platform**
- Application designed to run on Replit infrastructure
- Environment variables managed through Replit secrets
- Static file serving and Flask application run from same process
- `main.py` exists as entry point placeholder (actual app runs from `app.py`)