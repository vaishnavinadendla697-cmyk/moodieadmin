# MoodieFoodie ADMIN app (deploy this as its own project)

Your admin page. It stores no data: every screen and button works on the live data of the **MoodieFoodie USER app** (the other zip),
so free sign-ups, user details, payments, Premium users and revenue are always up to date.

## Deploy (GitHub + Render)
Deploy the USER app first, then:
1. Upload this folder's contents to a PRIVATE GitHub repo (`settings.env` is ignored on purpose).
2. Render: New > Web Service > pick the repo. Build `npm install`, Start `npm start`.
3. Environment variables on Render:
   - `ADMIN_PASSWORD`: the password for this admin page (long and unique)
   - `USER_API_URL`: the address of the user app, for example `https://moodiefoodie.onrender.com`
   - `ADMIN_API_KEY`: EXACTLY the same value you set in the user app
4. Open the admin address and log in. The header shows **Linked ✓** when it is connected. If not, a red banner explains why
   (wrong address, wrong key, or the user app is asleep or down).

## Run on your own computer
Start the user app first, then run `start.bat` (Windows) or `./start.sh` and open http://localhost:3001.
Leave `USER_API_URL` and `ADMIN_API_KEY` empty locally (http://localhost:3000 and a built-in test key are used).
The admin password is printed in the server window; set `ADMIN_PASSWORD` in `settings.env` to keep one.

## What you can do
Payments: approve or reject UTR claims. Users: see every account, grant, extend or revoke Premium, reset a password, delete a user.
Search, filters and CSV export on both tabs.

## Notes
- Free plans sleep when idle; the first load after a while can take about a minute (data is not lost).
- This app works only together with the user app; it has nothing of its own to lose.
