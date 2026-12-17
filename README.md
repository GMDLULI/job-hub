# Pandapreneur

An affordable alternative to a full website for entrepreneurs. Pandapreneur gives small business owners and service providers a professional online presence, with discoverable profiles and a simple way for customers to get in touch, without the cost and complexity of building and maintaining their own site.

> Formerly known as **ServeLink**.

## Why Pandapreneur?

Many entrepreneurs, especially in underserved communities, can't afford a custom website or the time to manage one. Pandapreneur lowers that barrier so they can be found online, show what they offer, and receive enquiries directly.

## Features

- **Provider profiles**: entrepreneurs list their services and business details on the platform
- **Multi-step provider sign-up**: a guided onboarding flow for new providers
- **Live data**: real-time data hooks backed by Supabase (migrated from static JSON)
- **Authentication**: secure sign-up and login via Supabase Auth
- **Row Level Security**: data access controlled with Postgres RLS policies
- **File storage**: images and assets handled through Supabase Storage
- **Email contact**: enquiries delivered via Resend, triggered from Supabase Edge Functions
- **Responsive UI**: styled-components with responsive breakpoints for mobile and desktop

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React, styled-components |
| Routing | React Router v6 (with hash-scroll utilities) |
| Backend | Supabase (Auth, Postgres + RLS, Storage, Edge Functions) |
| Email | Resend |

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm or yarn
- A [Supabase](https://supabase.com) project
- A [Resend](https://resend.com) account and API key

### Installation

```bash
git clone https://github.com/<your-username>/pandapreneur.git
cd pandapreneur
npm install
```

### Environment variables

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=your-supabase-project-url
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

Set the Resend key as a secret for your Edge Function (never commit it):

```bash
supabase secrets set RESEND_API_KEY=your-resend-api-key
```

> If you're using Create React App instead of Vite, use the `REACT_APP_` prefix instead of `VITE_`.

### Run locally

```bash
npm run dev
```

The app will be available at `http://localhost:5173`.

## Backend Setup

1. **Database**: create the provider tables in your Supabase project and enable Row Level Security on each.
2. **RLS policies**: add policies so providers can only modify their own records, while public profile data is readable by visitors.
3. **Storage**: create a bucket for provider images with matching access policies.
4. **Edge Functions**: deploy the contact function that sends email through Resend:

   ```bash
   supabase functions deploy send-contact-email
   ```

## Project Structure

```
src/
├── components/     # Reusable UI components
├── pages/          # Route-level pages
├── hooks/          # Real-time Supabase data hooks
├── utils/          # Helpers (e.g. hash-scroll)
├── styles/         # Theme and breakpoints
└── lib/            # Supabase client setup
supabase/
└── functions/      # Edge Functions
```

Adjust this to match your actual folder layout.

## Roadmap

- [ ] Provider dashboard for managing profiles and enquiries
- [ ] Search and filtering by service category and location
- [ ] Customer reviews and ratings
- [ ] Analytics for providers

## Contributing

Contributions, issues, and feature requests are welcome. Fork the repo, create a feature branch, and open a pull request.

## Author

**Gugulethu**, Junior Front-End Developer, Johannesburg, South Africa

## License

Add your chosen license here (e.g. MIT).
