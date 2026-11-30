## **02-Architecture**

1. #### Shape-Of-System Decision

Our group has decided to use a Modular Monolith Architecture for the platform. This basically means that the website will operate as one complete system, but its main functions will be organized into different sections, such as accounts, storage listings, bookings and logistics.

Students, storage providers, logistics personnel and administrators will all have access to the website, but each of them will have different features depending on their roles.

We all came up with this approach because the platform is starting with Babcock University as our case study, so we do not need a complicated system at the beginning. It will be easier and also less expensive to develop, manage and maintain as one system. If the platform grows in the future, more features can be added or separated when necessary.

#### **2. Database Decision and Hosting**

We have chosen **PostgreSQL** as the database for the platform. It can store information like student accounts, storage providers, available spaces, bookings, payment records and logistics requests.

We plan to use **Supabase** to host and manage the database online. We also plan to use Supabase Auth for registration and login, instead of using Firebase Authentication with a different database. This will reduce the number of services we need to manage.

We chose PostgreSQL because the platform has different types of information that need to be properly connected and organized. For example, a student can have several bookings, and each booking is connected to a particular storage provider and possibly a logistics request. A relational database will help us organize all these records properly and make them easier to manage.

#### **3. What to Buy and What to Build**

##### What We Plan to Buy or Use:

* **Domain Name**: We will get a domain name for the website so users can easily access it. We can use a free hosting link during development.
* **Web Hosting**: We plan to use **Vercel** to host the website and make it available online. The **Node.js and Express** backend will be hosted separately on **Render**.
* **Database Hosting**: We will use **Supabase** to manage the database, user login and storage of uploaded files where needed.
* **Payment Services**: For the first version, students will submit payment evidence and the storage agency will confirm payment. We can consider **Paystack** later if we decide to accept online payments directly.

##### What We Plan to Build:

* **User Account System**: Registration and login pages for students, storage providers and logistics personnel, with different access based on their roles.
* **Storage Listings**: Storage providers can upload details of their available spaces, prices and locations.
* **Booking System**: A feature that allows students to search for and book suitable spaces, including group bookings.
* **Logistics System**: A feature that allows students to request pickup or delivery of their belongings, or choose self drop-off and collection where available.
* **User Dashboards**: Dashboards where students, storage providers, logistics personnel and administrators can manage their activities.
* **Booking Updates**: A feature that allows users to check their booking status and receive updates.
* **Agency Verification and Complaints**: Administrators can review agencies, while students can report problems with storage or delivery.

We believe this approach will save development time and also reduce unnecessary work. It will allow us to focus more on the main purpose of the platform, which is helping students find storage spaces and arrange the movement of their belongings.
