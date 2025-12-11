<h1>Welcome to the HealthPal Wiki!</h1>

<h2>Table of Contents</h2>
<ul>
  <li><a href="#introduction">Introduction</a></li>
  <li><a href="#file-structure">File Structure</a></li>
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



<hr />


<h2 id="system-email-notifications">Outputs from System Email Notifications</h2>
<ul>
  <li>Consultation Confirmation – Sent after booking a consultation.</li>
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/53e1f53d-93bb-47c5-8224-8a9828edd6da" />

  <li>Therapy Session Reminders – Notifies users before session start.</li>
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/902d6651-0bee-4dc8-8401-ade77d962271" />

  <li>Donation Confirmation Email – Includes invoice and case summary PDF.</li>
<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/80db219f-1214-4ca9-99f2-c8218fe13f87" />
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/17ba860b-0d32-4c10-976b-6992f562cab9" />

  <li>Equipment Request Updates – Alerts when NGOs claim or approve requests.</li>
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/391400d2-ff6c-4305-9dc5-ac1e67113a83" />

  <li>Consultation Report – Sent to the patient after the consultation is completed, summarizing the consultation details.</li>
<img width="700" height="700" alt="image" src="https://github.com/user-attachments/assets/e1612eff-e6d7-449c-9596-68448024c0c6" />

  <li>Prescription – Sent to the patient after the consultation is completed, including prescribed medications and instructions.</li>
<img width="700" height="700" alt="image" src="https://github.com/user-attachments/assets/be3c9d7c-017b-4eba-a60f-68a4ccd709d6" />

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
<img width="2000" height="800" alt="image" src="https://github.com/user-attachments/assets/f27ba47d-e03a-459d-8704-57f90dcf85a5" />

<hr />

<h2 id="uml-diagram">UML Diagram</h2>
<p>Visual diagrams showing database structure, relationships, and feature interactions.</p>
<img width="5000" height="800" alt="Healthcare Platform _ Mermaid Chart-2025-12-11-190401" src="https://github.com/user-attachments/assets/8661bdcb-ce43-40c2-9676-4c58c3e2f029" />