**LAB -> Nov 20 Demo Notes:**
- Admin should also still be an entrant and an organizer, they should have the same landing page, but an additional button to switch to the admin side
- phone number is supposed to be optional, currently it is required
- need to have input validation (for example for email and phone number they need to be valid, email check: onecharacter@onecharacter.onecharacter
Phone check: limit to 10 digits)
- recommend an android phone for the final demo
- need to ensure you are only able to join an event once, currently we have duplicate events
- don’t display unjoined events
- an event has 4 lists, (waitlist, invited, accepted(must be invited first), cancelled(must be invited first)) 
- the canceled status is only for those who have joined the waitlist then won the lottery and declined the invitation (invited+declined = cancelled) 
- don’t need to show people who were in the waiting list then left
- For facility, make only the name mandatory. Currently the facility information is not saved if both fields are not filled. 
- Note: map is mandatory as a feature but optional as a field
- Editing an event isn’t a story, but we should be able to
- Also not a story, but you should be checking you are  not changing the event capacity and waitlist capacity while there are people accepted vs invited. 
- take meeting notes, both inside and outside the lab. Will be expected for part 4, not so much part 3. 

**LAB -> Nov 20 Scrum:**
Fixing the comments from the demo:
The rest of the week
- automatically generate the QR code when an event is made (Myla) 
- Sohan input validation (Sohan) 
- Admin should have the same landing page with an additional button (Simon)
- don’t display unjoined events (Soaiba) 
- Editing an event isn’t a story, but we should be able to (Sohan (not a priority))

To do this week (by the end of the weekend):
US 02.02.01 (Myla)
US 02.07.02 (Myla)
US 02.07.03 (Myla)
US 02.05.01 (Myla)
US 02.01.01 (Myla)
US 02.04.01 (Myla)
US 03.07.01 (Simon)
Create database queries for admin functionality (Siamon)
US 02.02.01 (Sohan, Daniel)
US 03.01.01 (Simon)
US 02.05.02 (Simon, Sohan)

Additional Notes:
- Need to update Soaiba
- Soaiba to assign herself to a couple user stories from the to-do list

**ADDITIONAL MEETING -> Nov 25 Meeting Minutes:**
What has been accomplished since last meeting:
- pfp generation is done
- edit event
- organizer can view waitlist
- fixes applied from last meeting
- deletion of events
- onboarding of new member
- able to upload poster, need to figure out how to store itnotifications are started need to debug

Until Wednesday:
- Simon: facilities, storing images in the database
- Myla: Organizer sending notifications
- Daniel: pfp, storing images in the database
- Soaiba: Entrant notifications
- Sohan: Map of where entrants are from
- Sridhar: pls let us know what you can/want to work on of the stories remaining. If you can’t find a story you can take pls work on UI tests until Wednesday.

**LAB -> Nov 27**
Meeting w Carlin:
- QR code should be made so that it will not link to the event anymore once scanned
- demo app for 4 mins, 2 mins for setup & questions
- present basic app functionality 
- junit tests should be for anything that is not ui or db related 
- ui tests should be more for functionality
- if the ui tests aren’t passing that’s okay, just make sure we have them 
- make sure to have parameter descriptions in the javadoc

**LAB -> Nov 27**
Scrum
What has been accomplished since last meeting
- Facility deletion
- Working on implementing lottery
- removing unjoined
- Testing
- Geolocation
- Organizer sending notifications
- Organizer viewing participants

What will be worked on before Sunday
- Daniel: image upload and storing, QR code fix
- Simon: lottery and cancel users that didn’t accept 
- Myla: fix static Invited, Accepted, Cancelled, Waiting, poster upload, QR code fix
- Soiaba: User end of notifications, tool bar fixes, populating the db with stuff for the presentation
- Sridhar: UML , javadocs, ui tests, input validation
- Sohan: Geolocation