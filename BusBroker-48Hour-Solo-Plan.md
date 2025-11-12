# BusBroker 48-Hour Solo Developer Plan

## 🎯 What You'll Build in 48 Hours

A super simple web app where:
1. **Customers** can fill a form and get instant price quotes
2. **You** can see all requests in a basic admin page

That's it! No complex features, no fancy authentication, no payment systems.

## 🛠️ Tech Stack (Keep It Simple!)

- **Frontend**: Plain React (Create React App)
- **Backend**: Node.js with Express (no complex frameworks)
- **Database**: SQLite (no setup required!)
- **Styling**: Plain CSS or Bootstrap

## 📅 Hour-by-Hour Plan

### Day 1: Backend + Database (Hours 1-24)

#### Hours 1-4: Setup & Database
```bash
# Create project
mkdir busbroker && cd busbroker
mkdir backend frontend

# Backend setup
cd backend
npm init -y
npm install express cors sqlite3 body-parser
npm install -D nodemon

# Create basic structure
touch server.js database.js
```

**server.js** (Start with this):
```javascript
const express = require('express');
const cors = require('cors');
const bodyParser = require('body-parser');
const db = require('./database');

const app = express();
app.use(cors());
app.use(bodyParser.json());

// Test endpoint
app.get('/api/test', (req, res) => {
  res.json({ message: 'API working!' });
});

// Start server
const PORT = 3001;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

**database.js** (Super simple SQLite):
```javascript
const sqlite3 = require('sqlite3').verbose();
const db = new sqlite3.Database('./busbroker.db');

// Create tables
db.serialize(() => {
  // Quotes table
  db.run(`CREATE TABLE IF NOT EXISTS quotes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    customer_name TEXT,
    customer_email TEXT,
    customer_phone TEXT,
    origin TEXT,
    destination TEXT,
    start_date TEXT,
    passenger_count INTEGER,
    transport_type TEXT,
    basic_price REAL,
    premium_price REAL,
    luxury_price REAL,
    status TEXT DEFAULT 'NEW',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
  )`);
});

module.exports = db;
```

#### Hours 5-8: API Endpoints

Add these endpoints to **server.js**:

```javascript
// Calculate price (super simple formula)
app.post('/api/calculate-price', (req, res) => {
  const { origin, destination, passengerCount, transportType } = req.body;

  // Simple pricing logic
  let basePrice = 100; // Base €100

  // Add €50 for each 100km (fake distance)
  const fakeDistance = Math.random() * 500 + 100;
  basePrice += (fakeDistance / 100) * 50;

  // Vehicle type multiplier
  if (transportType === 'bus') basePrice *= 1.5;
  if (transportType === 'van') basePrice *= 1.0;
  if (transportType === 'minibus') basePrice *= 1.2;

  // Passenger multiplier
  basePrice += passengerCount * 5;

  res.json({
    basic: Math.round(basePrice),
    premium: Math.round(basePrice * 1.3),
    luxury: Math.round(basePrice * 1.6)
  });
});

// Submit quote request
app.post('/api/quotes', (req, res) => {
  const {
    customerName,
    customerEmail,
    customerPhone,
    origin,
    destination,
    startDate,
    passengerCount,
    transportType,
    basicPrice,
    premiumPrice,
    luxuryPrice
  } = req.body;

  const sql = `INSERT INTO quotes
    (customer_name, customer_email, customer_phone, origin, destination,
     start_date, passenger_count, transport_type, basic_price, premium_price, luxury_price)
    VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)`;

  db.run(sql, [
    customerName, customerEmail, customerPhone, origin, destination,
    startDate, passengerCount, transportType, basicPrice, premiumPrice, luxuryPrice
  ], function(err) {
    if (err) {
      res.status(500).json({ error: err.message });
      return;
    }
    res.json({ id: this.lastID, message: 'Quote created successfully!' });
  });
});

// Get all quotes (for admin)
app.get('/api/quotes', (req, res) => {
  db.all("SELECT * FROM quotes ORDER BY created_at DESC", [], (err, rows) => {
    if (err) {
      res.status(500).json({ error: err.message });
      return;
    }
    res.json(rows);
  });
});

