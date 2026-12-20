# Doctors Appointment Platform

A full-stack web application that connects patients with doctors. Patients can browse verified doctors by specialty, book appointment slots using credits, and meet their doctor over a secure video call. Doctors manage their availability and earnings, and admins verify doctors and process payouts.

## Features

### Patients
- Sign up / sign in with Clerk authentication
- Browse doctors by specialty
- View a doctor's available time slots and book an appointment
- Credit-based payments with subscription plans (pricing page)
- Manage upcoming appointments, cancel, and join the video consultation

### Doctors
- Onboarding with specialty, experience, and credentials
- Verification flow before going live on the platform
- Set and manage availability slots
- View appointments, add notes, and mark them as completed
- Earn credits per appointment and request payouts

### Admins
- Review and approve / reject doctor verification requests
- Manage doctors and their verification status
- Review and approve doctor payout requests

### Video Consultations
- One-to-one video calls between patient and doctor powered by Vonage Video API

## Tech Stack

- **Framework:** Next.js 15 (App Router, Server Actions) and React 19
- **Styling / UI:** Tailwind CSS 4, shadcn/ui
- **Authentication:** Clerk
- **Database:** PostgreSQL (Neon) with Prisma ORM
- **Video:** Vonage Video API

## Data Model

Main Prisma models: `User` (roles: `UNASSIGNED`, `PATIENT`, `DOCTOR`, `ADMIN`), `Availability`, `Appointment`, `CreditTransaction`, and `Payout`.

## Getting Started

### Prerequisites
- Node.js 18+
- A PostgreSQL database (e.g. Neon)
- A Clerk application
- A Vonage Video API application

### Installation

```bash
git clone https://github.com/KamalJoshiDev/Doctors_Appointment.git
cd Doctors_Appointment
npm install
```

### Environment variables

Create a `.env` file in the project root:

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

DATABASE_URL="postgresql://user:password@host/dbname?sslmode=require"

NEXT_PUBLIC_VONAGE_APPLICATION_ID=your_vonage_application_id
VONAGE_PRIVATE_KEY=lib/private.key
```

Place your Vonage application private key at `lib/private.key`.

### Database setup

```bash
npx prisma migrate dev
```

### Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Scripts

| Command         | Description                  |
| --------------- | ---------------------------- |
| `npm run dev`   | Start the development server |
| `npm run build` | Create a production build    |
| `npm start`     | Run the production build     |
| `npm run lint`  | Run ESLint                   |

## Author

Made by Kamal Joshi
