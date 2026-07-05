# CanyonSoc

An independent community network for the people who live and work around the
Grand Canyon (South Rim). Profiles, friends, feed, photos, ride share,
marketplace, and real-time messages — plus live safety feeds (weather, NWS
alerts, AZ wildfire + flood, NPS park alerts & ranger night-sky events, the
Delaware North staff shuttle, and park buses).

Not affiliated with the National Park Service or any concessioner.

## How it works
- **Frontend:** one self-contained `index.html` (no build step). Hosted free on GitHub Pages.
- **Backend:** Supabase — auth (magic link), Postgres (RLS-enforced), storage, realtime. The publishable/anon key ships in-page by design; **RLS is the security boundary.**
- **Edge functions** (`supabase/functions/`): `nps` (holds the developer.nps.gov key server-side) and `admin` (moderation/roles).
- **Database:** the `canyonsoc-*.sql` files are the schema + setup source.

## Notes
- Intentionally **noindexed** — serves a ~100-mile-radius local audience, not the general public.
- Live safety data only — no placeholder/sample content, ever.

## Go live on the custom domain
Add a `CNAME` file containing `canyonsoc.com`, point Namecheap DNS (4 GitHub apex A records + `www` CNAME → `elifterminal.github.io`), set the domain in Settings → Pages, enable Enforce HTTPS. In Supabase → Auth → URL Configuration set Site URL to `https://canyonsoc.com/` and add it to the allowed redirect list (keep the old github.io URL during transition).
