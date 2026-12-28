# MediLink

Keep your medical records in one place and share them with a doctor through a link. Built by two people for a hackathon in March 2024.

**[Demo](https://byte-me.vercel.app)**

> This is a prototype. Records are stored at public file addresses, so don't upload real medical documents.

[What we built](#what-we-built) · [Tech stack and why](#tech-stack-and-why) · [Decisions](#decisions-worth-explaining) · [Limits](#limits) · [Run it](#run-it-locally) · [Team](#team)

## The problem

Medical records end up as paper, photos and email attachments. At a new doctor, the patient has to find them all again. MediLink keeps them together and gives the doctor one link.

## What we built

```mermaid
flowchart LR
  P[Patient] --> A[Next.js app]
  A --> C[Clerk accounts]
  A --> S[(Supabase: records and files)]
  A --> L[Share link] --> D[Doctor reads and adds notes]
  A --> O[Assistant]
```

- **Records.** Upload PDFs and images, each with a name and date.
- **Sharing.** A link opens the patient's records in a separate view for the doctor.
- **Doctor's notes.** Whoever opens the link can add notes to a record, and the patient sees them.
- **Profile.** Age, weight, height and blood group are asked once, after sign-up.
- **Assistant.** A chatbot answers short health questions using that profile, and shows its reply as it is written.

## Tech stack and why

| Technology | What it does here | Why it fits |
|---|---|---|
| **Next.js, TypeScript** | Pages and API routes | One project for both, which saves time in a hackathon |
| **Supabase** | Database and file storage | Records need a table and a place for files, and one service has both. It also generates TypeScript types from the tables |
| **Clerk** | Accounts | Sign-up, sessions and account pages are ready-made, and login is a bad thing to rush |
| **React Query** | Loads and refreshes records | Handles loading states, and updates the list after an upload |
| **OpenAI, Vercel AI SDK** | Assistant | The SDK streams the reply, so a short wait feels shorter |
| **Tailwind CSS** | Styling | Fast to build with |

## Decisions worth explaining

- **One link for everything.** The patient shares once instead of sending files one by one. The cost is that any signed-in person who has the link can read the records.
- **The profile travels with the session.** It is also stored in Clerk, so the assistant gets it without another database request.
- **Accounts stay in step.** Clerk tells the app when a user is created or deleted, and the app updates its own table.

## Limits

- The doctor has to sign in before a link opens, because only two API routes are public.
- Share links don't expire and can't be switched off.
- Files have public addresses. Real use would need private storage and signed links.
- The test results table is a placeholder: values aren't read from the documents.

## Run it locally

Create `.env.local`:

```sh
NEXT_PUBLIC_SUPABASE_KEY=
NEXT_PUBLIC_OPENAI_API_KEY=
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
```

The Supabase project address is set in [`src/lib/supabase.ts`](src/lib/supabase.ts). Change it to yours. The tables are described in [`types/supabase-database.ts`](types/supabase-database.ts), and files go in a storage bucket named `records`.

```sh
npm install
npm run dev
```

`NEXT_PUBLIC_` variables are visible in the browser, so use an OpenAI key with a low limit and only on your own machine.

## Team

[shahpriyansh04](https://github.com/shahpriyansh04) and [Yugtgupta](https://github.com/Yugtgupta).
