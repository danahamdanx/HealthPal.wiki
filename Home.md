<h1>HealthPal Wiki</h1>

<h2>Introduction</h2>

<p>
HealthPal is a comprehensive healthcare management platform designed to connect patients, doctors, NGOs, donors, and medical services. 
Our primary goal is to build a scalable, secure, and modular backend that supports a wide range of healthcare-related operations 
— consultations, therapy sessions, equipment management, donations, NGO support, health articles, alerts, and more.
</p>

<p>
HealthPal uses a layered architecture, applying the Model–View–Controller (MVC) pattern along with a dedicated Service Layer. 
This approach ensures clear separation of responsibilities and improves maintainability:
</p>

<ul>
  <li><strong>Controllers</strong> manage incoming HTTP requests and route workflow.</li>
  <li><strong>Services</strong> contain independent business logic and execute operations between controllers and database models.</li>
  <li><strong>Models</strong> represent the database structure and define data handling logic.</li>
</ul>

<p>
This architecture results in a clean, modular, and easily extendable backend. The service layer encapsulates business logic, making it possible 
to update features without affecting unrelated components.  
All features are exposed through <strong>RESTful APIs</strong>, allowing seamless integration with any frontend or external systems.
</p>

<hr />

<h2>File Structure</h2>

<p>Here is the detailed structure used for the HealthPal backend:</p>'
<img width="371" height="590" alt="file struct" src="https://github.com/user-attachments/assets/af74fe50-76fb-4221-91b1-de6daa5457bb" />


<h3>config</h3>
<p>
The <strong>config</strong> directory contains essential configuration files for server setup, database connections, and environment settings.
</p>

<ul>
  <li><strong>database.js</strong> – Establishes the PostgreSQL database connection using environment variables for security.</li>
  <li><strong>migrate.js</strong> – Runs database migrations to create or update tables needed for HealthPal’s functionality.</li>
  <li><strong>seed.js</strong> – Populates the database with initial records (e.g., roles, admin accounts, base medical categories).</li>
  <li><strong>dropTables.js</strong> – Removes all tables. Useful during development resets.</li>
  <li><strong>clearRecords.js</strong> – Removes all data while keeping table structures intact.</li>
</ul>

<h3>models</h3>
<p>
Contains the data models responsible for interacting with the PostgreSQL database.  
Each model defines CRUD operations for entities such as:
</p>

<ul>
  <li>Users (admins, patients, doctors, NGOs, donors)</li>
  <li>Consultations & therapy sessions</li>
  <li>Donations & NGO aid cases</li>
  <li>Medical equipment and supply requests</li>
  <li>Health articles and public alerts</li>
</ul>

<h3>controllers</h3>
<p>
Controllers handle API requests and send appropriate responses.  
Each controller corresponds to a feature module (consultations, donations, equipment, alerts, users…).
Controllers remain lightweight because logic stays in services.
</p>

<h3>services</h3>
<p>
The business logic layer of HealthPal.  
Services perform complex operations such as:
</p>

<ul>
  <li>Validating and processing medical requests</li>
  <li>Assigning consultations and sessions</li>
  <li>Managing donations and NGO case updates</li>
  <li>Sending notifications</li>
  <li>Handling role-based access logic</li>
</ul>

<p>
This modular design ensures reusability and keeps controllers clean.
</p>

<h3>routes</h3>
<p>
Defines API endpoints and links each to a controller method.  
Routes serve as entry points for all client requests.
</p>

<h3>middleware</h3>
<p>
Handles authentication, authorization, and request validation.
</p>
<ul>
  <li><strong>authMiddleware.js</strong> – Validates user tokens, roles, and permissions.</li>
  <li><strong>errorHandler.js</strong> – Unified error response management.</li>
</ul>

<h3>utils</h3>
<p>
Utility functions used across the application, such as:
</p>
<ul>
  <li><strong>sendEmail.js</strong> – Sends automated notifications (appointments, alerts, donation receipts).</li>
  <li><strong>validators.js</strong> – Handles input validation rules.</li>
  <li>Date helpers, formatters, parsers.</li>
</ul>

<h3>images</h3>
<p>
Contains branding and documentation images, including health alerts visuals, logo assets, and workflow diagrams used in the Wiki or README.
</p>

<h3>.env</h3>
<p>
Stores environment variables such as database credentials and API keys (not committed to Git for security).
</p>

<h3>api.js</h3>
<p>
The main entry point of the server, responsible for:
</p>
<ul>
  <li>Initializing Express</li>
  <li>Registering middleware</li>
  <li>Loading routes</li>
  <li>Starting the application</li>
</ul>

<hr />

<h2>System Email Notifications</h2>

<ul>
  <li><strong>Consultation Confirmation</strong> – Sent after a consultation is booked, with doctor info, date, and session details.</li>
<img width="825" height="533" alt="notification1" src="https://github.com/user-attachments/assets/a9fcd002-8b4f-4561-9440-d7e26c15caef" />

  <li><strong>Therapy Session Reminders</strong> – Warns the user before session start.</li>
  <li><strong>Donation Confirmation Email</strong> – Provides invoice, donor details, and case summary.</li>
<img width="718" height="572" alt="notification2" src="https://github.com/user-attachments/assets/4ee23cac-b9a6-4ee8-9558-e1dded071fbc" />
<img width="882" height="768" alt="invoicepdf" src="https://github.com/user-attachments/assets/45152e05-8533-4eb6-9382-856c747d71ba" />

  <li><strong>Equipment Request Updates</strong> – Notifies users when NGOs claim or approve equipment requests.</li>
  <li><strong>Health Alerts</strong> – Sends critical community health notifications.</li>
</ul>

<hr />

<h2>API Documentation</h2>

<p>
For complete API reference including endpoints, parameters, authentication, and examples:
</p>

<ul>
  <li><strong>Postman Documentation:</strong> Available on your project workspace.</li>
  <li><strong>Swagger UI:</strong> Viewable after running the server (e.g., <code>node api.js</code>).</li>
</ul>

<p>Swagger provides interactive documentation with request/response samples.</p>

<img width="1383" height="856" alt="apis" src="https://github.com/user-attachments/assets/823f4858-ce2c-4390-af74-41bb509154d2" />

<h3>UML Diagrams</h3>
<p>
HealthPal includes UML diagrams illustrating:

![healthPal_ERD](https://github.com/user-attachments/assets/92fded18-2f38-48ec-9af9-732a54337bc1)



</p>

<ul>
  <li>System architecture</li>
  <li>Database entity relationships</li>
  <li>Workflow processes (donation, consultations, equipment requests)</li>
</ul>

<p>(Add your UML images in the Wiki "Images" folder and embed them.)</p>

