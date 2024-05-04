If you have previously been using other libraries, here are a few tips on how to change your code.

#  Peter Braden's ical.js (formerly node-ical)
This is https://github.com/peterbraden/ical.js . The library converts ICS into a custom object structure. Properties that appear more than once turn into arrays, properties that have parameters turn into objects with `params` and `val` members. The main object is keyed on the UID of the event.

* Instead of working on the js object directly, use the component and property wrappers with their lookup methods
* You no longer need to check types on the js object to determine if it a single property or an array of properties.


<table>
  <tr>
    <th>node-ical</th>
    <th>jCal</th>
  </tr>
  <tr>
  <td>

```json
 { 
   "eb9e1bd2-ceba-499f-be77-f02773954c72": { 
     "type": "VEVENT",                      
     "params": [],                         
     "uid": "eb9e1bd2-ceba-499f-be77-f02773954c72",  
     "summary": "Event with an alarm",              
     "description": "This is an event with an alarm.", 
     "attendee": [
       {
         "params": {
           "PARTSTAT": "ACCEPTED"
         },
         "val": "MAILTO:attendee1@example.com"
       },
       {
         "params": {
           "PARTSTAT": "ACCEPTED"
         },
         "val": "MAILTO:attendee2@example.com"
       }
     ],
     "start": "2013-04-18T09:00:00.000Z",             
     "end": "2013-04-18T10:00:00.000Z",              
     "status": "CONFIRMED",                         
     "class": "PUBLIC",                            
     "transparency": "OPAQUE",                    
     "lastmodified": "2013-04-18T17:56:32.000Z", 
     "dtstamp": "2013-04-18T17:56:32.000Z",     
     "sequence": "3",                          
     "61170.614696615514": {                  
       "type": "VALARM",                     
       "params": [],                        
       "action": "DISPLAY",                
       "trigger": {                       
         "params": {                     
           "RELATED": "START"           
         },                            
         "val": "-PT5M"               
       },                            
       "description": "Reminder"    
     }                             
   }                              
 }     
```
                        
 </td>
 <td>

```json
 ["vcalendar",                                                                                 
   [],                                                                                          
   [                                                                                            
     ["vevent",                                                                                
       [                                                                                        
         [ "uid", {}, "text", "eb9e1bd2-ceba-499f-be77-f02773954c72" ],                         
         [ "summary", {}, "text", "Event with an alarm" ],                                      
         [ "description", {}, "text", "This is an event with an alarm." ],                      
         [ "organizer", {}, "cal-address", "MAILTO:organizer@example.com" ],
         [ "attendee", { "partstat": "ACCEPTED" }, "cal-address", "MAILTO:attendee1@example.com" ],
         [ "attendee", { "partstat": "ACCEPTED" }, "cal-address", "MAILTO:attendee2@example.com" ],
                   
         [ "dtstart", { "tzid": "America/Los_Angeles" }, "date-time", "2013-04-18T11:00:00" ],  
         [ "dtend", { "tzid": "America/Los_Angeles" }, "date-time", "2013-04-18T12:00:00" ],    
         [ "status", {}, "text", "CONFIRMED" ],                                                 
         [ "class", {}, "text", "PUBLIC" ],                                                     
         [ "transp", {}, "text", "OPAQUE" ],                                                    
         [ "last-modified", {}, "date-time", "2013-04-18T17:56:32Z" ],                          
         [ "dtstamp", {}, "date-time", "2013-04-18T17:56:32Z" ],                                
         [ "sequence", {}, "integer", 3 ]                                                       
       ],                                                                                       
       [                                                                                        
         ["valarm",                                                                            
           [                                                                                    
             [ "action", {}, "text", "DISPLAY" ],                                               
             [ "trigger", { "related": "START" }, "duration", "-PT5M" ],                        
             [ "description", {}, "text", "Reminder" ]                                          
           ],                                                                                   
           []                                                                                   
          ]                                                                                     
        ]                                                                                       
      ]                                                                                         
    ]                                                                                           
  ]  
```
                                                                                        
  </td>
</tr>
<tr>
<td>

```javascript
  let data = ical.parseICS(input);
  let firstEvent = [...Object.values(data)][0];
  div.querySelector(".type").textContent = firstEvent.type;
  div.querySelector(".title").textContent = firstEvent.summary;

  let recdates = firstEvent.rrule.between(rangeStart, rangeEnd, true, () => true);
```

</td>
<td>

```javascript
  let vcalendar = new ICAL.Component(ICAL.parse(input));
  let vevent = vcalendar.getFirstSubcomponent();
  div.querySelector(".type").textContent = vevent.name;
  div.querySelector(".title") = vevent.getFirstProperty("summary"); 

  let dates = 
```
</td>
</tr>
</table>




