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

<img width="300" height="450" alt="file struct" src="https://github.com/user-attachments/assets/af74fe50-76fb-4221-91b1-de6daa5457bb" style="margin: 20px 0;" />

<h3><strong>assets</strong></h3>
<p>Static images and files used in documentation, emails, or previews (e.g., logos).</p>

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
  <li>Dashboard according to role base</li>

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

<h3><strong>swagger.yaml</strong></h3>
<p>
Contains full OpenAPI documentation used for generating interactive Swagger UI for API testing and reference.
</p>

<hr />

<h2 id="system-email-notifications">Outputs from System Email Notifications</h2>
<ul>
  <li>Consultation Confirmation – Sent after booking a consultation.</li>
  <li>Therapy Session Reminders – Notifies users before session start.</li>
  <li>Donation Confirmation Email – Includes invoice and case summary PDF.</li>
  <li>Equipment Request Updates – Alerts when NGOs claim or approve requests.</li>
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

<hr />

<h2 id="uml-diagram">UML Diagram</h2>
<p>Visual diagrams showing database structure, relationships, and feature interactions.</p>
<img width="5100" height="1000" alt="ER and UML Diagram" src="https://github.com/user-attachments/assets/0bf387f9-4616-4246-aced-58bf1cdefc42" />
