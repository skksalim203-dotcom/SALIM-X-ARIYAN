# SALIM X ARIYAN — secured build

A refreshed build of the supplied SALIM/JXE BR Glory project. Existing protocol modules, generator modules, templates, assets, and deployment files are retained.

## Branding
- Display brand: **SALIM X ARIYAN**
- TikTok: **@salimbaby00** — https://www.tiktok.com/@salimbaby00
- WhatsApp: **01987408980** — https://wa.me/8801987408980

## Run
1. Install Python 3.10+.
2. Install dependencies: `pip install -r requirements.txt`
3. Set a strong `ADMIN_PASSWORD` environment variable before deployment. Do not use the development default `SALIM` on a public server.
4. Run: `python app.py` (or `python main.py`).
5. Open `/` and sign in. The built-in owner login username is `admin`; the password is the value of `ADMIN_PASSWORD` (development fallback remains configured by ADMIN_PASSWORD).
6. Users are created by the owner in the Admin Panel. Public registration is disabled.

## Security changes in this build
- Login and dashboard routes require an authenticated session; the admin panel requires an admin session.
- Missing usernames/passwords cannot authenticate.
- Public self-registration is disabled.
- Administrative APIs and global account-management APIs require admin privileges.
- User dashboard stats, state, team lists, history, and squad details are scoped to the logged-in user's owned guild/team records. New generated team records carry their owner username.
- Master Control API and Admin Panel controls support a persistent MASTER OFF state. When switched OFF, account workers and the active generation task are cancelled and new launches are blocked. Only the original owner account (`admin`) can switch it ON.
- Session cookies are HttpOnly and SameSite=Lax; Secure is enabled automatically when served over HTTPS.

## Important migration note
Legacy team JSON files that do not contain `owner_username` are not exposed to ordinary users; they remain visible to admins. This avoids guessing ownership and accidentally exposing another user's data. If a legacy team belongs to a specific user, an admin should assign its `owner_username` explicitly in that team's JSON file.

## Deployment
Use the included `Procfile` on platforms that support it. Set `ADMIN_PASSWORD` to a long unique secret and use HTTPS. The project stores sessions in process memory; for multi-worker deployments, use a shared session store before enabling multiple app workers.
