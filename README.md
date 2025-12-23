# Vibe Coders Template

A beginner-friendly starter template for building web apps with AI coding assistants. Built with **Next.js**, **Supabase**, and **Tailwind CSS**.

---

## What You'll Need

Before starting, install these two things:

### 1. Node.js

Node.js runs JavaScript on your computer.

1. Go to [nodejs.org](https://nodejs.org/)
2. Download the **LTS** version (the big green button)
3. Run the installer, click "Next" through everything

**Verify it worked:** Open Terminal (Mac) or PowerShell (Windows) and type:
```bash
node --version
```
You should see a version number like `v20.x.x`.

### 2. Docker Desktop

Docker runs the local database on your computer.

1. Go to [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/)
2. Download for your operating system
3. Run the installer
4. **Open Docker Desktop** and leave it running in the background

**Verify it worked:**
```bash
docker --version
```
You should see a version number.

> ⚠️ **Important**: Docker Desktop must be running whenever you work on this project.

---

## Getting Started

### Step 1: Download the Project

Open Terminal (Mac) or PowerShell (Windows), navigate to where you want the project, and run:

```bash
# Clone the repository (replace with your repo URL)
git clone <your-repo-url>

# Go into the project folder
cd vibe-coders-template

# Install dependencies (this may take a minute)
npm install
```

### Step 2: Start Supabase Locally

Supabase provides your database and user authentication. We'll run it locally on your computer.

```bash
# Initialize Supabase in this project (only needed once)
npx supabase init

# Start Supabase (first time takes 5-10 minutes to download)
npx supabase start
```

When it finishes, you'll see output like this:

```
         API URL: http://127.0.0.1:54321
     GraphQL URL: http://127.0.0.1:54321/graphql/v1
  S3 Storage URL: http://127.0.0.1:54321/storage/v1/s3
          DB URL: postgresql://postgres:postgres@127.0.0.1:54322/postgres
      Studio URL: http://127.0.0.1:54323
        anon key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
service_role key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Keep this output!** You'll need these values in the next step.

> 💡 **Tip**: You can always get these values again by running `npx supabase status`

### Step 3: Set Up Environment Variables

Environment variables are settings your app needs to run. We keep them in a special file that doesn't get shared publicly.

1. Create your environment file:
```bash
cp .env.example .env.local
```

2. Open `.env.local` in your code editor and fill in the values from Step 2:

```env
# Database connection (use the "DB URL" from supabase start)
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:54322/postgres

# Supabase API (use the "API URL" from supabase start)
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321

# Supabase key (use the "anon key" from supabase start)
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...paste-your-full-key-here

# Your app's URL (keep this as-is for local development)
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

### Step 4: Create the Database Tables

Push the database schema (table definitions) to your local database:

```bash
npm run db:push
```

You should see output confirming the tables were created.

### Step 5: Start the App

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. You should see your app running! 🎉

---

## Daily Development Workflow

Every time you work on this project:

1. **Make sure Docker Desktop is running** (check for the whale icon in your menu bar/system tray)
2. **Start Supabase**: `npx supabase start`
3. **Start the app**: `npm run dev`

When you're done for the day:
- Stop the app: Press `Ctrl+C` in the terminal
- Optionally stop Supabase: `npx supabase stop` (your data is saved)

---

## Useful Tools

### View Your Database

Supabase Studio is a visual tool to see and edit your database:

**Open**: [http://localhost:54323](http://localhost:54323)

Here you can:
- Browse your tables and data
- Add, edit, or delete rows
- Run SQL queries

### Check Your Email (for Login Links)

When testing login, the magic link emails are captured locally:

**Open**: [http://localhost:54324](http://localhost:54324) (Inbucket email viewer)

---

## Common Commands

| Command | What it does |
|---------|--------------|
| `npm run dev` | Start the app |
| `npm run build` | Build for production |
| `npx supabase start` | Start the local database |
| `npx supabase stop` | Stop the local database (keeps data) |
| `npx supabase status` | Show local Supabase URLs and keys |
| `npm run db:push` | Update database with schema changes |
| `npm run db:studio` | Open Drizzle Studio (another database viewer) |

---

## Project Structure

Here's what the main folders do:

```
├── app/                 # Your app's pages and logic
│   ├── (protected)/     # Pages that require login (dashboard, etc.)
│   ├── auth/            # Login and signup pages
│   ├── lib/             # Supabase client utilities
│   └── page.tsx         # Home page (landing)
├── components/
│   ├── ui/              # shadcn/ui components (button, card, input, etc.)
│   └── header.tsx       # Navigation header
├── db/
│   └── schema.ts        # Database table definitions
└── public/              # Static files (images, etc.)
```

---

## How Authentication Works

This template supports **two authentication methods**:

### Email & Password
1. User signs up with email and password
2. They confirm their email (check Inbucket locally)
3. They can then log in with their credentials

### Magic Link (passwordless)
1. User enters their email
2. They receive an email with a login link
3. Clicking the link logs them in

In local development, all emails go to Inbucket at [http://localhost:54324](http://localhost:54324).

---

## Troubleshooting

### "Docker is not running"

Make sure Docker Desktop is open and running. Look for the whale icon in your menu bar (Mac) or system tray (Windows).

### "Cannot connect to database"

1. Check if Supabase is running: `npx supabase status`
2. If not running, start it: `npx supabase start`

### "supabase start" is taking forever

The first run downloads several GB of data. This is normal. Subsequent starts are much faster.

### "relation does not exist" error

Run `npm run db:push` to create the database tables.

### Login email not arriving

Check Inbucket at [http://localhost:54324](http://localhost:54324) - all local emails go there.

### Port already in use

Something else is using the port. Either stop that process or restart your computer.

---

## Ready for Production?

When you're ready to go live, you'll need a cloud Supabase project:

1. Create an account at [supabase.com](https://supabase.com)
2. Create a new project
3. Update `.env.local` with your cloud project's credentials
4. Deploy to [Vercel](https://vercel.com) or your preferred host

See the [Supabase docs](https://supabase.com/docs) for detailed deployment instructions.

---

## Learn More

- [Next.js Documentation](https://nextjs.org/docs) - Learn about the web framework
- [Supabase Documentation](https://supabase.com/docs) - Learn about the database and auth
- [Tailwind CSS](https://tailwindcss.com/docs) - Learn about styling
- [shadcn/ui](https://ui.shadcn.com/) - UI components used in this project
