Paddling Crew Manager

GitHub Pages deployment:
- Upload the contents of this folder to the root of your GitHub repository.
- Keep index.html, config.js, and the photos folder together.
- Enable GitHub Pages in repository Settings > Pages > Deploy from a branch > main > /(root).

Supabase:
- Uses the existing Supabase project via config.js.
- Coaches must have an Auth account and a row in public.coach_members.
- Initial roster seeds into public.athletes only when that table is empty.
- Initial athlete photos are served from the repository's photos/ folder.
- Newly uploaded photos are stored in the private athlete-photos bucket.

Important: Keep Supabase Row Level Security enabled. The browser uses only the publishable key; never add a service_role/secret key to this folder.
