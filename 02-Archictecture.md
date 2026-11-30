## **02-Archictecture**



1. #### Shape-Of-System Decision

Our group has decided to use a Modular Monolith Architecture for the platform. This basically means that the website will operate as one complete system, but its main functions will be organized into more sections.



Students, Storage providers and Logistics personnel will all have access to the website, but each of them will have different features depending on their roles.



We all came up with this approach because the platform is starting with Babcock University as our case study, so we do not need a complicated system at the beginning. It will be easier and also less expensive to develop, manage and maintain as one system. If the platform grows in the future, more features can be added or separated when necessary.



#### **2. Database Decision and Hosting**

We have chosen **PostgreSQL** as the database for the platform. It can store information like student accounts, storage providers, available spaces, bookings, payments records and logistics requests.



We have plan use **Supabase** to host and manage the database online. This will allow the website to access its data without the team having to set up and maintain a separate database server.

&#x20;

We chose PostgreSQL option because the platform has different types of information that need to be properly connected and organized. For example, a student can have several bookings, and each booking is connected to a particular storage provider and possibly a logistics request. A related database will help us to organize all the records properly and make them easier to manage.



#### **3.What to Buy and What to Build**

##### What We Plan to Buy or Use:

* **Domain Name**: We will get a domain name for the website so users can easily access the website.
* **Web Hosting**: We plan to use **Vercel** to host the website and to also make the platform available online.
* **Database hosting**: We will use **Supabase** to manage the database hosting and management.
* &#x20;**Payment Services**: We decided to use **Paystack** for handling online payments and for storage bookings and logistics services.



##### What We Plan to Build:

* **User Account System**: A registration for the students registration and login page.
* **Storage listings**: Storage listings is where storage providers can upload details of their available spaces, prices and locations.
* **Booking system**: A feature that allows students to search and book their suitable spaces.
* **Logistics System**: A feature that allows students to request for pickup and or delivery of their belongings.
* **Users Dashboards**: A user dashboard where students, storage providers and logistics personnel can manage their activities.
* **Booking Updates**: This is also a feature that allows users to check the condition of their booking management and status updates.



We believe this approach will save development time and also reduce unnecessary work. It will allow us to focus more on the main purpose of the platform, which is helping students find storage spaces and arrange the movement of their belongings.

