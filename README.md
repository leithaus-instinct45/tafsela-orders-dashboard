# Tafsela Graduation - orders dashboard

Password-protected, Arabic RTL dashboard that reads the Tafsela Graduation orders from a Google Apps Script web app and shows them in one place. Single static page, served by GitHub Pages.

- Data source: Apps Script web app bound to the sheet "Tafsela Graduation - Orders" (Leithaus Google account). GET <exec url>?token=... returns the orders as JSON.
- The password is checked by the endpoint, never stored in this page. A wrong or missing token gets {"ok":false,"error":"unauthorized"} and no data.
- Identity: Leithaus (dark base, sunrise gradient, "Out of the dark, Leithaus rose").

Deploy: push to main. Pages serves index.html from the repo root.
