API routes used to interact with the database
[more in details](https://github.com/Winnie-1201/Meet-a-Group/tree/master/backend#api-documentation)

# API Endpoints

## Session
* GET /api/session - Get the current login user
* POST /api/session - Log in a user
* POST /api/users - Sign up a user

## Groups
* GET /api/groups - Get all groups
* GET /api/groups/current - Get all Groups joined or organized by the Current User
* GET /api/groups/:groupId - Get details of a Group from an id
* POST /api/groups - Creates and returns a new group
* POST /api/groups/:groupId/images - Add an Image to a Group based on the Group's id
* PUT  /api/groups/:groupId - Updates and returns an existing group
* DELETE /api/groups/:groupId - Deletes an existing group

## Venues
* GET /api/groups/:groupId/venues - Get All Venues for a Group specified by its id
* POST /api/groups/:groupId/venues - Create a new Venue for a Group specified by its id
* PUT /api/venues/:venueId - Edit a Venue specified by its id

## Events
* GET /api/events - Get all events
* GET  /api/groups/:groupId/events - Get all Events of a Group specified by its id
* GET /api/events/:eventId - Get details of an Event specified by its id
* POST  /api/groups/:groupId/events - Create an Event for a Group specified by its id
* POST /api/events/:eventId/images - Add an Image to a Event based on the Event's id
* PUT /api/events/:eventId - Edit an Event specified by its id
* DELETE /api/events/:eventId - Delete an Event specified by its id

## Memberships
* GET /api/groups/:groupId/members - Get all Members of a Group specified by its id
* POST /api/groups/:groupId/membership - Request a Membership for a Group based on the Group's id
* PUT /api/groups/:groupId/membership - Change the status of a membership for a group specified by id
* DELETE /api/groups/:groupId/membership - Delete membership to a group specified by id

## Attendees
* GET /api/events/:eventId/attendees - Get all Attendees of an Event specified by its id
* POST /api/events/:eventId/attendance - Request to Attend an Event based on the Event's id
* PUT /api/events/:eventId/attendance - Change the status of an attendance for an event specified by id
* DELETE /api/events/:eventId/attendance - Delete attendance to an event specified by id

## Images
* DELETE /api/group-images/:imageId - Delete an Image for a Group
* DELETE /api/event-images/:imageId - Delete an Image for an Event

## Query
* GET /api/events - Add Query Filters to Get All Events




