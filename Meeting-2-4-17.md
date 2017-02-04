Welcome to the wmfo wiki!

Notes from meeting sat 02/04/2017:

To consider:

shows can be:
1-2 hours long
once per week max
or alternating weekly
they can, but don't usually change during the semester

scheduling: 
They are scheduled at the beginning of the semester.
First exec and community members schedule, then returning DJs, then new DJs are trained and scheduled.

Pre-show check-in form.


````
class show {
    string name;
    number ID;
    number day;
    number hour;
    number length;
    bool alternating;
}
```

````
Class DJ {
    string firstName;
    string lastName;
    string DJName;
    number TuftsID;
    number volunteerHours;
    bool active;
}
```

```
Class DJ/SHOW{
    number DJ;
    number show;
}
```

```
Class VolunteerLog { // one session
    number DJ;
    number date;
    number length;
    bool approved;
    string task;
    // points to DJ?
}
```



