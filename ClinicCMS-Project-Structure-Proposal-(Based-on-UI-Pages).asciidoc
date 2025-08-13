src/
├── classes/
│   ├── Database.php           // Manages DB connection using PDO
│   ├── User.php               // User authentication, registration, and role management
│   ├── Patient.php            // CRUD operations for patients
│   ├── Appointment.php        // CRUD operations for appointments
│   ├── MedicalNote.php        // CRUD operations for medical notes
│   ├── AuditLogger.php        // Logs audit trail records
│   └── interfaces/
│       └── CrudInterface.php  // CRUD interface defining common methods
│
├── controllers/
│   ├── AuthController.php     // Handles login and logout processes
│   ├── UserController.php     // User management logic (Admin only)
│   ├── PatientController.php  // Handles patient-related actions and validation
│   ├── AppointmentController.php // Manages appointment-related actions
│   ├── MedicalNoteController.php // Handles medical notes related operations
│   ├── AuditLogController.php // Displays and filters audit logs
│
├── views/
│   ├── auth/
│   │   └── login.php          // Login page HTML template
│   ├── admin/
│   │   └── users.php          // User management page
│   ├── patient/
│   │   ├── list.php           // Patient list page
│   │   ├── detail.php         // Patient detail (view/edit)
│   │   └── form.php           // New patient registration form
│   ├── appointment/
│   │   ├── calendar.php       // Appointment calendar view
│   │   ├── form.php           // Appointment create/edit form
│   │   └── list.php           // Appointment list page
│   ├── medical_note/
│   │   ├── list.php           // Medical notes list per patient
│   │   └── form.php           // Add new medical note form
│   ├── audit_log/
│   │   └── list.php           // Audit log listing page
│   └── layouts/
│       ├── header.php         // Common header (navigation, logo, user info)
│       ├── footer.php         // Common footer
│       └── sidebar.php        // Role-based sidebar menu
│
├── public/
│   ├── index.php              // Entry point and router
│   ├── assets/                // Static files like CSS, JS, images
│   └── uploads/               // Uploaded patient files storage
│
├── config/
│   └── config.php             // DB credentials and app configurations
│
├── logs/
│   └── error.log              // Error log file
│
└── tests/
    ├── UserTest.php           // Unit tests for User class
    ├── PatientTest.php        // Unit tests for Patient class
    └── ...                    // Other test files
