# ReceiptGo

ReceiptGo is a web application for uploading receipt images, extracting receipt data with Google Gemini, and saving receipts to a PostgreSQL database.

## Features

- Upload receipt images (JPEG, PNG, WebP)
- Extract store name, amount, date, category, currency, and notes from receipt images
- Review and edit extracted data before saving
- View saved receipts
- Filter receipts by category and month
- Delete receipts
- Show spending charts

## Tech Stack

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS 4
- Prisma 7
- PostgreSQL
- Google Gemini API
- Vercel Blob for image storage
- Recharts

## Requirements

- Node.js 18 or newer
- A PostgreSQL database
- A Google Gemini API key
- A Vercel Blob read/write token

## Environment Variables

Create a `.env` file in the project root:

```env
DATABASE_URL="postgresql://..."
DIRECT_URL="postgresql://..."
GEMINI_API_KEY="your-gemini-api-key"
BLOB_READ_WRITE_TOKEN="your-vercel-blob-token"
```

Notes:
- `DATABASE_URL` is used by the application.
- `DIRECT_URL` is used by Prisma CLI commands.

## Setup

1. Install dependencies:

```bash
npm install
```

2. Generate the Prisma client and apply migrations:

```bash
npx prisma generate
npx prisma migrate dev
```

3. Start the development server:

```bash
npm run dev
```

4. Open `http://localhost:3000`.

## Scripts

- `npm run dev` - start the development server
- `npm run build` - build the application
- `npm run start` - start the production server
- `npm run lint` - run ESLint

## Project Structure

```text
src/
  app/
    api/
      extract/route.ts        # Extract receipt data with Gemini
      receipts/route.ts       # List and create receipts
      receipts/[id]/route.ts  # Get and delete a receipt
      upload/route.ts         # Upload receipt image
    upload/page.tsx           # Upload page
    page.tsx                  # Dashboard page
  components/                 # UI components
  lib/
    constants.ts              # Categories and formatting helpers
    gemini.ts                 # Gemini extraction logic
    prisma.ts                 # Prisma client
    upload.ts                 # Client upload helper
prisma/
  schema.prisma               # Database schema
```
