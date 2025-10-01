# courier-new<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>My Courier Delivery & Ride Booking</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: white;
      color: #333;
    }
    header {
      background: #87ceeb; /* sky blue */
      color: white;
      padding: 1rem;
      text-align: center;
      font-size: 1.2rem;
      font-weight: bold;
    }
    .container {
      max-width: 900px;
      margin: 2rem auto;
      padding: 1rem;
      border: 1px solid #87ceeb;
      border-radius: 8px;
    }
    .tabs {
      display: flex;
      justify-content: space-around;
      margin-bottom: 1rem;
    }
    button {
      padding: 0.5rem 1rem;
      background: white;
      border: 2px solid #87ceeb;
      border-radius: 4px;
      cursor: pointer;
      color: #87ceeb;
      font-weight: bold;
      transition: background-color 0.3s, color 0.3s;
    }
    button.active, button:hover {
      background: #87ceeb;
      color: white;
    }
    .section {
      display: none;
      margin-top: 1rem;
      border-top: 1px solid #87ceeb;
      padding-top: 1rem;
    }
    .section.active {
      display: block;
    }
    label {
      display: block;
      margin: 0.75rem 0 0.25rem;
      font-weight: bold;
    }
    select, input[type="radio"] {
      margin-right: 0.5rem;
    }
    .vehicle-options label {
      display: inline-block;
      margin-right: 1rem;
      font-weight: normal;
    }
    .whatsapp-link {
      display: inline-block;
      margin-top: 15px;
      background-color: #25d366;
      color: white;
      padding: 10px 18px;
      border-radius: 5px;
      text-decoration: none;
      font-weight: bold;
      font-size: 14px;
    }
    .whatsapp-link:hover {
      background-color: #1ebe57;
    }
    form.contact-form {
      margin-top: 15px;
      max-width: 400px;
    }
    form.contact-form label {
      display: block;
      margin: 8px 0 4px;
      font-weight: bold;
    }
    form.contact-form input, form.contact-form textarea {
      width: 100%;
      padding: 8px;
      border: 1px solid #87ceeb;
      border-radius: 4px;
      box-sizing: border-box;
      font-size: 14px;
    }
    form.contact-form textarea {
      resize: vertical;
      min-height: 60px;
    }
    form.contact-form button {
      margin-top: 12px;
      background-color: #87ceeb;
      color: white;
      border: none;
      padding: 10px 18px;
      border-radius: 5px;
      cursor: pointer;
      font-weight: bold;
    }
    form.contact-form button:hover {
      background-color: #649dd9;
    }
  </style>
</head>
<body>
  <header>
    Add Display Banner Here
  </header>
  <div class="container">
    <div class="tabs">
      <button id="courierBtn" class="active">Courier</button>
      <button id="rideBtn">Ride Booking</button>
      <button id="rentBtn">Rental Vehicle</button>
    </div>

    <!-- Courier Section -->
    <div id="courier" class="section active">
      <label>Choose Location:</label>
      <select id="courierLocation">
        <option value="send">Send</option>
        <option value="receive">Receive</option>
      </select>

      <label>Vehicle Type:</label>
      <div class="vehicle-options">
        <label><input type="radio" name="courierVehicle" value="bike" checked /> Bike</label>
        <label><input type="radio" name="courierVehicle" value="auto" /> Auto</label>
        <label><input type="radio" name="courierVehicle" value="car" /> Car</label>
        <label><input type="radio" name="courierVehicle" value="miniauto" /> Mini Auto</label>
        <label><input type="radio" name="courierVehicle" value="lorry" /> Lorry</label>
      </div>

      <a class="whatsapp-link" href="https://wa.me/919876543
