How to get link that downloads the ICS directly from Google's servers?

## Steps

1. Open the calendar's settings

<kbd>
<img src="https://user-images.githubusercontent.com/7454137/211208742-30580833-3203-4330-8416-d9a33c2abf3f.png">
</kbd>

---

2. Go to **Integrate calendar**

<kbd>
<img src="https://user-images.githubusercontent.com/7454137/211208856-47e27b6b-0fee-4e67-8485-16cc7a740dfd.png">
</kbd>

---

3. Once shown, copy link. Should look like this:

```
https://calendar.google.com/calendar/ical/xxxxxxxxxxxxxxxxxxxxxxxxxx%40group.calendar.google.com/private-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx/basic.ics
```

---

4. Place these links into [.envvars.sample](https://github.com/MarcoDiFrancesco/CalendarAnalyzer/blob/master/.envvars.sample), and uncomment this section.

```sh
export CALENDAR_LINKS='
[
    "https://calendar.google.com/calendar/ical/xxxxxxxxxxxxxxxxxxxxxxxxxx%40group.calendar.google.com/private-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx/basic.ics",
...
]
```


