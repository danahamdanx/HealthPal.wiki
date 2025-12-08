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
HealthPal is a comprehensive healthcare management platform designed to connect patients, doctors, NGOs, donors, and medical services. 
It provides a secure, modular backend supporting a wide range of healthcare operations: consultations, therapy sessions, equipment management, donations, NGO support, health articles, alerts, and more.
</p>

<p>
The backend uses a layered architecture with MVC (Model–View–Controller) and a dedicated Service Layer:
</p>
<ul>
  <li><strong>Controllers</strong> – Handle incoming HTTP requests and route them appropriately.</li>
  <li><strong>Services</strong> – Contain business logic for operations between controllers and the database.</li>
  <li><strong>Models</strong> – Define database structure and handle CRUD operations.</li>
</ul>

<hr />

<h2 id="file-structure">📂 File Structure</h2>

<p>
The backend of <strong>HealthPal</strong> is organized in a clean, scalable way to ensure maintainability, modularity, and easy feature expansion.  
Below is a complete breakdown of each folder and file in the project:
</p>

<img width="300" height="450" alt="file struct" src="https://github.com/user-attachments/assets/af74fe50-76fb-4221-91b1-de6daa5457bb" style="margin: 20px 0;" />

<hr />

<h3><strong>assets</strong></h3>
<p>
Contains static images and files used in documentation, emails, or previews.  
Examples: project logo.
</p>

<h3><strong>invoices</strong></h3>
<p>
Stores automatically generated PDF invoices (e.g., donation receipts, case summaries).  
Generated through automated services like <strong>Puppeteer</strong>.
</p>


<h2>📁 <strong>src</strong></h2>
<p>The main source code directory containing all application logic.</p>

<h3 style="margin-top: 15px;"><strong>src/config</strong></h3>
<p>
Holds configuration files such as database connections.  
</p>

<h3><strong>src/controllers</strong></h3>
<p>
Handles incoming HTTP requests.  
Controllers:
</p>
<ul>
  <li>Validate request data</li>
  <li>Call the appropriate service function</li>
  <li>Return JSON responses</li>
</ul>
<p>
These do NOT contain business logic only request handling.
</p>

<h3><strong>src/middleware</strong></h3>
<p>
Stores middleware functions such as:
</p>
<ul>
  <li><strong>Authentication (JWT)</strong></li>
  <li><strong>Authorization</strong></li>
</ul>

<h3><strong>src/models</strong></h3>
<p>
Defines the database structure and communication with PostgreSQL.  
Models:
</p>
<ul>
  <li>Perform CRUD operations</li>
  <li>Represent tables such as users, donations, requests, etc.</li>
</ul>

<h3><strong>src/routes</strong></h3>
<p>
Defines all API endpoints for the backend.  
Each route:
</p>
<ul>
  <li>Maps to a specific controller method</li>
  <li>Defines HTTP methods (GET, POST, PATCH...)</li>
  <li>apply middleware for authentication</li>
</ul>

<h3><strong>src/utils</strong></h3>
<p>
Utility functions shared across the application. Examples:
</p>
<ul>
  <li>Email sending helper</li>
  <li>Pdf Generator </li>


</ul>

<hr />

<h3><strong>.env</strong></h3>
<p>
Stores sensitive environment variables such as:
</p>
<ul>
  <li>Database credentials</li>
  <li>JWT secrets</li>
  <li>Email service credentials</li>
</ul>
<h3><strong>README.md</strong></h3>
<p>
Main documentation file of the repository, giving an overview of the project, installation steps
</p>

<h3><strong>server.js</strong></h3>
<p>
The entry point of the backend application.  
Responsible for:
</p>
<ul>
  <li>Initializing Express</li>
  <li>Loading middleware</li>
  <li>Registering routes</li>
  <li>Starting the server</li>
</ul>

<h3><strong>swagger.yaml</strong></h3>
<p>
Contains the full OpenAPI documentation for the HealthPal API.  
Used to generate interactive API docs using Swagger UI.
</p>

<hr />


<h2 id="system-email-notifications">Outputs from System Email Notifications</h2>
<ul>
  <li>Consultation Confirmation – Sent after booking a consultation with doctor info, date, and session details.</li>
  <img width="450" height="300" alt="notification1" src="https://github.com/user-attachments/assets/a9fcd002-8b4f-4561-9440-d7e26c15caef" style="margin: 20px 0;" />

  <li>Therapy Session Reminders – Warns users before session start.</li>
  <img width="450" height="300" alt="image" src="https://github.com/user-attachments/assets/3e53f798-7678-42a3-8ba6-9e3c87971361" style="margin: 20px 0;" />
  <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/9595182d-6bb7-4d2a-80db-8c0c8240a880" style="margin: 20px 0;" />

  <li>Donation Confirmation Email – Includes invoice, donor details, and case summary.</li>
  <img width="450" height="300" alt="notification2" src="https://github.com/user-attachments/assets/4ee23cac-b9a6-4ee8-9558-e1dded071fbc" style="margin: 20px 0;" />
  <img width="450" height="300" alt="invoicepdf" src="https://github.com/user-attachments/assets/45152e05-8533-4eb6-9382-856c747d71ba" style="margin: 20px 0;" />

  <li>Equipment Request Updates – Notifies users when NGOs claim or approve requests.</li>
  <img width="450" height="300" alt="image" src="https://github.com/user-attachments/assets/2bc0b75c-58d9-4d86-a5c3-a0b9c1669fe0" style="margin: 20px 0;" />
  <img width="450" height="300" alt="image" src="https://github.com/user-attachments/assets/41241514-6b89-4a7e-a76d-737c9662a0bf" style="margin: 20px 0;" />
</ul>

<hr />

<h2 id="api-documentation">API Documentation</h2>
<p>
Complete API reference including endpoints, parameters, authentication, and examples:
</p>
<ul>
  <li><a href="https://danahamdanx.github.io/HealthPal/" target="_blank" rel="noopener noreferrer">
      Swagger UI (View API)
    </a>
  </li>
</ul>
<img 
  width="800" 
  height="350" 
  alt="apis" 
  src="https://github.com/user-attachments/assets/823f4858-ce2c-4390-af74-41bb509154d2"
  style="display:block; margin: 20px 0;" 
/>

<h2 id="uml-diagram">UML Diagram</h2>
<p>
Visual diagrams showing:
</p>
<img width="5100" height="1000" alt="Untitled diagram-2025-12-07-195724" src="https://github.com/user-attachments/assets/0bf387f9-4616-4246-aced-58bf1cdefc42" />
