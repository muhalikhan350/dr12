# Dr. Diabetes Care Center - Full-Stack Application

## Status: BUILD PHASE 1 COMPLETE (Frontend + Backend Foundation)

---

## Completed Implementation

### Landing Page (`index.html`)
- Hero section with "Book Appointment" CTA
- Services grid: Private Laboratory, Clinical Pharmacy, Specialized Nutrition, Diabetes Prevention
- Health Shop preview with diabetes flour, grains, low-GI foods
- Patient Dashboard preview with glucose chart (Chart.js)
- Doctor profile section for **Dr. Nizam Muhammad Darwesh**
- Lab & Home Collection section
- Testimonials from patients
- Contact/Location section with Google Maps link
- Responsive navigation with auth-aware state
- SEO schema markup for MedicalClinic

### Authentication System
- `login.html` - Login & Registration with CNIC validation
- JWT-based authentication (localStorage)
- Role-based access: patient, doctor, admin, lab
- Auth-aware navigation across all pages

### Appointment System (`appointment.html`)
- Patient information form with CNIC, phone, DOB, address
- **Dynamic real-time slot checking** - fetches available slots from API when date changes
- Service type selection (Consultation, Follow-up, Lab Test, Nutrition, Urgent Care)
- Server-side double-booking prevention with unique compound index
- Success/cancelled states with confirmation

### Patient Portal (`patient-portal.html`)
- Glucose tracking graph with Chart.js
- Upcoming appointments list
- Lab reports section
- Prescription management
- Profile settings

### Health Shop (`shop.html`)
- Product categories: Diabetes Flour, Grains & Rice, Low-GI Foods
- Shopping cart functionality
- Product cards with pricing

### Admin Dashboard (`admin-dashboard.html`)
- Stats overview (patients, appointments, revenue)
- Patient management
- Appointment management
- Doctor/lab tech creation

### Doctor Dashboard (`doctor-dashboard.html`)
- Patient list
- Appointment schedule
- Prescription creation
- Medical records
- Lab test requests

### Lab Dashboard (`lab-dashboard.html`)
- Pending lab tests
- Result upload
- Report generation

### Backend (Node.js + Express + MongoDB)
- **Models**: User, Patient, Doctor, Appointment, Report, GlucoseLog, LabTest, Prescription, MedicalRecord, VideoSession
- **Routes**: Auth, Appointments, Patients, Doctors, Admin, Reports, Lab-Tests, Video-Sessions
- **Middleware**: JWT auth, role-based access control
- **Security**: bcrypt hashing, rate limiting, Helmet headers, CORS
- **Dynamic Slot System**: `/api/appointments/available-slots?date=YYYY-MM-DD` endpoint with real-time availability

### Database Design
- **Compound unique index** on `appointmentDate + appointmentTime + status` to prevent double-booking
- Role-based field access (patients only see their own data)
- Referenced schemas for doctor-patient relationships

---

## Remaining Work (Phase 2)

### Data Population
- [ ] Update phone number + email from actual Google Maps listing
- [ ] Update clinic address from actual Google Maps listing
- [ ] Add real doctor photo (use Google Maps photos or request from doctor)
- [ ] Populate real product images in shop

### E-Commerce Enhancement
- [ ] Connect shop to real inventory backend
- [ ] Add payment gateway integration (JazzCash, EasyPaisa)
- [ ] Order management system
- [ ] Prescription upload for pharmacy items

### Telemedicine
- [ ] Integrate Zoom API or Jitsi for video calls
- [ ] Video session scheduling
- [ ] Screen sharing for remote consultations

### SMS/Email Notifications
- [ ] Integrate Twilio for SMS reminders
- [ ] Email service (SendGrid/Nodemailer)
- [ ] Appointment reminder automation
- [ ] Medicine refill alerts

### Mobile App (Future)
- [ ] React Native or Flutter app
- [ ] Push notifications
- [ ] Offline glucose logging

---

## Quick Start

```bash
cd webfordiabeticdoctor/backend
npm install
npm run seed   # Creates admin + doctor accounts
npm start      # Starts server on localhost:5000
```

Open `webfordiabeticdoctor/index.html` in browser.

---

## Default Test Accounts
- **Admin**: phone=00000000000, password=admin123
- **Doctor**: phone=11111111111, password=doctor123

---

*Developed by @developbymuhammadalikhan*

