# Campus Queue – Queue Management System (CS3014 Phase 4)

live Figma File: 
https://www.figma.com/design/K8Frltn9j6GkyPea06eKUw/CS3014-Phase-4-%E2%80%93-Campus-Queue--Sections-5%E2%80%938-?node-id=1-2&t=Iyoo31Swj261VxnQ-1
Vercel link:
https://campus-queue-and-appointmentmanagem.vercel.app/

A working front end for the university queue and appointment system designed in Phases 1–3.
Students join service queues, track their token live, get notifications and book appointments. Staff call, complete and skip tokens.
The app is available in English and Urdu (right-to-left).

## Run it
No build step and no dependencies. Open `index.html` in a browser, or host the folder on any static host (for example GitHub Pages).
Local server: `python3 -m http.server 8000`, then open http://localhost:8000.

## Test logins (demo data only)
| Role | ID | Password |
|---|---|---|
| Student | `24F-1234` (Areeba) | `queue1234` |
| Student | `24F-0518`, `24F-0522`, `24F-0664` | `queue1234` |
| Staff (Fee Office) | `staff01` | `staff1234` |

"Forgot password?" accepts any correctly formatted ID and shows the confirmation message (no real email is sent).

## Opening hours
Offices open and close by the device clock: Fee Office 8:00 AM – 4:00 PM, Academic Office 9:00 AM – 3:00 PM, Admission Office 1:00 PM – 4:00 PM.
Outside those hours the Services screen shows "No services open right now." (booking an appointment still works).
For demos, use **Demo clock 10:30 AM** in the demo controls at the top of the page.

## The queue is live
Because there is no real office behind the app, a simulation stands in for it: every 15 seconds tokens are called, completed or skipped and new students arrive, so *people ahead* and *estimated wait* keep changing. When you reopen the app after time away, the queue catches up. Your own token is called in turn, and you get a notification when your turn is almost here, when it is your turn and when you are served. The Fee Office simulation pauses while a staff member is active.

## Try the main flows
1. **T1 Join a queue:** Get Started, tick consent, log in, open an office, Join Queue, choose a reason, Confirm. Watch *people ahead* fall.
2. **T2 Book an appointment:** Services, open an office, Book Appointment, pick a date and time, Confirm. Friday is fully booked to show the empty state.
3. **T3 Staff queue control:** log in as `staff01`, Complete the current token, Call Next, Skip (with confirmation), Close Service, Daily Summary.
4. **Two tabs:** the login is per tab, so you can be a student in one tab and staff in another; both share the same queue.
5. **Urdu:** switch language on the first screens or in Settings; every screen, message, FAQ answer and time changes.

## Demo controls (top of page, not part of the app design)
Demo clock, simulate offline, simulate server error, expire session, reset demo data. They exist so the hours rule and the offline, error and session-expired states can be shown on camera.

## Rules implemented
One active token per student; estimated wait = people ahead × 3 minutes; Join Queue only while an office is open; Call Next is disabled while a student is being served; Skip, Close Service and Cancel Token ask for confirmation; Complete, Skip and joining offer Undo for 8 seconds.

## Limitations (Phase 4)
Data lives in the browser (`localStorage`), so there is no real back end, no real-time sync between devices, no real email and no server-side validation. Appointment cancellation is not built. Device notifications need browser permission and HTTPS.

## Credits
Fonts: Inter and Noto Nastaliq Urdu (Google Fonts, OFL). No icon libraries or stock photos are used.

## Who built what
Fill in before submission: member names, roll numbers and contributions. AI assistance (Claude, Anthropic) is declared in the report, Section 1.
