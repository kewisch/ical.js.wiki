The ical.js parser uses the design data available via [ICAL.design](https://github.com/mozilla-comm/ical.js/blob/master/lib/ical/design.js) to decide if the received data is semantically correct. It contains information about components, properties, property parameters and property values.

Not all aspects of the design data you see in [design.js](https://github.com/mozilla-comm/ical.js/blob/master/lib/ical/design.js) are actually enforced, a strict mode parser or validator is conceivable in the future.

## Registering property data
The iCalendar specification works with implicit value and parameter types, but allows explicitly mentioning the value data type through the VALUE parameter. jCal on the other hand explicitly mentions the value type in its array structure. During conversion from iCalendar to jCal, some assumptions have to be made if the value data type is not explicitly mentioned. This is mostly the case for X-Properties and additionally registered IANA properties. 

While the iCalendar specification assumes that unknown values should be of the `TEXT` type, this doesn't work in practice. If an extension to iCalendar has registered a property with the default type being `PERIOD` while also allowing multiple values, round-tripping between iCalendar and jCal will cause extra escaping of the comma character used to separate the values (`FOO:bar,baz` becomes `FOO:bar\,baz`).

To solve this, jCal has introduced the "unknown" type. It is used for all properties the parser doesn't know about and keeps the value as it is. Lets say you have your own X-Property that uses multiple values and you want to retrieve them separately, or there is a new IANA property from an extension that has not been added to the ical.js design data. In the latter case, please [file an issue](https://github.com/mozilla-comm/ical.js/issues) to make sure it will be included in the future. You can make sure your property is understood using the following code:

```javascript
// iCalendar: X-MY-PROPERTY:foo
//      jCal: ["x-my-property", {}, "text", "foo"]
ICAL.design.registerProperty("x-my-property", {
  defaultType: "text", // [required] The default type from ICAL.design.value
  allowedTypes: ["period", "text"], // [optional] Valid value types this property can have (currently unused)
  detectType: function(value) { ... } // [optional] A function called to determine which type the value is
  
});

// iCalendar: X-MY-MULTIVAL:foo,bar,baz
//      jCal: ["x-my-multival", {}, "text", "foo", "bar", "baz"]
ICAL.design.registerProperty("x-my-multival", {
  defaultType: "text", // [required] The default type from ICAL.design.value
  multiValue: "," // [optional] This property takes multiple, comma-separated values
                  //              and turns each of them into a jCal value.
});

// iCalendar: X-MY-STRUCTUREDVAL:foo;bar;baz
//      jCal: ["x-my-structuredval", {}, "text", [ "foo", "bar", "baz" ] ]
ICAL.design.registerProperty("x-my-structuredval", {
  defaultType: "text", // [required] The default type from ICAL.design.value
  structuredValue: ";" // [optional] This property takes multiple, semicolon-separated values
                       //              and turns them into a single jCal value.
});
```

## Registering parameter value types
A parameter doesn't have an explicit value type, but can be parsed in various ways. If you have your own parameters that need a different format, you can do it the following way:

```javascript
// iCalendar: SUMMARY;MYENUMPARAM=FOO:value
//      jCal: ["summary", { "myenumparam": "FOO" }, "text", "value"]
ICAL.design.registerParameter("myenumparam", {
  values: [ "FOO", "BAR" ],  // [optional] An array of valid values for this parameter
  allowXName: true, // [optional] If true, X-Parameters are also allowed
  allowIanaToken: true // [optional] If true, other IANA tokens are also allowed
});

// iCalendar: SUMMARY;MYTYPEDPARAM=user@example.com,user2@example.com:value
//      jCal: ["summary", { "mytypedparam": ["user@example.com", "user2@example.com" ] }, "text", "value" ]
ICAL.design.registerParameter("mytypedparam", {
  valueType: "cal-address", // [optional] If set, the parameter must use this value type as a format
  multiValue: "," // [optional] The parameter can consist of multiple values itself, which will be an array
});
```

## Registering data value types
Registering a new data value type is rather unlikely, this is usually the result of a new RFC defining a value type. Data value types are things like "text", "recur", "cal-address". If this does happen, please [file an issue](https://github.com/mozilla-comm/ical.js/issues). Here is the code to register a value type:

```javascript
ICAL.design.registerValue("newvalue", { ... });
```

The object passed may optionally contain the following functions and properties:
* `decorate` and `undecorate`: Functions to augment the way the value is returned (i.e. as ICAL.Duration)
* `fromICAL` and `toICAL`: Functions to modify the way the value is formatted between iCalendar and jCal
* `values`: An array of valid values for this value type (currently unused)
* `matches`: A regular expression the value type must match (currently unused)

The functions are further described in the following sections.

### Conversion between iCalendar and jCal values
Property value design data contains two functions called fromICAL and toICAL, which are used to convert property values between iCalendar and jCal. The type used depends on the value data type in jCal. Here are a few examples:

```javascript
ICAL.design.value['date-time'].fromICAL("20140102T030405"); // "2014-01-02T03:04:05"
ICAL.design.value['date-time'].toICAL("2014-01-02T03:04:05"); // "20140102T030405"

ICAL.design.value['recur'].fromICAL("FREQ=WEEKLY;COUNT=2"); // { freq: "WEEKLY", count: 2 }
ICAL.design.value['recur'].toICAL({ freq: "WEEKLY", count: 2 }); // "FREQ=WEEKLY;COUNT=2"
```

### Decorating Values
Property value design data also contains two functions called decorate and undecorate. These are used on the next layer to take jCal data and turn it into a rich object that provides more methods to process the data value. These functions do not take raw iCalendar values, which are different especially for dates and recurrence. Examples:


```javascript
var icalTime = ICAL.design.value['date-time'].decorate("2014-01-02T03:04:05"); // Returns an ICAL.Time object
ICAL.design.value['date-time'].undecorate(icalTime); // Returns "2014-01-02T03:04:05"

var icalRecur = ICAL.design.value['recur'].decorate({ freq: "WEEKLY", count: 2 }); // Returns an ICAL.Recur object
ICAL.design.value['recur'].undecorate(icalRecur); // Returns { freq: "WEEKLY", count: 2 }
