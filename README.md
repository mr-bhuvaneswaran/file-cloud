# File Cloud

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)

A small Google Drive style app. Sign up, make folders, upload files, preview them in the browser, rename and delete them.

**[Open the live site](https://file-cloud-ten.vercel.app)**

Built with Next.js (App Router), React, TypeScript, Tailwind CSS and Supabase.

## What it does

- **Accounts:** sign up and log in with Supabase Auth, with live checks on the email and password fields.
- **Folders:** nested folders with a breadcrumb trail.
- **Uploads:** drag and drop, up to 5 files at a time, 10 MB each. Images, PDFs, text and video only.
- **Private previews:** files are opened through signed links that expire after an hour.

## How it works

```mermaid
flowchart LR
  B[Browser, React] -->|who is signed in| A[Supabase Auth]
  B -->|the files| S[Private storage bucket]
  B -->|names, folders, owner| P[(Postgres: files)]
```

- Each upload is saved under `<user id>/<folder>/<name>_<timestamp>`, so two files with the same name never overwrite each other.
- Files and folders share one `files` table. `parent_id` points to the folder a row sits in, which is all the nesting needs.
- The browser talks to Supabase directly, so row-level security in Postgres is what keeps one person's files away from another's. The app only ever holds the public key.

The main screen is `src/components/drive/DriveExplorer.tsx`.

## Run it

1. Create a Supabase project and a **private** storage bucket named `user-files`.
2. Run this in the Supabase SQL editor:

   ```sql
   create table files (
     id uuid primary key default gen_random_uuid(),
     name text not null,
     type text not null check (type in ('file', 'folder')),
     user_id uuid not null references auth.users (id),
     parent_id uuid references files (id) on delete cascade,
     mimetype text,
     size int,
     url text,
     created_at timestamptz default now()
   );

   alter table files enable row level security;

   create policy "Own rows only" on files
     for all to authenticated
     using (auth.uid() = user_id)
     with check (auth.uid() = user_id);

   create policy "Own files only" on storage.objects
     for all to authenticated
     using (bucket_id = 'user-files' and (storage.foldername(name))[1] = auth.uid()::text)
     with check (bucket_id = 'user-files' and (storage.foldername(name))[1] = auth.uid()::text);
   ```

3. Add a `.env.local` file:

   ```
   NEXT_PUBLIC_SUPABASE_URL=...
   NEXT_PUBLIC_SUPABASE_ANON_KEY=...
   ```

4. Start it:

   ```bash
   npm install
   npm run dev
   ```

## What I would do next

- Move uploads to the server. `src/app/api/upload/route.ts` is a first draft of that and isn't used yet, because it still has to read the signed-in user from the request.
- Remove a deleted folder's files from storage, not only its rows.
- Add tests for the upload rules.

## License

MIT
