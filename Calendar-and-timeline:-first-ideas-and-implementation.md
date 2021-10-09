This page presents the first ideas and the implementation of the calendar app featuring the "Week" and "Timeline" views.

The main idea is to allow  the infinitime firmware to be able to display events for the next 7 days when synchronized with a device capable of it.
For the proof of concept we implemented the functionality with a device running a fork of the Android application [Gadgetbridge](https://codeberg.org/Zorvalt/Gadgetbridge/commits/branch/debug-sync).

# UI
To presents the events, we thought of two distinct use cases.

## Timetable: Overview of the week
The goal of this view would be to easily and quickly have an overview of the coming week or be able to check availability of a time slot.

The first draft of UI suggest a timetable with a simple busy/available code. The table would be initialy empty and a block would be drawn to indicate the time slot contains an event. This can be later extended with different styles or colors, by example: to represent a category or event.

A very ugly attempt with flashy colors for debugging can be seen in the following picture. Sorry for the inversion between the "day" and "hours" axis. I do not have a better picture for now since the project has been on standby for months.
![timetable_debug](https://user-images.githubusercontent.com/1624057/136662196-3f3d10b5-6ee8-4d59-87bc-b7322abab96a.jpeg)

## Timeline: Event details (and more?)
The goal of this view is to allow the user to browse events and see their details. To that end, the first draft suggest a simple "scroll through all" kind of navigation.

The current proof-of-concept implementation displays a title and a time range.
![event_info](https://user-images.githubusercontent.com/1624057/136662430-2159cd6c-6da3-4501-8686-8883c666136e.jpeg)

Here, you can see paper mockups of something more complete. On the left, the app could indicate the day of the week. Of course, the date, time, title and description of the event. On the right, the user could see the number of events saved in the watch (kind of a scrollbar).
![event_details_mockup](https://user-images.githubusercontent.com/1624057/136662738-ee5ff3ce-a36e-47c3-8b57-13a1fb054c26.jpg)

### Extension
The timeline is a perfect place to display anything calendar related. The Pebble smartwatch was([is](https://rebble.io)) using a view similar to this proposal to display the weather, alarms and more. See this article from Hardwarezone [Pebble announces new Time smartwatch and Timeline interface](https://www.hardwarezone.com.sg/tech-news-pebble-announces-new-time-smartwatch-and-timeline-interface).

## Navigation
The first draft allows the user to navigate the views by swiping. It features a few with a help message. The stats screen now represents the timetable. This is an old picture...
![help](https://user-images.githubusercontent.com/1624057/136662909-9263da8d-2e7a-4aff-bbb9-ca76208b7540.jpeg)

Idea: The navigation could be also seen as tree. While the user swipes (up/down) through the events, swapping to the right would go to more details for the current event then swiping left would go back to the event list.

# Implementation
## WARNING
This documents an implementation from March 2021. It is certainly not up to date with the current mechanisms of Infinitime or Gadgetbridge.

The logic is split in four :
- Gadgetbridge manages the current states of the watch and instructs to add or remove events.
- An Infinitime BLE service reacts to those requests in the background
- An "event manager" stores the events (interface between the BLE service and the timeline app)
- Timeline app: An infinitime app that queries the event manager and displays the UI described above

## Synchronization
Gadgetbridge already has the feature for synchronizing calendar events. It just takes to implement to methods designed to handle insertion and deletion of events. Gadgetbridge remembers the state of the watch and manages everything.

### Gadgetbridge
To enable Gadgetbridge to use the correct BLE characteristic (think of it as a register or variable if you don't know about BLE), we need to specify their IDs. This was done [app/src/main/java/nodomain/freeyourgadget/gadgetbridge/devices/pinetime/PineTimeJFConstants.java#L39-L42](https://codeberg.org/Zorvalt/Gadgetbridge/src/branch/debug-sync/app/src/main/java/nodomain/freeyourgadget/gadgetbridge/devices/pinetime/PineTimeJFConstants.java#L39-L42)

Then, we implement the two methods `onAddCalendarEvent` and `onDeleteCalendarEvent` in [app/src/main/java/nodomain/freeyourgadget/gadgetbridge/service/devices/pinetime/PineTimeJFSupport.java#L414-L457](https://codeberg.org/Zorvalt/Gadgetbridge/src/branch/debug-sync/app/src/main/java/nodomain/freeyourgadget/gadgetbridge/service/devices/pinetime/PineTimeJFSupport.java#L414-L457)

### Infinitime
First, we need to create the calendar service. The service [registers it's `CalCallback` function](https://github.com/Zorvalt/InfiniTime/blob/timeline/src/components/ble/CalendarService.cpp#L30-L42) to the BLE service for the two BLE characteristics IDs (the ones in the Gadgetbridge file `PineTimeJFConstants.java`, see above). The CalCallback will then call the OnCommand method of the service which handle the command: either add or delete an event in the calender manager (see below).
- [src/components/ble/CalendarService.h](https://github.com/Zorvalt/InfiniTime/blob/timeline/src/components/ble/CalendarService.h)
- [src/components/ble/CalendarService.cpp](https://github.com/Zorvalt/InfiniTime/blob/timeline/src/components/ble/CalendarService.cpp)

Then, the calendar manager allows the service to save and delete events and it allows the timeline app to iterate through the events.
- [src/components/calendar/CalendarManager.h](https://github.com/Zorvalt/InfiniTime/blob/timeline/src/components/calendar/CalendarManager.h)
- [src/components/calendar/CalendarManager.cpp](https://github.com/Zorvalt/InfiniTime/blob/timeline/src/components/calendar/CalendarManager.cpp)

Then, the service and manager must be integrated to the system :
- [src/components/ble/NimbleController.h](https://github.com/Zorvalt/InfiniTime/blob/timeline/src/components/ble/NimbleController.h)
- [src/components/ble/NimbleController.cpp](https://github.com/Zorvalt/InfiniTime/commit/b90921466c66764fbb54927f096b8285dff706b5#diff-c69ced976eada3d4c4a15fd5ce542651ff381e21e2bb8cee746ac198c8847f89)


## Timeline/Calendar app
It's a simple Infinitime app without big logic. All it does is display the events from the calendar manager.
- [src/displayapp/screens/Timeline.h](https://github.com/Zorvalt/InfiniTime/blob/timeline/src/displayapp/screens/Timeline.h)
- [src/displayapp/screens/Timeline.cpp](https://github.com/Zorvalt/InfiniTime/blob/timeline/src/displayapp/screens/Timeline.cpp)