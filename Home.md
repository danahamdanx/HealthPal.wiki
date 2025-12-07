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

<h2 id="file-structure">File Structure</h2>
<p>
Here is a detailed overview of the main folders in HealthPal:
</p>
<img width="300" height="450" alt="file struct" src="https://github.com/user-attachments/assets/af74fe50-76fb-4221-91b1-de6daa5457bb" style="margin: 20px 0;" />

<!-- Remaining folder descriptions unchanged -->

<hr />

<h2 id="system-email-notifications">Outputs from System Email Notifications</h2>
<ul>
  <li>Consultation Confirmation – Sent after booking a consultation with doctor info, date, and session details.</li>
  <img width="450" height="400" alt="notification1" src="https://github.com/user-attachments/assets/a9fcd002-8b4f-4561-9440-d7e26c15caef" style="margin: 20px 0;" />

  <li>Therapy Session Reminders – Warns users before session start.</li>
  <img width="450" height="400" alt="image" src="https://github.com/user-attachments/assets/3e53f798-7678-42a3-8ba6-9e3c87971361" style="margin: 20px 0;" />
  <img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/9595182d-6bb7-4d2a-80db-8c0c8240a880" style="margin: 20px 0;" />

  <li>Donation Confirmation Email – Includes invoice, donor details, and case summary.</li>
  <img width="450" height="400" alt="notification2" src="https://github.com/user-attachments/assets/4ee23cac-b9a6-4ee8-9558-e1dded071fbc" style="margin: 20px 0;" />
  <img width="450" height="400" alt="invoicepdf" src="https://github.com/user-attachments/assets/45152e05-8533-4eb6-9382-856c747d71ba" style="margin: 20px 0;" />

  <li>Equipment Request Updates – Notifies users when NGOs claim or approve requests.</li>
  <img width="450" height="400" alt="image" src="https://github.com/user-attachments/assets/2bc0b75c-58d9-4d86-a5c3-a0b9c1669fe0" style="margin: 20px 0;" />
  <img width="450" height="400" alt="image" src="https://github.com/user-attachments/assets/41241514-6b89-4a7e-a76d-737c9662a0bf" style="margin: 20px 0;" />
</ul>

<hr />

<h2 id="api-documentation">API Documentation</h2>
<p>
Complete API reference including endpoints, parameters, authentication, and examples:
</p>
<ul>
  <li><a href="http://localhost:5000/api-docs/" target="_blank" rel="noopener noreferrer">
      Swagger UI (View API)
    </a>
  </li>
</ul>
<img 
  width="650" 
  height="400" 
  alt="apis" 
  src="https://github.com/user-attachments/assets/823f4858-ce2c-4390-af74-41bb509154d2"
  style="display:block; margin: 20px 0;" 
/>

<h2 id="uml-diagram">UML Diagram</h2>
<p>
Visual diagrams showing:
</p>
<ul>
  <li>System architecture</li>
  <li>Database entity relationships</li>
  <li>Workflow processes (donations, consultations, equipment requests)</li>
</ul>
<img width="600" height="1000" alt="healthPal_ERD" src="https://github.com/user-attachments/assets/92fded18-2f38-48ec-9af9-732a54337bc1" style="margin: 20px 0;" />
