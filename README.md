# My Jar

Liam's savings app. Static site (GitHub Pages) backed by the `liam-savings` Supabase project.

- `index.html`: the whole app (Liam's view and Dad's view, picked by login)
- Balance comes from Mercury through the `mercury-balance` edge function (read-only token, checked every 4 hours)
- No passwords or private keys live in this repo. The Supabase key here is the public one; row-level security protects the data.
