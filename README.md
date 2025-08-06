# PETLIFE360
petlife360/
├── README.md
├── .env.example
├── docker-compose.yml
├── client/
│   ├── public/
│   │   ├── index.html
│   │   ├── favicon.ico
│   │   └── assets/
│   │       ├── images/
│   │       │   ├── logo.svg
│   │       │   ├── hero-image.jpg
│   │       │   └── icons/
│   │       └── fonts/
│   ├── src/
│   │   ├── components/
│   │   │   ├── common/
│   │   │   │   ├── Header.js
│   │   │   │   ├── Footer.js
│   │   │   │   ├── Button.js
│   │   │   │   ├── Input.js
│   │   │   │   └── Modal.js
│   │   │   ├── landing/
│   │   │   │   ├── Hero.js
│   │   │   │   ├── Features.js
│   │   │   │   ├── Testimonials.js
│   │   │   │   ├── Pricing.js
│   │   │   │   └── FAQ.js
│   │   │   └── app/
│   │   │       ├── Dashboard.js
│   │   │       ├── PetProfile.js
│   │   │       ├── HealthRecords.js
│   │   │       ├── Appointments.js
│   │   │       ├── Services.js
│   │   │       └── Community.js
│   │   ├── pages/
│   │   │   ├── LandingPage.js
│   │   │   ├── LoginPage.js
│   │   │   ├── RegisterPage.js
│   │   │   ├── DashboardPage.js
│   │   │   └── AppPage.js
│   │   ├── contexts/
│   │   │   ├── AuthContext.js
│   │   │   └── PetContext.js
│   │   ├── services/
│   │   │   ├── api.js
│   │   │   └── auth.js
│   │   ├── hooks/
│   │   │   ├── useAuth.js
│   │   │   └── usePets.js
│   │   ├── utils/
│   │   │   ├── helpers.js
│   │   │   └── validators.js
│   │   ├── App.js
│   │   └── index.js
│   ├── package.json
│   └── .env
├── server/
│   ├── src/
│   │   ├── config/
│   │   │   ├── db.js
│   │   │   └── passport.js
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   ├── userController.js
│   │   │   ├── petController.js
│   │   │   ├── healthController.js
│   │   │   ├── appointmentController.js
│   │   │   └── serviceController.js
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   ├── Pet.js
│   │   │   ├── HealthRecord.js
│   │   │   ├── Appointment.js
│   │   │   └── Service.js
│   │   ├── routes/
│   │   │   ├── authRoutes.js
│   │   │   ├── userRoutes.js
│   │   │   ├── petRoutes.js
│   │   │   ├── healthRoutes.js
│   │   │   ├── appointmentRoutes.js
│   │   │   └── serviceRoutes.js
│   │   ├── middleware/
│   │   │   ├── auth.js
│   │   │   ├── validation.js
│   │   │   └── errorHandler.js
│   │   ├── services/
│   │   │   ├── emailService.js
│   │   │   ├── notificationService.js
│   │   │   └── paymentService.js
│   │   ├── utils/
│   │   │   ├── helpers.js
│   │   │   └── constants.js
│   │   └── app.js
│   ├── package.json
│   └── .env
└── database/
    ├── migrations/
    └── seeds/
