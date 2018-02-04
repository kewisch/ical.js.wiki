Start off creating the basic data structure and set a property on that:

```javascript
var comp = new ICAL.Component(['vcalendar', [], []]);
comp.updatePropertyWithValue('prodid', '-//iCal.js Wiki Example');
```

You can get the resulting iCalendar by calling `comp.toString()` at any time:

```javascript
comp.toString();
// BEGIN:VCALENDAR
// PRODID:-//iCal.js Wiki Example
// END:VCALENDAR
```

Sub-components are created as needed and attached to the appropriate place in the "tree":

```javascript
var vevent = new ICAL.Component('vevent'),
    event = new ICAL.Event(vevent);

// Set standard properties
event.summary = 'foo bar';
event.uid = 'abcdef...';
event.startDate = ICAL.Time.now();

// Set custom property
vevent.addPropertyWithValue('x-my-custom-property', 'custom');

// Add the new component
comp.addSubcomponent(vevent);
```

Printing the full calendar now:

```javascript
comp.toString();
// BEGIN:VCALENDAR
// PRODID:-//iCal.js Wiki Example
// BEGIN:VEVENT
// SUMMARY:foo bar
// UID:abcdef...
// DTSTART:20161031T122128
// X-MY-CUSTOM-PROPERTY:custom
// END:VEVENT
// END:VCALENDAR
```