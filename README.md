# MediLink

Keep your medical records in one place and share them with a doctor through a link. A hackathon project.

**[Demo](https://byte-me.vercel.app)**

## What it does

- **Records:** upload PDFs and images, each with a name and a date.
- **Sharing:** a link opens your records in a separate view.
- **Notes:** notes can be kept with each record.
- **Assistant:** a chatbot answers short health questions, using the age, weight, height and blood group from your profile.

This is a prototype. Records are stored at public file addresses, so don't upload real medical documents.

## Built with

Next.js, TypeScript, Supabase (database and files), Clerk (accounts), OpenAI and Tailwind CSS.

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
