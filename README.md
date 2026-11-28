# Smart Home IoT Controller (HTML & CSS Frontend)

A web-based remote control interface designed for a smart housing automation project that controls home appliances (such as light bulbs) based on atmospheric humidity and temperature readings via an **Arduino Uno**.

> **Note:** While the original system combined Arduino Uno hardware with a web interface, this repository showcases the **HTML and CSS frontend implementation** of the web application. Because the physical Arduino hardware and Bluetooth peripheral are not attached in a standalone browser environment, live sensor readings and hardware triggers are inactive—this repo serves primarily as a demonstration of clean UI layout, styling, and multi-page web interface design.

## Features

* **Bluetooth Connection Interface (`bluetoothselect.html`):** Dedicated pairing screen displaying real-time connection status (`Connected` / `Disconnected`) and a pairing trigger button.
* **Environmental Telemetry Display (`manualcontrolpage.html`):** Clean card-based dashboard designed to display live Temperature (°C) and Humidity (%) readings from Arduino sensors.
* **Threshold Configuration:** Input controls allowing users to set custom target temperature and humidity thresholds to automate appliance switching.
* **Manual Override Control:** Dedicated override button allowing users to manually toggle connected light bulbs regardless of current atmospheric conditions.
* **Responsive Card UI:** Styled with modern CSS Flexbox layouts, soft drop shadows, and clear visual hierarchy.

## Project Structure

```text
├── bluetoothselect.html      # Bluetooth device pairing and connection status screen
└── manualcontrolpage.html    # Sensor telemetry dashboard, threshold inputs, and manual override UI
```

*(Note: The HTML files include script hooks for `bluetooth.js` and `manual-control.js` to handle Web Bluetooth API communication and DOM updates when paired with the Arduino Uno firmware.)*

## How the Full System Works

1. **Sensing (Hardware):** An Arduino Uno equipped with a temperature/humidity sensor (such as a DHT11/DHT22) and a Bluetooth module (such as HC-05/HC-06) monitors atmospheric conditions.
2. **Communication:** The web interface connects to the Arduino over Bluetooth to exchange sensor telemetry and control commands.
3. **Actuation:** When atmospheric humidity crosses the configured threshold—or when the user triggers **Manual Override**—the Arduino switches a relay connected to the household light bulbs.

## Viewing the Frontend Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
   cd your-repo-name
   ```

2. **Open in a browser:**
   Double-click `bluetoothselect.html` or `manualcontrolpage.html` to view and interact with the UI directly in any modern web browser.

*(Note: Navigation links between pages currently reference `manual-control.html` and `bluetooth.html`—if clicking between pages locally, rename the files accordingly or update the `href` attributes.)*
