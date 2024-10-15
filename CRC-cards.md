![](https://github.com/CMPUT301F24quokka/quokka-event/blob/8a6ee98e96c952a0ada8cbf28394473558a6b906/CRC%20cards/301_CRC.drawio.svg)

# CRC cards basic idea
### Credits: Simon Nakatsu, Ben Kelati, Soaiba Nur
## **Classes**
## * Entrant, Organizer, and Admin are individual classes that can track and manage events with varying level of permissions.
## * Events are classes that carry details of the event (Title, Date, QR code, etc.) and have Waitlist and Entrant list to keep track of entrants who have been joined the waitlist and those who have been selected.
## * Waitlist holds the entrants who have joined the waitlist for an event
## * Entrant List holds the entrants who have been selected by the lottery and keeps track of who signed up or who declined the sign up.
## * Waitlist Sign up - To allow people to join a waitlist for an event
## * Event Sign up - Allows entrants who were selected to sign up to confirm or cancel the event
## * Lottery - The lottery system to select waitlisted users
## * Facility - Keep details of a facility (location, name, photo, etc.). Let admins be able to delete a facility
## * QR Code Generator - A class to generate a qr code for an event to be used by organizers.
## * QR Code - Store details of a QR Code to be stored in the cloud
## * Calendar - A calendar system to keep track of multiple events for organizers and entrants that they are participating in.
## * Notification System - A system to send and receive notifications for Organizers and Entrants.
## * Profile System - A class to manage a profile, allows users to upload photos and details. Used for Organizer and Entrant
## * Map - A class to verify an entrant's geolocation.
## * Firebase - Database to store information about events and users.