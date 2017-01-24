![](https://www.snowdays.it/public/header.jpg?static=true)

# Welcome
Snowdays is the biggest winter sports event organised for students by students in Europe.
Every year at the beginning of March [SCUB (Sport Club University Bolzano)](http://scub.unibz.it/) organises sporting competitions, entertainment and parties in [Bolzano](https://www.google.it/maps/place/39100+Bolzano,+Province+of+Bolzano+-+South+Tyrol/@46.4892366,11.3471577,13z/data=!3m1!4b1!4m5!3m4!1s0x47829c2b419e7049:0x652b694f348b432a!8m2!3d46.4982953!4d11.3547582?hl=en) and surroundings. The organising committee consists solely of volunteers, enthusiastic about sports, snow and mountains. Involved are students from the varying faculties of the UniBz, which is supporting the event.

**URL**: <https://www.snowdays.it/>

---
# Index
- [[Purpose|Purpose]]
- [[Structure|Struncture]]
 - [[Website and registration platform|Website and registration platform]]
 - [[API|API]]
 - [[Android native app|Android native app]]

---

# Purpose
The purpose of this wiki is to give support to the IT Team of future organisations of Snowdays.

# Structure
## Database
- **Users**: this collection contains all *loggable* participants. These objects do not contain event-related information, but only usernames and hashed passwords needed to login on the platform. Only *internal participants* and *contact people* have one.
```json
// user example
{ 
    "_id" : "RmXjFyQ2RGmzLzzhH", 
    "createdAt" : "2017-01-24T14:23:05.651+0000", 
    "services" : {
        "password" : {
            "bcrypt" : "$2a$10$emhy9ybpj3osQtovf4zRjeRBxsjcLjGDBfDOhSAjR8isdIeCAXfly"
        }
    }, 
    "username" : "username", 
    "profile" : {
        "firstName" : "firstName", 
        "lastName" : "lastName", 
        "university" : "university", 
        "gender" : "F", 
        "allowedParticipants" : 17, 
        "survey" : false
    }, 
    "roles" : [
        "external" 
    ]
}
```
- **Participants**: this collection contains every participant's event-related information.
- **IDs**: this collection contains information about participants' student and personal IDs, such as images format, sizes, filenames, locations, owners' IDs, etc.

## Website and registration platform
### Technologies
- [Meteor Framework]()
- [asd]()

### Sections
- [[Homepage|Homepage]]
- [[Admin section|Admin section]]
- [[External section|External section]]
- [[Participant section|Participant section]]

### Homepage
...

### Admin section
#### Participants list
![Admin List and Filters](https://www.snowdays.it/public/screenshots/admin.list1.png?static=true)
![Admin Fields](https://www.snowdays.it/public/screenshots/admin.list1.png?static=true)
In this section the staff can _view_, _search_, _filter_, _edit_ and _remove_ every user and participant registered on the website. Snowdays' team is composed of many smaller teams and each one of them may need to filter participants by _activities_ (Sport team), _rental_ options (Logistic team), _food allergies_ (Catering team) and so on. Moreover, it's possible to show/hide almost any field in the table.

#### Add new
![Admin Add New](https://www.snowdays.it/public/screenshots/admin.addnew.png?static=true)
In this section the staff can create internal users or contact people. During this process both a *users* and a *participant* object is created

#### Stats
![Admin List](https://www.snowdays.it/public/screenshots/admin.stats.png?static=true)

### External section
![Admin List](https://www.snowdays.it/public/screenshots/admin.list.png?static=true)

### Participant section

## Android native app

# Credits
- Romeo Bellon ([GitHub](https://github.com/mryraghi), [LinkedIn](https://www.linkedin.com/in/romeobellon/))
- Daniel Morandini ([GitHub](https://github.com/danielmorandini), [LinkedIn](https://www.linkedin.com/in/daniel-morandini-224a3586/))
- Alessandro Piccoli ([GitHub](https://github.com/alpicco))

# License