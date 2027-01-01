# CarePlus Medical Clinic

A responsive, browser-based demo for a medical clinic appointment system. It supports patient booking, Arabic/English localization, doctor and patient portals, and an admin dashboard.

> Demo only: this project stores data in the current browser with `localStorage`. It does not include a server, database, authentication service, or real WhatsApp/notification backend.

## Features

### Public website
- Home page with clinic information and opening hours
- Browse specialties and doctors
- Multi-step appointment booking
- Automatic conflict prevention for unavailable slots
- Appointment lookup by appointment ID
- Patient-side cancellation
- WhatsApp confirmation link with pre-filled message
- English and Arabic interface
- Responsive layout and dark-mode support

### Patient portal
- Create a demo patient account
- Sign in with name and password
- View appointments and status
- View doctor-added medical information and visit notes
- Cancel eligible appointments

### Doctor portal
- Select a doctor from the demo doctor list
- Optional demo password created and approved by the admin
- View today's and upcoming appointments
- Confirm appointments or mark them completed/no-show
- Cancel appointments
- Add chronic conditions, medications, and visit notes

### Admin dashboard
- Dashboard metrics for appointments and today's revenue
- Search and filter appointments
- Confirm, cancel, or reschedule appointments
- Manage doctors and specialties
- Review and approve doctor password requests
- Manage demo patient accounts
- View notification records and reminder lead time
- Reset all demo data

## Demo data

The page starts with sample doctors and appointments:

| Doctor | Specialty | Consultation fee |
| --- | --- | --- |
| Dr. Ahmed Hassan | Dermatology | 400 EGP |
| Dr. Mona Saleh | Dentistry | 300 EGP |
| Dr. Karim Fouad | Cardiology | 500 EGP |

### Admin login

Open **Admin**, then use the pre-filled demo values:

- **Email:** `admin@careplus.com`
- **Password:** `demo1234`

The demo accepts any password on the admin sign-in screen.

### Doctor and patient access

- Doctors can be selected by name; passwords are optional until configured.
- Patients can create an account from **Patient login** using a name and Egyptian phone number.
- Use **My appointment** and the appointment ID to look up a booking without signing in.

## Run locally

The project is a single self-contained HTML file with no package installation.

### Option 1: Open directly

Open `careplus-demo.html` in a modern browser.

### Option 2: Serve locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/careplus-demo.html`.

## Data and persistence

All data is stored under the `careplus_demo_v1` key in browser `localStorage`.

Because storage is browser-specific:

- Changes remain after refreshing the page
- Changes do not automatically sync between devices or browsers
- Clearing browser data removes the saved demo state
- Admin **Reset demo data** restores the original sample data

## Production limitations

This demo is suitable for UI preview and prototyping. A production system would require:

- A backend API and database
- Secure server-side authentication and role authorization
- Password hashing and session management
- Server-side appointment validation
- Real SMS or WhatsApp notifications
- Automated reminder scheduling
- HIPAA/GDPR or relevant healthcare privacy controls
- Audit logs and secure medical-record storage
- HTTPS and deployment configuration

## Project structure

```text
clinic-system/
├── careplus-demo.html  # Interface, demo data, styles, and application logic
└── README.md
```

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Google Fonts
- Browser `localStorage`
- WhatsApp share links

## Customization

Clinic details, doctors, specialties, working hours, sample appointments, and fees are defined in `careplus-demo.html`. Search for the **demo data** and **slot engine** sections near the top of the script.
