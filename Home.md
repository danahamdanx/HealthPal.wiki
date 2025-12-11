<h1>Welcome to the HealthPal Wiki!</h1>

<h2>Table of Contents</h2>
<ul>
  <li><a href="#introduction">Introduction</a></li>
  <li><a href="#file-structure">File Structure</a></li>
  <li><a href="#features-explained">Features Explained</a></li>
  <li><a href="#system-email-notifications">Outputs from System Email Notifications</a></li>
  <li><a href="#api-documentation">API Documentation</a></li>
  <li><a href="#uml-diagram">UML Diagram</a></li>
</ul>

<hr />

<h2 id="introduction">Introduction</h2>
<p>
HealthPal is a comprehensive healthcare management platform connecting patients, doctors, NGOs, donors, and medical services. 
It provides a secure, modular backend supporting consultations, therapy sessions, medical equipment management, donations, NGO support, health articles, public alerts, workshops, and more.
</p>

<p>
The architecture is a <strong>hybrid of MVC and layered design</strong>:
</p>
<ul>
  <li><strong>Controllers</strong> – Handle HTTP requests, validate inputs, and call business logic in services.</li>
  <li><strong>Services</strong> – Contain all business logic and computations, interacting with the database through models. This allows controllers to remain lean.</li>
  <li><strong>Models</strong> – Define database structure and handle CRUD operations on <strong>MySQL</strong> tables.</li>
  <li><strong>Routes</strong> – Define API endpoints, HTTP methods, and attach authentication or authorization middleware.</li>
</ul>

<p>
HealthPal uses <strong>MySQL</strong> as the relational database, storing all application data securely, including users, patients, doctors, donations, cases, therapy sessions, medical requests, equipment, workshops, and alerts.
</p>


<p>
This structure allows HealthPal to maintain modularity, separation of concerns, and scalability, while ensuring each feature (consultations, therapy, donations, cases, alerts, workshops) is fully supported through business logic in the services layer.
</p>

<hr />

<h2 id="file-structure">📂 File Structure</h2>
<p>
The backend of <strong>HealthPal</strong> is organized for clarity and maintainability:
</p>

<img width="300" height="650" alt="image" src="https://github.com/user-attachments/assets/b10ca490-50a7-45d1-ac14-dd6f50166010" />

<h3><strong>assets</strong></h3>
<p>Static files used for documentation, emails, previews, and API references.</p>
<ul>
  <li><strong>images</strong> – Logos, icons, screenshots</li>
</ul>
<h3><strong>docs</strong></h3>
<ul>
<p><strong>docs/swagger.yaml</strong></p>
<li>Contains full OpenAPI documentation used for generating interactive Swagger UI for API testing and reference.</li>
</ul>
<ul>
<p><strong>docs/index.html</strong><p>
<li>The entry point for Swagger UI that reads <code>swagger.yaml</code> and renders the interactive API documentation.</li>
</ul>


<h2>📁 <strong>src</strong></h2>
<p>Main source code directory containing all application logic.</p>

<h3><strong>src/config</strong></h3>
<p>Configuration files such as database connections, environment variables, and external API keys.</p>

<h3><strong>src/controllers</strong></h3>
<p>
Handle HTTP requests and responses. Responsibilities:
</p>
<ul>
  <li>Validate incoming requests</li>
  <li>Call the corresponding <strong>service</strong> methods</li>
  <li>Return JSON responses or HTTP errors</li>
</ul>
<p>Controllers do NOT contain business logic; that is delegated to services.</p>

<h3><strong>src/services</strong></h3>
<p>
Contains all business logic for each feature. Examples include:
</p>
<ul>
  <li>Patient and doctor management (consultations, therapy sessions)</li>
  <li>Case and donation processing</li>
  <li>Equipment requests and inventory management</li>
  <li>NGO support and claim verification</li>
  <li>Health articles and alerts processing</li>
  <li>Report generation for PDF documents</li>
  <li>Role-based dashboards</li>
</ul>
<p>
Services interact with models to fetch or update data and are reusable across multiple controllers.
</p>

<h3><strong>src/models</strong></h3>
<p>
Define the database schema and handle CRUD operations on <strong>MySQL</strong>.  
Each table (users, patients, doctors, donations, cases, requests, therapy sessions, etc.) has a corresponding model that interacts with the database via SQL queries or an ORM.
</p>