// Update quote status
app.put('/api/quotes/:id/status', (req, res) => {
  const { status } = req.body;
  db.run(
    "UPDATE quotes SET status = ? WHERE id = ?",
    [status, req.params.id],
    function(err) {
      if (err) {
        res.status(500).json({ error: err.message });
        return;
      }
      res.json({ message: 'Status updated!' });
    }
  );
});
```

#### Hours 9-12: Test Your Backend

Create **package.json** scripts:
```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  }
}
```

Test with Postman or curl:
```bash
# Test calculate price
curl -X POST http://localhost:3001/api/calculate-price \
  -H "Content-Type: application/json" \
  -d '{"origin":"Lisboa","destination":"Porto","passengerCount":20,"transportType":"bus"}'
```

### Day 1 Evening: Basic Frontend (Hours 13-24)

#### Hours 13-16: React Setup

```bash
cd ../frontend
npx create-react-app .
npm install axios
npm install bootstrap
```

Add to **src/index.js**:
```javascript
import 'bootstrap/dist/css/bootstrap.min.css';
```

#### Hours 17-20: Customer Form

Create **src/QuoteForm.js**:
```jsx
import React, { useState } from 'react';
import axios from 'axios';

const API_URL = 'http://localhost:3001/api';

function QuoteForm() {
  const [step, setStep] = useState(1);
  const [formData, setFormData] = useState({
    origin: '',
    destination: '',
    startDate: '',
    passengerCount: '',
    transportType: 'bus',
    customerName: '',
    customerEmail: '',
    customerPhone: '',
  });
  const [prices, setPrices] = useState(null);
  const [loading, setLoading] = useState(false);

  const handleInputChange = (e) => {
    setFormData({
      ...formData,
      [e.target.name]: e.target.value
    });
  };

  const calculatePrice = async () => {
    setLoading(true);
    try {
      const response = await axios.post(`${API_URL}/calculate-price`, {
        origin: formData.origin,
        destination: formData.destination,
        passengerCount: formData.passengerCount,
        transportType: formData.transportType
      });
      setPrices(response.data);
      setStep(2);
    } catch (error) {
      alert('Error calculating price!');
    }
    setLoading(false);
  };

  const submitQuote = async (selectedTier) => {
    setLoading(true);
    try {
      await axios.post(`${API_URL}/quotes`, {
        ...formData,
        basicPrice: prices.basic,
        premiumPrice: prices.premium,
        luxuryPrice: prices.luxury
      });
      alert('Quote requested successfully! We will contact you soon.');
      // Reset form
      setFormData({
        origin: '',
        destination: '',
        startDate: '',
        passengerCount: '',
        transportType: 'bus',
        customerName: '',
        customerEmail: '',
        customerPhone: '',
      });
      setPrices(null);
      setStep(1);
    } catch (error) {
      alert('Error submitting quote!');
    }
    setLoading(false);
  };

  return (
    <div className="container mt-5">
      <h1>Get Your Transport Quote</h1>

      {step === 1 && (
        <div className="card">
          <div className="card-body">
            <h3>Step 1: Trip Details</h3>
            <form>
              <div className="mb-3">
                <label>Origin</label>
                <input
                  type="text"
                  className="form-control"
                  name="origin"
                  value={formData.origin}
                  onChange={handleInputChange}
                  required
                />
              </div>

              <div className="mb-3">
                <label>Destination</label>
                <input
                  type="text"
                  className="form-control"
                  name="destination"
                  value={formData.destination}
                  onChange={handleInputChange}
                  required
                />
              </div>

              <div className="mb-3">
                <label>Start Date</label>
                <input
                  type="date"
                  className="form-control"
                  name="startDate"
                  value={formData.startDate}
                  onChange={handleInputChange}
                  required
                />
              </div>

              <div className="mb-3">
                <label>Number of Passengers</label>
                <input
                  type="number"
                  className="form-control"
                  name="passengerCount"
                  value={formData.passengerCount}
                  onChange={handleInputChange}
                  min="1"
                  required
                />
              </div>

              <div className="mb-3">
                <label>Transport Type</label>
                <select
                  className="form-control"
                  name="transportType"
                  value={formData.transportType}
                  onChange={handleInputChange}
                >
                  <option value="bus">Bus</option>
                  <option value="van">Van</option>
                  <option value="minibus">Minibus</option>
                </select>
              </div>

              <button
                type="button"
                className="btn btn-primary"
                onClick={calculatePrice}
                disabled={loading || !formData.origin || !formData.destination}
              >
                {loading ? 'Calculating...' : 'Calculate Price'}
              </button>
            </form>
          </div>
        </div>
      )}

      {step === 2 && prices && (
        <div className="card">
          <div className="card-body">
            <h3>Step 2: Choose Your Package & Contact Info</h3>

            <div className="row mb-4">
              <div className="col-md-4">
                <div className="card text-center">
                  <div className="card-body">
                    <h4>Basic</h4>
                    <h2>€{prices.basic}</h2>
                    <p>Standard service</p>
                  </div>
                </div>
              </div>

              <div className="col-md-4">
                <div className="card text-center border-primary">
                  <div className="card-body">
                    <h4 className="text-primary">Premium</h4>
                    <h2>€{prices.premium}</h2>
                    <p>Enhanced comfort</p>
                  </div>
                </div>
              </div>

              <div className="col-md-4">
                <div className="card text-center">
                  <div className="card-body">
                    <h4>Luxury</h4>
                    <h2>€{prices.luxury}</h2>
                    <p>Premium experience</p>
                  </div>
                </div>
              </div>
            </div>

            <h4>Your Contact Information</h4>
            <form>
              <div className="mb-3">
                <label>Name</label>
                <input
                  type="text"
                  className="form-control"
                  name="customerName"
                  value={formData.customerName}
                  onChange={handleInputChange}
                  required
                />
              </div>

              <div className="mb-3">
                <label>Email</label>
                <input
                  type="email"
                  className="form-control"
                  name="customerEmail"
                  value={formData.customerEmail}
                  onChange={handleInputChange}
                  required
                />
              </div>

              <div className="mb-3">
                <label>Phone</label>
                <input
                  type="tel"
                  className="form-control"
                  name="customerPhone"
                  value={formData.customerPhone}
                  onChange={handleInputChange}
                  required
                />
              </div>

              <div className="d-flex gap-2">
                <button
                  type="button"
                  className="btn btn-secondary"
                  onClick={() => setStep(1)}
                >
                  Back
                </button>
                <button
                  type="button"
                  className="btn btn-success"
                  onClick={() => submitQuote('premium')}
                  disabled={loading || !formData.customerName || !formData.customerEmail}
                >
                  {loading ? 'Submitting...' : 'Request Quote'}
                </button>
              </div>
            </form>
          </div>
        </div>
      )}
    </div>
  );
}

