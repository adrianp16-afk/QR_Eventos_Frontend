# QR_Eventos_Frontend
# QR Event Registration (Frontend)

Simple web interface built as part of our event-driven programming project. It allows event hosts to manage their events easily and lets guests confirm their attendance by scanning a QR code.

## What can you do here?

* **Host access:** Sign up and log in to manage your own events.
* **Event management:** Create events with a date, location, invitation image, and a maximum guest limit, as well as view or delete existing events.
* **Quick QR registration:** Creating an event generates a unique QR code; when a guest scans it, they open a public page to enter their full name as long as spots are still available.
* **Attendance tracking:** Hosts can check the registered guest list and see how many spots are left in real time.

## Technologies used

* Basic HTML5 and CSS3
* Vanilla JavaScript (Fetch API to connect with the backend and native browser alerts)

## How to run it locally

1. Clone this repository to your computer.
2. Make sure the backend server is running at `http://localhost:3000`.
3. Open `index.html` using the **Live Server** extension in Visual Studio Code (or by running `npx serve .` in your terminal).
