# Supabase-only demo

1. Supabase project → SQL Editor → run:

   CREATE TABLE phishing_demo (
     id uuid DEFAULT gen_random_uuid() PRIMARY KEY,
     ip text,
     email text,
     password text,
     user_agent text,
     created_at timestamptz DEFAULT now()
   );

2. Settings → API → copy:
   - Project URL   (https://ethafkzmbiruxswggjqk.supabase.co)
   - Anon / Service key (eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImV0aGFma3ptYmlydXhzd2dnanFrIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NTYzOTgwNDgsImV4cCI6MjA3MTk3NDA0OH0.ep3ISrE5o-3S0ZGSjawZAtbY6ysOoSizmgUGHcJvOpw)