export default QuoteForm;
```

#### Hours 21-24: Admin Page

Create **src/AdminPage.js**:
```jsx
import React, { useState, useEffect } from 'react';
import axios from 'axios';

const API_URL = 'http://localhost:3001/api';

function AdminPage() {
  const [quotes, setQuotes] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetchQuotes();
  }, []);

  const fetchQuotes = async () => {
    try {
      const response = await axios.get(`${API_URL}/quotes`);
      setQuotes(response.data);
    } catch (error) {
      alert('Error loading quotes');
    }
    setLoading(false);
  };

  const updateStatus = async (id, newStatus) => {
    try {
      await axios.put(`${API_URL}/quotes/${id}/status`, { status: newStatus });
      fetchQuotes(); // Reload data
    } catch (error) {
      alert('Error updating status');
    }
  };

  const getStatusColor = (status) => {
    switch(status) {
      case 'NEW': return 'primary';
      case 'CONTACTED': return 'info';
      case 'CONFIRMED': return 'success';
      case 'CANCELLED': return 'danger';
      default: return 'secondary';
    }
  };

  if (loading) return <div>Loading...</div>;

  return (
    <div className="container mt-5">
      <h1>Admin Dashboard</h1>
      <h3>Total Quotes: {quotes.length}</h3>

      <div className="table-responsive">
        <table className="table table-striped">
          <thead>
            <tr>
              <th>Date</th>
              <th>Customer</th>
              <th>Route</th>
              <th>Passengers</th>
              <th>Prices</th>
              <th>Status</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody>
            {quotes.map(quote => (
              <tr key={quote.id}>
                <td>{new Date(quote.created_at).toLocaleDateString()}</td>
                <td>
                  {quote.customer_name}<br/>
                  <small>{quote.customer_email}</small><br/>
                  <small>{quote.customer_phone}</small>
                </td>
                <td>{quote.origin} → {quote.destination}</td>
                <td>{quote.passenger_count}</td>
                <td>
                  B: €{quote.basic_price}<br/>
                  P: €{quote.premium_price}<br/>
                  L: €{quote.luxury_price}
                </td>
                <td>
                  <span className={`badge bg-${getStatusColor(quote.status)}`}>
                    {quote.status}
                  </span>
                </td>
                <td>
                  <select
                    className="form-select form-select-sm"
                    value={quote.status}
                    onChange={(e) => updateStatus(quote.id, e.target.value)}
                  >
                    <option value="NEW">New</option>
                    <option value="CONTACTED">Contacted</option>
                    <option value="CONFIRMED">Confirmed</option>
                    <option value="CANCELLED">Cancelled</option>
                  </select>
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  );
}

export default AdminPage;
```

### Day 2: Polish & Deploy (Hours 25-48)

#### Hours 25-28: Connect Everything

Update **src/App.js**:
```jsx
import React from 'react';
import QuoteForm from './QuoteForm';
import AdminPage from './AdminPage';

function App() {
  const isAdmin = window.location.pathname === '/admin';

  return (
    <div className="App">
      {isAdmin ? <AdminPage /> : <QuoteForm />}
    </div>
  );
}

export default App;
```

#### Hours 29-32: Make It Look Good

Add custom CSS to **src/App.css**:
```css
.App {
  min-height: 100vh;
  background-color: #f8f9fa;
}

.card {
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  margin-bottom: 20px;
}

.btn {
  min-width: 120px;
}

h1 {
  color: #333;
  margin-bottom: 30px;
}
```

#### Hours 33-36: Test Everything

1. Start backend: `cd backend && npm run dev`
2. Start frontend: `cd frontend && npm start`
3. Test quote form: http://localhost:3000
4. Test admin: http://localhost:3000/admin

#### Hours 37-40: Quick Deployment

Option 1: Deploy to Render (Free):
```bash
# Backend on Render
1. Push code to GitHub
2. Connect to Render
3. Set build command: npm install
4. Set start command: node server.js

# Frontend on Netlify
1. Build: npm run build
2. Drag 'build' folder to Netlify
```

Option 2: Local Demo:
```bash
# Use ngrok for quick demo
npm install -g ngrok
ngrok http 3001  # For backend
```

#### Hours 41-48: Final Polish & Documentation

Create **README.md**:
```markdown
# BusBroker MVP

Simple quotation system for transport services.

## Features
- Instant price calculation
- Customer quote requests
- Admin dashboard for managing quotes

## Setup
1. Backend: `cd backend && npm install && npm run dev`
2. Frontend: `cd frontend && npm install && npm start`

## Usage
- Customer form: http://localhost:3000
- Admin panel: http://localhost:3000/admin
```

---

## 🚨 Critical Tips for Success

1. **Don't overcomplicate**: This plan gives you a working app. Don't add features!
2. **Copy-paste is OK**: Use the code provided as-is
3. **Skip what's not working**: If something breaks, move on
4. **Use ChatGPT/Claude**: For any errors or questions
5. **Deploy early**: Get something online by hour 40

## 🎯 What You'll Have After 48 Hours

✅ Working quote calculator
✅ Customer can submit requests
✅ You can view all requests
✅ Basic status management
✅ Deployed demo

❌ No authentication (not needed!)
❌ No payments (handle manually)
❌ No email sending (call customers)
❌ No complex features

## 🆘 If You Get Stuck

1. **Database errors?** Delete `busbroker.db` and restart
2. **CORS errors?** Make sure backend is on port 3001
3. **Can't deploy?** Just demo locally with screen sharing
4. **Running out of time?** Cut the admin page, focus on customer form

Remember: A simple working app is better than a complex broken one. Good luck! 🚀