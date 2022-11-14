Pseudo code for Redux store state

```js
store = {
  session: {
    user: {
        userData
        }
    },
  groups: {
    allGroups: {
      [groupId]: {
        groupData,
      },
    },
    singleGroup: {
      groupData,
      GroupImages: [imagesData],
      Organizer: {
        organizerData,
      },
      Venues: [venuesData],
    },
  },
  events: {
    allEvents: {
      [eventId]: {
        eventData,
        Group: {
          groupData,
        },
        Venue: {
          venueData,
        },
      },
    },
    singleEvent: {
      eventData,
      Group: {
        groupData,
      },
      Venue: {
        venueData,
      },
      EventImages: [imagesData],
    },
  },
  image: {},
  member: {
      allMembers: {
          memberId: {
              memberData
          },
      },
      status: [statusData]
  },
  attendee: {
      allMembers: {
          memberId: {
              memberData
          },
      },
   },
};
```