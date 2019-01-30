>29 Jan meeting

>Attendance: all devs

## Making Decisions

### Backend
    Python
    PostgreSQL
    Flask


### Database Outline

    Session
        id: pk autoincr unique
        intersection_id: varchar
        date: datetime
        Group: fk
        name: varchar
        active: bool
        (?) count: derived attribute
    
    Group
        id: pk autoincr unique
        Manager: fk unique
        name: varchar

    Manager
        id: pk
        email: varchar
        pass: varchar(?)
        active: bool

    Crossings
        id: pk
        session_id: fk
        type: varchar
        from: varchar(2)
        to: varchar(2)
        time: datetime

    Intersection:
        id
        street
        city
        state

