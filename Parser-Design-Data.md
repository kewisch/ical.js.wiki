The ical.js parser uses the design data available via [ICAL.design](https://github.com/mozilla-comm/ical.js/blob/master/lib/ical/design.js) to decide if the received data is semantically correct. It contains information about components, properties, property parameters and property values. The design data and its methods does not have to be called and is mostly used internally, but its helpful to understand how ICAL.js works.


## Conversion between iCalendar and jCal values
Property value design data contains two functions called fromICAL and toICAL, which are used to convert property values between iCalendar and jCal. The type used depends on the value data type in jCal. Here are a few examples:

```javascript
ICAL.design.value['date-time'].fromICAL("20140102T030405"); // "2014-01-02T03:04:05"
ICAL.design.value['date-time'].toICAL("2014-01-02T03:04:05"); // "20140102T030405"

ICAL.design.value['recur'].fromICAL("FREQ=WEEKLY;COUNT=2"); // { freq: "WEEKLY", count: 2 }
ICAL.design.value['recur'].toICAL({ freq: "WEEKLY", count: 2 }); // "FREQ=WEEKLY;COUNT=2"
```

## Decorating Values
Property value design data also contains two functions called decorate and undecorate. These are used on the next layer to take jCal data and turn it into a rich object that provides more methods to process the data value. These functions do not take raw iCalendar values, which are different especially for dates and recurrence. Examples:


```javascript
var icalTime = ICAL.design.value['date-time'].decorate("2014-01-02T03:04:05"); // Returns an ICAL.Time object
ICAL.design.value['date-time'].undecorate(icalTime); // Returns "2014-01-02T03:04:05"

var icalRecur = ICAL.design.value['recur'].decorate({ freq: "WEEKLY", count: 2 }); // Returns an ICAL.Recur object
ICAL.design.value['recur'].undecorate(icalRecur); // Returns { freq: "WEEKLY", count: 2 }