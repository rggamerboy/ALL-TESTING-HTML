RG GAMER BOY FF - Account Portal Update

Files:
- login.html: user account creation/login page. Keeps the existing Firebase project from your previous login.html.
- index.html: Admin Dashboard. Keeps the same Firebase project and existing loginSettings/current and loginReleases paths.

Deployment:
1. Replace the existing login.html with this login.html.
2. Replace the existing admin index.html with this index.html in the private admin location/repository.
3. Keep the user destination page named index.html in the user website root, as the login page continues to navigate to index.html after successful login. If your admin file is also named index.html, keep it in its separate admin repository/folder as it is now.

Important:
- Signup now signs the user out after account creation, so the user must log in with username/password before Continue.
- Firebase Authentication still uses the existing username-derived internal identifier. The site does not request a personal email address or profile photo. A fresh sign-in is required when returning to the login page.
- Phone, battery, storage, spin and storage-gift features have been removed.
- Update publishing and notices remain on loginReleases. Installation progress is retained; removed phone/storage deductions are not used.
- Privacy Policy and Terms of Service are included and can be edited in the Admin Dashboard.
- Protect the admin HTML and Firebase database write rules.
