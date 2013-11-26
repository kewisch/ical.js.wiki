    // Get the basic data out
    var jCalData = ICAL.parse(someICalData),
        comp = new ICAL.Component(jCalData[1]);

    // Fetch the VEVENT part
    var vevent = comp.getFirstSubcomponent('vevent'),
        event = new ICAL.Event(vevent); // Wrap in a pretty API

    console.log(event.summary, event.uid, event.description);

    // Get start and end dates as local time on current machine
    console.log(event.startDate.toJSDate(), event.endDate.toJSDate());

You can also fish out specific elements and look at those:

    var vtz = comp.getFirstSubcomponent('vtimezone'),
        tz = new ICAL.Timezone(vtz);
    ...
