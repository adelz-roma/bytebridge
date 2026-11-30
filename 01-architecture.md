# StackUp - Architecture (Member One)

## 1. Architectural layers and steps

StackUp is a website that helps Babcock students find storage spaces and arrange the movement of their belongings. We are using a **modular monolith**, meaning the backend will run as one application, but features like bookings and logistics will have their own sections.

The system will have these layers:

1. **Frontend:** The pages students, storage providers, logistics providers and admins use. We plan to build this with React.
2. **API and security:** Receives requests from the website, checks the user's identity and role, and validates the information sent.
3. **Backend logic:** Handles the actual work, such as checking space availability, calculating charges, creating bookings and updating requests.
4. **Data layer:** Saves accounts, storage spaces, bookings, payment records and logistics requests in PostgreSQL on Supabase.

### Example: how a student books a space

1. The student logs in and searches for a suitable storage space.
2. The frontend asks the backend for available spaces and prices.
3. After the student chooses a space and storage period, the backend checks that the details are correct and that space is still available.
4. The booking is saved as **pending** for the storage agency to review. Group requests can also be linked together, while each student keeps their own payment record.
5. When the agency approves the request, the student sees the payment instructions and submits payment evidence.
6. The agency verifies the payment before confirming the booking. The student can choose self-drop-off or request pickup.
7. The agency and logistics provider update the relevant statuses. At retrieval, the student can request delivery or collect the belongings personally.

The basic flow is: **Website -> API -> Backend -> Database -> Backend -> Website**.

## 2. Main backend components

- **Accounts and roles:** Registration, login and access for students, verified storage providers, logistics providers and admins.
- **Storage listings:** Agencies add their storage details, prices and available capacity. They can update availability.
- **Booking management:** Handles individual and group requests, durations, approvals and booking status. It must avoid accepting bookings beyond an agency's capacity.
- **Payments and receipts:** Records costs, payment evidence, verification status and receipts. The platform will not process card payments in this first version.
- **Logistics:** Handles optional pickup, delivery requests, provider acceptance and progress updates.
- **Verification and complaints:** Allows admins to review agencies and students to report issues with storage or delivery.
- **API checks and error handling:** Sends requests to the correct component, validates inputs and returns understandable responses.

All these components will be in the same backend project, not on separate servers.

## 3. Why we chose the technologies

**Node.js and Express.js:** They allow us to build the API using JavaScript. We have also practised Express routes and backend requests in class, so it is a reasonable starting point for the team.

**PostgreSQL and Supabase:** Bookings, users, agencies and payment records are connected. A relational database makes these records easier to link and check. Supabase will host PostgreSQL and provide authentication and private file storage for things like payment evidence.

**React:** We can reuse page components when building different dashboards for students, agencies and admins.

**Vercel and Render:** Vercel will host the React website, while Render will run the Node.js/Express backend. These are separate parts of the same system.

We will begin with the booking and storage features in our PRD. More advanced features like live tracking and in-app chat can come later.
