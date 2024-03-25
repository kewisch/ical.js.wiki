# Basic Parsing Example

This example uses the component model layer to retrieve specific `VEVENT`s from a VCALENDAR component:

```javascript
// Get the basic data out
var jCalData = ICAL.parse(someICalData);
var comp = new ICAL.Component(jCalData[1]);

// Fetch the VEVENT part
var vevent = comp.getFirstSubcomponent('vevent');
var event = new ICAL.Event(vevent); 

console.log(event.summary, event.uid, event.description);

// Get start and end dates as local time on current machine
console.log(event.startDate.toJSDate(), event.endDate.toJSDate());
```

You can also fish out specific elements and look at those:
```javascript
var vtz = comp.getFirstSubcomponent('vtimezone'),
var tz = new ICAL.Timezone(vtz);
...
```