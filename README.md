🏥 Clinical Command Center
A real-time hospital workflow management dashboard built with Python (Flask) and Modern CSS. This tool allows medical staff to track patient journeys from reception to discharge with an automated audit trail and emergency prioritization.

🌟 Key Features
Real-Time Patient Pathway: Track patients as they move through Triage, Consultation, Lab, and Pharmacy.
Emergency Alert System: Patients marked as "Emergency" feature a pulsing red dot for immediate visual priority.
Unique Patient ID (P-ID): Automatically differentiates patients based on name and age to maintain consistent records.
Automated Visit Tracker: Recognizes returning patients and increments their visit count.
Live Clinical Timeline: A yellow "Clinical Journey" box on every card shows every step, timestamp, and action taken.
Dual-Archive System: * Pathway Archive: Discharged cards remain in the center view with a "Completed" summary.
Digital Filing Cabinet: A separate record store on the right for long-term history.

🛠️ Technology Stack
Backend: Python 3.x, Flask
Frontend: HTML5, CSS3 (Glassmorphism UI)
Deployment: Gunicorn (WSGI Server)