<h3><strong>src/routes</strong></h3>
<p>
Define all API endpoints and map them to controllers. Responsibilities:
</p>
<ul>
  <li>Specify HTTP methods (GET, POST, PATCH, DELETE)</li>
  <li>Attach authentication and authorization middleware</li>
  <li>Group endpoints logically by feature</li>
</ul>

<h3><strong>src/middleware</strong></h3>
<p>
Holds middleware for:
</p>
<ul>
  <li>Authentication (JWT)</li>
  <li>Authorization and role-based access control</li>
  <li>Error handling</li>
</ul>

<h3><strong>src/utils</strong></h3>
<p>Reusable helper functions such as:</p>
<ul>
  <li>Email sender utility</li>
  <li>PDF generator</li>
</ul>

<hr />

<h3><strong>.env</strong></h3>
<p>
Stores sensitive environment variables, e.g.:
</p>
<ul>
  <li>Database credentials</li>
  <li>JWT secrets</li>
  <li>Email service credentials</li>
</ul>

<h3><strong>README.md</strong></h3>
<p>Main project documentation file with installation instructions, project overview, and usage guide.</p>

<h3><strong>server.js</strong></h3>
<p>Backend entry point:</p>
<ul>
  <li>Initializes Express</li>
  <li>Registers middleware</li>
  <li>Loads all routes</li>
  <li>Starts the server</li>
</ul>

<hr /> <h2 id="features-explained">Features Overview</h2> <h3>Core Capabilities</h3> <ul> <li><strong>Account & Role Management:</strong> Secure authentication with hashed passwords and JWT sessions. Users have defined roles (Admin, Doctor, Patient, NGO, Donor) with controlled access to sensitive actions. Supports logout and token revocation for security.</li> <li><strong>Consultations & Therapy:</strong> Schedule and track patient consultations with structured notes on symptoms, diagnosis, treatments, and follow-ups. Therapy sessions record duration, focus, progress, and recurring appointments, enabling ongoing patient care.</li> <li><strong>NGO Cases & Donations:</strong> NGOs manage medical cases, track resource needs, targets, and updates. Donors contribute directly, while analytics and summaries monitor funding and case progress. NGOs can verify claims for transparency.</li> <li><strong>Medical Requests & Equipment:</strong> Patients submit requests with urgency and details. NGOs and donors can approve and fulfill requests. Inventory and status tracking, plus alerts, streamline support and ensure timely delivery.</li> <li><strong>Workshops & Health Education:</strong> Host workshops with schedules, registration, and attendance management. Patients, doctors, and donors receive notifications to ensure active engagement in health programs.</li> <li><strong>Health Content & Guides:</strong> Publish categorized articles and guides, supporting images and multiple languages for accessible, accurate health information.</li> <li><strong>Alerts & Notifications:</strong> Automated alerts for consultations, therapy, donations, equipment, and public health updates. Includes severity, regions, and expiration for timely communication.</li> <li><strong>Reports & PDF Generation:</strong> Generate PDFs for consultations, therapy sessions, and donation receipts. Supports clinical, administrative, and financial documentation.</li> <li><strong>Role-Specific Dashboards:</strong> Tailored views for each role: <ul> <li><strong>Patients:</strong> Track consultations, therapy, and medical requests.</li> <li><strong>Doctors:</strong> View schedules, patient lists, and session summaries.</li> <li><strong>NGOs:</strong> Monitor cases, donations, and claims.</li> <li><strong>Donors:</strong> Track contributions, supported cases, and totals.</li> </ul> Dashboards provide quick access to key actions and metrics.</li> <li><strong>Security & Auditing:</strong> Logs track all actions with timestamps, user info, and status. Token blacklisting prevents session reuse. Role-based access ensures users see only relevant data, maintaining accountability and compliance.</li> </ul>

<h2 id="system-email-notifications">Outputs from System Email Notifications</h2>
<ul>
  <li>Consultation Confirmation – Sent after booking a consultation.</li>
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/53e1f53d-93bb-47c5-8224-8a9828edd6da" />

  <li>Therapy Session Reminders – Notifies users before session start.</li>
<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/902d6651-0bee-4dc8-8401-ade77d962271" />

  <li>Donation Confirmation Email – Includes invoice and case summary PDF.</li>
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/80db219f-1214-4ca9-99f2-c8218fe13f87" />
<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/17ba860b-0d32-4c10-976b-6992f562cab9" />

  <li>Equipment Request Updates – Alerts when NGOs claim or approve requests.</li>
