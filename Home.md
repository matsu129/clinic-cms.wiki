<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html>
<head>

<meta http-equiv="Content-Style-Type" content="text/css">
<title></title>
<meta name="Generator" content="Cocoa HTML Writer">
<meta name="CocoaVersion" content="2487.7">
<style type="text/css">
p.p1 {margin: 0.0px 0.0px 2.0px 0.0px; font: 16.0px 'Helvetica Neue'}
p.p2 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'}
p.p3 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'; min-height: 15.0px}
p.p4 {margin: 0.0px 0.0px 0.0px 0.0px; text-align: center; font: 13.0px 'Helvetica Neue'}
li.li2 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'}
span.s1 {font: 9.0px Menlo}
table.t1 {border-collapse: collapse}
td.td1 {border-style: solid; border-width: 1.0px 1.0px 1.0px 1.0px; border-color: #9a9a9a #9a9a9a #9a9a9a #9a9a9a; padding: 1.0px 5.0px 1.0px 5.0px}
ul.ul1 {list-style-type: disc}
</style>
</head>
<body>
<p class="p1">🎯<b> Project Overview: ClinicCMS (Working Title)</b></p>
<p class="p2"><b>Purpose</b>:<br>
To build a CMS back-end system using PHP and MySQL for a clinic setting, allowing for patient management, appointment scheduling, and medical record handling.</p>
<p class="p3"><br></p>
<p class="p1">👥<b> Users and Roles</b></p>

Role | Permissions
-- | --
Admin | Manage users and all data
Doctor | View patient information, add medical notes, check appointments
Reception | Register/edit/cancel appointments, register new patient information


<p class="p3"><br></p>
<p class="p1">📁<b> Database Design (ER Diagram Style)</b></p>
<p class="p1">📌<b> Tables</b></p>
<p class="p2"><b>users</b><br>
id, username, password (hashed), role, created_at</p>
<p class="p2"><b>patients</b><br>
id, name, birthdate, gender, phone, email, created_by (user_id)</p>
<p class="p2"><b>appointments</b><br>
id, patient_id, doctor_id, date, time, reason, status</p>
<p class="p2"><b>medical_notes</b><br>
id, patient_id, doctor_id, note, created_at</p>
<p class="p2"><b>audit_logs</b><br>
id, user_id, action_type, table_name, record_id, timestamp, description</p>
<p class="p3"><br></p>
<p class="p1">🔐<b> Authentication &amp; Sessions</b></p>
<ul class="ul1">
<li class="li2"><span class="s1"></span>Use password_hash() and password_verify() for secure passwords</li>
<li class="li2"><span class="s1"></span>Store user session data in $_SESSION after successful login</li>
<li class="li2"><span class="s1"></span>Restrict page access based on user roles<br>
(e.g., if ($_SESSION['role'] !== 'Admin') { deny access; })</li>
</ul>
<p class="p3"><br></p>
<p class="p1">🧱<b> OOP Structure (Example Files)</b></p>
<p class="p2">arduino</p>
<p class="p2">コピーする編集する</p>
<p class="p2">src/</p>
<p class="p2">├── classes/</p>
<p class="p2">│ <span class="Apple-converted-space">  </span>├── Database.php <span class="Apple-converted-space">          </span>// DB connection using PDO</p>
<p class="p2">│ <span class="Apple-converted-space">  </span>├── User.php <span class="Apple-converted-space">              </span>// Authentication and user registration</p>
<p class="p2">│ <span class="Apple-converted-space">  </span>├── Patient.php<span class="Apple-converted-space">            </span>// CRUD for patients</p>
<p class="p2">│ <span class="Apple-converted-space">  </span>├── Appointment.php<span class="Apple-converted-space">        </span>// CRUD for appointments</p>
<p class="p2">│ <span class="Apple-converted-space">  </span>├── MedicalNote.php<span class="Apple-converted-space">        </span>// CRUD for medical notes</p>
<p class="p2">│ <span class="Apple-converted-space">  </span>├── AuditLogger.php<span class="Apple-converted-space">        </span>// Audit trail logging</p>
<p class="p2">│ <span class="Apple-converted-space">  </span>└── interfaces/</p>
<p class="p2">│ <span class="Apple-converted-space">      </span>└── CrudInterface.php<span class="Apple-converted-space">  </span>// Reusable CRUD interface</p>
<p class="p2">├── config/</p>
<p class="p2">│ <span class="Apple-converted-space">  </span>└── config.php <span class="Apple-converted-space">            </span>// DB credentials/configs</p>
<p class="p2">├── public/</p>
<p class="p2">│ <span class="Apple-converted-space">  </span>└── index.php<span class="Apple-converted-space">              </span>// Entry point or login page</p>
<p class="p2">├── logs/</p>
<p class="p2">│ <span class="Apple-converted-space">  </span>└── error.log<span class="Apple-converted-space">              </span>// Logged errors from try-catch blocks</p>
<p class="p2">└── uploads/ <span class="Apple-converted-space">                  </span>// Uploaded files (e.g., medical documents)</p>
<p class="p3"><br></p>
<p class="p1">🛠️<b> Feature Details</b></p>
<p class="p1">✔️<b> User Authentication &amp; Role Control</b></p>
<ul class="ul1">
<li class="li2"><span class="s1"></span>User class includes login($username, $password) method</li>
<li class="li2"><span class="s1"></span>Check user session and block unauthorized actions</li>
</ul>
<p class="p3"><br></p>
<p class="p1">✔️<b> Patient Management (Patient.php)</b></p>
<ul class="ul1">
<li class="li2"><span class="s1"></span>Full CRUD (create, read, update, delete) operations</li>
<li class="li2"><span class="s1"></span>Primarily managed by Reception, but viewable by Doctor and Admin</li>
</ul>
<p class="p3"><br></p>
<p class="p1">✔️<b> Appointment Management (Appointment.php)</b></p>
<ul class="ul1">
<li class="li2"><span class="s1"></span>Create, edit, cancel appointments</li>
<li class="li2"><span class="s1"></span>Add duplicate check for date/time to prevent overlaps</li>
</ul>
<p class="p3"><br></p>
<p class="p1">✔️<b> Medical Notes (MedicalNote.php)</b></p>
<ul class="ul1">
<li class="li2"><span class="s1"></span>Only Doctors can add notes</li>
<li class="li2"><span class="s1"></span>Viewable by patient ID (medical history view)</li>
</ul>
<p class="p3"><br></p>
<p class="p1">✔️<b> File Uploads (e.g., PDF Diagnoses)</b></p>
<ul class="ul1">
<li class="li2"><span class="s1"></span>Store uploads per patient folder</li>
<li class="li2"><span class="s1"></span>Validate file type, size, and sanitize filenames</li>
</ul>
<p class="p3"><br></p>
<p class="p1">✔️<b> Error Handling &amp; Logging</b></p>
<ul class="ul1">
<li class="li2"><span class="s1"></span>All data operations wrapped in try-catch blocks</li>
<li class="li2"><span class="s1"></span>Critical errors logged to logs/error.log</li>
</ul>
<p class="p3"><br></p>
<p class="p1">✔️<b> Audit Logging (AuditLogger.php)</b></p>
<ul class="ul1">
<li class="li2"><span class="s1"></span>Record all key operations like CRUD and login</li>
<li class="li2"><span class="s1"></span>Example:<br>
addAudit("update", "patients", 12, "Edited patient info")</li>
</ul>
<p class="p3"><br></p>
<p class="p1">✍️<b> README Key Points</b></p>
<ul class="ul1">
<li class="li2"><span class="s1"></span>Environment requirements (PHP version, MySQL, etc.)</li>
<li class="li2"><span class="s1"></span>Setup instructions (DB creation, config setup, user registration)</li>
<li class="li2"><span class="s1"></span>Sample login credentials (e.g., default Admin)</li>
<li class="li2"><span class="s1"></span>Explanation of security measures (e.g., input sanitization, password hashing)</li>
</ul>
<p class="p3"><br></p>
<p class="p1">🧪<b> Test Cases &amp; Considerations</b></p>
<ul class="ul1">
<li class="li2"><span class="s1"></span>Ensure pages can’t be accessed without login</li>
<li class="li2"><span class="s1"></span>Prevent unauthorized access to others’ roles (e.g., Reception editing medical notes)</li>
<li class="li2"><span class="s1"></span>Block invalid or dangerous file uploads</li>
<li class="li2"><span class="s1"></span>Confirm audit logs are recorded correctly</li>
</ul>
<p class="p3"><br></p>
<p class="p1">✅<b> Skills Demonstrated in This Project</b></p>
<ul class="ul1">
<li class="li2"><span class="s1"></span>Object-oriented programming (OOP), interfaces, and namespaces</li>
<li class="li2"><span class="s1"></span>Security best practices (sanitization, session management)</li>
<li class="li2"><span class="s1"></span>Full CRUD with PDO and prepared statements</li>
<li class="li2"><span class="s1"></span>Audit trail design (real-world relevance)</li>
<li class="li2"><span class="s1"></span>File handling and error logging (common in enterprise apps)</li>
</ul>
</body>
</html>
