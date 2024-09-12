With mega_calendar, you can set up a sync which adds all the calendar entries to your Thunderbird calendar.

> Keep in mind:  
> This sync is only one way, this means Redmine -> Thunderbird and not otherwise.  
> You need an API-key for your account and the API enabled, to get this sync working.  
> You need at least version 2.0.0 of mega_calendar to get this working. 

* To set up the calendar open your Thunderbird and then the calendar within thunderbird.
* Click on "New Calendar..."
* "On the Network"
* "Next"
* Location: `<Your Redmine URL>/calendar/export?key=<YOUR API KEY>`
* Tick on "This location doesn't require credentials"
* "Find Calendars"
* Now there should be an "export" calendar found, click on "Subscribe" and you are done.