<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/391400d2-ff6c-4305-9dc5-ac1e67113a83" />

  <li>Consultation Report – Sent to the patient after the consultation is completed, summarizing the consultation details.</li>
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/e1612eff-e6d7-449c-9596-68448024c0c6" />

  <li>Prescription – Sent to the patient after the consultation is completed, including prescribed medications and instructions.</li>
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/be3c9d7c-017b-4eba-a60f-68a4ccd709d6" />

</ul>


<hr />

<h2 id="api-documentation">API Documentation</h2>
<p>Complete API reference including endpoints, parameters, authentication, and examples:</p>
<ul>
  <li><a href="https://danahamdanx.github.io/HealthPal/" target="_blank" rel="noopener noreferrer">
      Swagger UI (View API)
    </a>
  </li>
</ul>
<img width="2000" height="500" alt="image" src="https://github.com/user-attachments/assets/f27ba47d-e03a-459d-8704-57f90dcf85a5" />

<hr />

<h2 id="uml-diagram">UML Diagram</h2>
<p>Visual diagrams showing database structure, relationships, and feature interactions.</p>

<p>
  <a href="https://www.mermaidchart.com/play#pako:eNq1V9tuGyEQ_ZVVpOatP-A3y9m0VhLbXTuVKkVCGCZrml1wgU1kpf33znrvwCZ2L37wZRjYc84MB_x6wRSHi8nFhw_RZ6CZ3a1oFsXJ1YMEfSVoqmn-ICN8YcL9Ok7W0WWULG_jdRWtQq_Vj_IlpI0KA5oIHq1uurixWsg0kjQHLwg5FZkX3VNjXpTmZEfNzh_dKemvpFVWB389yBb3arqZx4tNCf1qOdsskxp8G3fw76kVIO1fUODUwvGNqEeyFdr6BFKQHLQX3mZKcWIPe_8ZlHMNxpwoRQ5cMJqRnTBW6UO4Qtc3rVrlR62OqwdXDJf4-4qaPTCBPfY-mLZ0i09LU5ZNSaVr5hjyEMpUnQNPQ4qqaCyzkkQW-TZQiPPUDhPOhTH4iBO1XwSll_9C-TBoj-JjpqiNrLLYN_hk7F9-eqlm03VcbbEF7qvlot5kVdihxaiBEVZW2Aw8SFSnYAnNVSGtO6ipMMC9wabpLLVFj-NWqSx6Bi0eRZ9dW7EMcL9IIAb6i_WazK9bRTdQuqrBHJ6Dsl7fhIXpxyuWLr3SXazIoXtOGQmYXxKvZ8l8VWG8jDaf42S6-hZhVdZdlYZZrh9ilzAt9uNsGn9w6fSc9DrQwMqCebdgLVGmoexIQu2gADWhho8L3sBxD4Zwj6Abp9RCMWwHvMgQTPnTmVrUxpILWQQJ1ogeFSvGR3M8lwPGxQpdfvNGhBQWvZUwJRloOb5uWPS9VmnpBeS0mtRhRvFhWVbRxeqYxuv6DXgXX81n09soib_cx-vjKYzf5qs7PHqrpDqjTXAqqOFHgZvyjAo2mljIydAly0k_CirRZQ5efoEmI9nhP_VpS3q--Irvy-SbSxR5in1-5s2Dd3vzRJoM0aWDK0FfL2wgLoarNcfFMx4tdCsyXJSMdESmGO0mu8z_oMIDTc6zl35DepuT08P7JT06ckaxqJxsD8Q9_fqadlnd3a2_C9b3q9Uy2USb-ewm3tSuWwdJHXRlsYI9QVCVN5CYYvsdmA3cB42hKfx5Gw8Giz13e7ylmsS3_QtA9Rfh58-PH9Vrd-WeROqlcalBRnMHfSNh8eb48X44OupKPql5moZAi7BBPDgZJ6UFg3hu_KBBO5L8okVrHe7C7rk1iai1-KcgvLKfXW7UgtkWeK1Lp9K0QZHTpwZEdRsL5AxpHTWss6op7-rkmvik2dUj9H1TcGcEDPONuSiHpaKs-cWv334wfII" target="_blank">
    Open UML Diagram in Mermaid Chart
  </a>

</p>

<img width="900" height="600" alt="Healthcare Platform-2025-12-11-185246" src="https://github.com/user-attachments/assets/d8846308-e3f5-4ba2-9015-eded79f25ad4" />