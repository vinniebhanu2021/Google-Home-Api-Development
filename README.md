Sanctuary Home
Your home, reimagined — proactive, protective, and perceptive.

The Problem
Every year, thousands of people—especially the elderly, individuals with disabilities, or those living alone—suffer emergencies at home with no one to call for help. A fall, a sudden medical crisis, or an unexpected accident can quickly become life-threatening when the home remains unaware. Traditional smart homes only respond to voice commands and are not equipped to handle silent emergencies.

Our Solution: Sanctuary Home
Sanctuary Home evolves the smart home into a life-saving, intelligent guardian. By integrating real-time biometric data from common wearable devices (e.g., heart rate, SpO₂), our system works seamlessly with the Google Home ecosystem to monitor, respond, and protect.

Key Features:
Proactive Comfort:
Detects environmental stressors or user discomfort (e.g., elevated heart rate or poor air quality) and automatically adjusts smart devices—like lighting, temperature, or air purifiers—for optimal comfort.

Autonomous Emergency Protocol:
When a critical event is detected (e.g., fall, sudden vitals drop), the system triggers a predefined emergency sequence:

Unlocks the door for first responders

Activates lights or visual indicators

Sends alerts and real-time camera access to trusted contacts

Sanctuary Home turns any house into a watchful caregiver—especially for those who need it most.

Google Home API Integration
This project deeply integrates with Google Home’s platform by leveraging official APIs and device traits. While this MVP simulates API behavior, the backend is designed to work seamlessly with actual Google Home API endpoints.

How It Works
System Flow:
[Wearable Device] → [Sanctuary Home Backend] → [Google Home API] → [Smart Devices]

Step-by-Step Breakdown:
Biometric Data Ingestion & Monitoring
Continuous biometric data (e.g., heart rate, SpO₂) is analyzed in real-time by our backend.

Anomaly Detection & Emergency Trigger
If readings cross critical thresholds (e.g., SpO₂ < 90% & HR > 120 bpm), an Emergency Protocol is activated.

Smart Device Coordination
If not canceled within a brief window, a sequence of smart home actions is triggered via the Google Home API:

Unlock doors

Turn on lights

Activate indoor cameras
(API call: POST /v1/devices:execute targeting device traits)

Contact Notification
The system retrieves the camera stream URL and sends it instantly to designated emergency contacts—closing the safety loop.

Run Locally
Prerequisites
Node.js (with npm)

Git

Setup Instructions
bash
Copy
Edit
# Clone the repository
git clone https://github.com/vinniebhanu2021/Google-Home-Api-Development.git

# Navigate to the project directory
cd google-home-dev-challenge

# Install dependencies
npm install

# Start the server
npm start
Open your browser and visit:
http://localhost:3000

