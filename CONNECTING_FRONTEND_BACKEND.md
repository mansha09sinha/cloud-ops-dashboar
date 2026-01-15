# How to Connect React Forms to Backend APIs
**Beginner's Step-by-Step Guide**

This guide explains how we connected our "SOP Checklist" form to the Node.js backend.

## The Concept
1. **Frontend (React)**: Collects data from the user (inputs).
2. **API Request (Axios)**: Sends that data across the internet (or localhost) to the Backend.
3. **Backend (Node/Express)**: Receives data, saves it to database (MongoDB), and says "Success".

## Step 1: Create State for Data
In React, we use `useState` to hold the values of our inputs.
```javascript
const [formData, setFormData] = useState({
  vmRunning: false,
  remarks: ''
});
```

## Step 2: Handle Input Changes
When a user types, we update the state.
```javascript
const handleChange = (e) => {
  setFormData({ ...formData, [e.target.name]: e.target.value });
};
```

## Step 3: Send Data on Submit
When the "Submit" button is clicked, we use a library called `axios` to send a **POST** request.
```javascript
const handleSubmit = async (e) => {
  e.preventDefault(); // Stop page reload
  try {
    // 1. Send data to Backend URL
    await axios.post('http://localhost:5000/api/sop', formData);
    
    // 2. If successful, clear form
    alert('Saved!');
  } catch (error) {
    // 3. If error, show message
    alert('Failed to save.');
  }
};
```

## Step 4: The Backend "Listens"
On the server side (`routes/sopRoutes.js`), we have a listener waiting for this POST request:
```javascript
router.post('/', async (req, res) => {
  const data = req.body; // The data sent from React
  // Save to DB...
  res.status(201).json({ message: 'Saved' });
});
```

That's it! The two sides talk via these HTTP requests.
