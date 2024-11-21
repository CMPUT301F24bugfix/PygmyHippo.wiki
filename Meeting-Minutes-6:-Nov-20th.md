Current chair: James -> Next Chair: Katharine

Current minutes: Katharine -> Next minutes: Griffin

### Attendance
- [x] James
- [x] Kori
- [x] Katharine
- [x] Avreet
- [x] Griffin

### Upcoming deadlines
- Project Part 4: Dec 2nd

### Topics
- What has everyone done so far?
- Sprint retrospective
- Test Criteria (What do we test?)
- Presentation
- Fragment Refactoring
- Goals for this sprint.
- Next meeting (where+when)

### Topics Covered
- What has everyone done so far?
-- Kori - over reading weeks - my events and filtering, deleting profile picture user story completed, geolocation user story for user location, javadocs - ask alex if class names can be the same in different files?, ppt
-- James - test, dependencies - decided against it, no pr yet but a lot of work on testing and dependencies bug, ppt
-- Katharine - ppt, no pr yet but almost for accepting waitlist for user
-- Griffin - refactored database, pr for updating image for organizer on their events, ppt
-- Avreet - fcm notification token, notifications is not working so it will be handed off to james
- Sprint retrospective
-- Kori - 
-- James - 
-- Katharine - 
-- Griffin - 
-- Avreet - working on other user stories, notification passed deadline, UI testing? TODOs?
- Test Criteria (What do we test?)
-- what should we test for, navigation?? etc
-- more verbose the better
-- firebase testing cant do through unit testing, but should test navigation.... etc
-- ask alex - need firebase testing? discussion forum - do not do it but do we need it??
-- need intent and unit testing, make toast when database is updated??, need firebase testing :( apparently... mocking testing 
-- text fields, nav, buttons priority testing
- Test
-- should look like - ActivityScenarioRule - need nav controller rule
-- flag for using firebase in accountDB and navigation??
-- from james:
--- DO NOT CHANGE DEPENDENCIES IN TOGGLE FILE, DO NOT UPDATE ESSPRESSO
- UI test
-- NOW: use intents (now navigations work) - look at create intent in alleventsfragmenttest, and change role to whatever is tested, make a dummy account, listen for onactivity and navigate to fragment to be tested and pass navargs, test like normal, disable navigation with useNav = false;
-- bottom up testing - test fragments to navigation
- Presentation
-- phones to be loaded with the proper version
-- speak on the slides you did/stuff you worked on
- Fragment Refactoring
-- too much work? only if alex requests
- Goals for this sprint.
-- NEED TO GET 2/3 THIS WEEK 
-- SHOULD GET CODE BASE DONE ALL THIS WEEK
-- update uml 
-- update pr requirements - one approval only, crc and uml required still, tests needed, anyone can merge
-- ask alex about javadocs
-- ask alex about upload/updating profile
-- kori will wokr on dialog
-- roles and permissions - taking away these things?
- Next meeting (where+when)
-- katharine is chair, griffin is minutes
-- before lab, tbd

 