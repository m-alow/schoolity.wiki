# API


## Headers
Every request should have these headers:
  - Content-Type: application/json
  - Accept: application/json

Every authenticated request should have these headers too:
  - X-User-Email: an existent user's email.
  - X-User-Token: authentication token. see sign in below.

Unauthenticated requests:
  - Sign up
  - Sign in

## Common Responses 
These will not be repeated in every request.
  - Not Found
    - 404 Not Found
    - { errors: ['Not Found.'] } *optional*
  - Unauthenticated
    - When X-User-Email or X-User-Token are missing.
    - 401 Unauthorized 
    - { errors: ['Invalid email and token combination'] }
  - Unauthorized
    - 403 Forbidden
    - { errors: ['You are not authorized.'] }

## User Account
A user must have these fields:
  - Email (Unique).
  - Password (8 characters at least).
  - First Name (2 characters at least).
  - Last Name (2 characters at least).

### Sign up
  - **POST** /api/v1/sign_up
  - Parameters: { user: { email, password, first_name, last_name } }
  - Response:
    - Success:
      - 200 OK
      - { email, authentication_token, first_name, last_name } --*serialize user*
    - Failure:
      - 422 Unproccessable Entity 
      - { errors }

### Sign in
  - **POST** /api/v1/sign_in
  - Parameters: { user: { email, password } }
  - Response:
    - Success:
      - 200 OK
      - { email, authentication_token, first_name, last_name } --*serialize user*
    - Failure:
      - 422 Unproccessable Entity 
      - { errors }

### Sign out
  - **DELETE** /api/v1/sign_out
  - Response:
    - Success:
      - 200 OK


## Parent

### Following Students
Following requires:
  - Following code: taken from the school.
  - Student full name: first + father + last.
  - Relationship: Father, Mother...

#### Follow a student
  - **POST** /api/v1/parent/followings
  - Parameters: { following: { code, full_name, relationship } }
  - Response:
    - Success:
      - 200 OK
      - { id, relationship, student: { id, name } } -- *serialize following*
    - Failure:
      - 422 Unproccessable Entity 
      - { errors }

#### Unfollow a student
  - **DELETE** /api/v1/parent/followings/:following_id
  - Response:
    - Success:
      - 200 OK
      - { "Successfully unfollowed" }
    - Non existent following:
      - 404 Not found
      - { errors: ['Not found.'] }

#### View followed students list
  - **GET** /api/v1/parent/followings
  - Response:
    - Success:
      - 200 OK
      - [ { id, relationship, student: { id, name } } ] -- *serialize following*

### Timetable

#### View a student's current timetable
  - **GET** /api/v1/parent/followings/:following_id/timetable 
  - Response:
    - Success:
      - 200 OK
      - { id, classroom: { id, name, school_class, school }, weekends: [ day ], periods_number, periods: [ { day, order, subject } ] }
    - No Timetable:
      - When there is no active current timetable for student's classroom
      - 404 Not Found
      - { errors: ['There is no timetable.'] }
    
### Agenda

#### View a student's agenda on a specific date
  - **GET** /api/v1/parent/followings/:following_id/agendas/:year-:month-:day 
  - Response:
    - Success:
      - 200 OK
      - { date, content_type, content, classroom: { id, name, school_class, school }, lessons: [ lesson ]
      - lesson: { subject, order, content_type, content, activity, behavior }
      - activity: { id, content_type, content }
      - behavior: { id, content_type, content }
    - No Timetable:
      - When there is no active current timetable for student's classroom
      - 404 Not Found
      - { errors: ['There is no timetable.'] }
    - Weekend:
      - 404 Not Found
      - { errors: ['Weekend'] }

### Grades 

#### View a student grades
  - **GET** /api/v1/parent/followings/:following_id/grades
  - Response:
    - Success:
      - 200 OK
      - [ grades ]
      - grade: { id, score, exam }
      - exam: { id, date, score, minimum_score, classroom, subject, description }
      - classroom: { id, name, school_class, school }
      - subject: { name }

### Announcements

#### View announcements
  - **GET** /api/v1/parent/announcements
  - Response:
    - Success:
      - 200 OK
      - [ announcement ]
      - announcement: { id, announceable_type, announceable, title, body, created_at }

#### View an announcement
  - **GET** /api/v1/parent/announcements/:id
  - Response:
    - Success:
      - 200 OK
      - { id, announceable_type, announceable, title, body, created_at }


### Lessons

#### View a lesson
  - **GET** /api/v1/parent/lessons/:id
  - Response:
    - Success:
      - 200 OK
      - { id, subject, order, content_type, content, activity, behavior }
      - content: basic => { title, summary, homework }

### Activities

#### View a student activities
  - **GET** /api/v1/parent/followings/:following_id/activities
  - Response:
    - Success:
      - 200 OK
      - [ activity ]
      - activity: { id, content_type, content }
      - content: rated => { homework, participation, assessment, notes, other: { name, rating } }

#### View an activity
  - **GET** /api/v1/parent/activities/:id
  - Response:
    - Success:
      - 200 OK
      - activity: { id, content_type, content }

### Behaviors

#### View a student behaviors
  - **GET** /api/v1/parent/followings/:following_id/behaviors
  - Response:
    - Success:
      - 200 OK
      - [ behavior ]
      - behavior: { id, content_type, content }
      - content: rated => { rating, notes }

#### View a behavior
  - **GET** /api/v1/parent/behaviors/:id
  - Response:
    - Success:
      - 200 OK
      - behavior: { id, content_type, content }

### Absences

#### View a student absences
  - **GET** /api/v1/parent/followings/:following_id/absences
  - Response:
    - Success:
      - 200 OK
      - [ absence ]
      - absence: { id, student, date, notes }

#### View an absence
  - **GET** /api/v1/parent/absences/:id
  - Response:
    - Success:
      - 200 OK
      - { absence }


### Messages

#### Send a message
  - **POST** /api/v1/parent/followings/:following_id/messages
  - Parameters:
    - { message: { type, ** } }
    - type: complaint, suggestion or absence_justification
      - complaint, suggestion: ** => subject, body ..ie { message: { "complaint", subject: "S" , body: "B" } }
      - absence_justification: ** => date: { year, month, day }, reason ..ie { message: {type: "absence_justification", date: {year: '2016', month: '10', day: '30' }, reason: 'school is boring' } }
  - Response:
    - Success:
      - 200 OK
      - { message }

#### View messages
  - **GET** /api/v1/parent/followings/:following_id/messages
  - Response:
    - Success:
      - 200 OK
      - [ message ]
      - message: { id, studen, message_type, content_type, content}
      - message_type: complaint, suggestion or absence justification 


#### View a message
  - **GET** /api/v1/parent/messages/:id
  - Response:
    - Success:
      - 200 OK
      - { message }

### Subjects

#### View a student absences
  - **GET** /api/v1/parent/followings/:following_id/subjects
  - Response:
    - Success:
      - 200 OK
      - [ subject ]
      - subject: { id, name, description }

#### View a subject 
  - **GET** /api/v1/parent/subject/:id
  - Response:
    - Success:
      - 200 OK
      - { subject }

### Comments

You can comment on:
  - **Grades**: /api/v1/parent/grades/:id/comments
  - **Announcements**: /api/v1/parent/announcements/:id/comments
  - **Messages**: /api/v1/parent/messages/:id/comments
  - **Lessons**: /api/v1/parent/lessons/:id/comments
  - **Activities**: /api/v1/parent/activities/:id/comments
  - **Behaviors**: /api/v1/parent/behaviors/:id/comments
  - **Absences**: /api/v1/parent/absences/:id/comments

#### view comments of a commentable object
  - **GET** /api/v1/parent/commentables/:commentable_id/comments
  - Response:
    - Success:
      - 200 OK
      - [ comment ]
      - comment: { id, user, role, body, created_at, updated_at }

### comment on a commentable object
  - **POST** /api/v1/parent/commentables/:commentable_id/comments
  - Parameters: { comment: { body } }
  - Response:
    - Success:
      - 200 OK
      - { comment }
    - Failure:
      - 422 Unproccessable Entity 
      - { errors }

#### delete a comment 
  - **DELETE** /api/v1/comments/:id
  - Response:
    - Success:
      - 200 OK
      - { 'deleted' }

#### update a comment
  - **POST** /api/v1/comments/:id
  - Parameters: { comment: { body } }
  - Response:
    - Success:
      - 200 OK
      - { comment }
    - Failure:
      - 422 Unproccessable Entity 
      - { errors }

### Notifications

#### Register token 
  - **POST** /api/v1/parent/tokens 
  - prameters:
    - token 
  - response:
    - Success:
      - 200 OK
      - { token }


#### View notifications 
  - **GET** /api/v1/parent/notifications
  - parameters:
    - page
  - Response:
    - Success:
      - 200 OK
      - [ { id, notifiable_type, notifiable_id, read_at, summary } ]


### Feed

#### View feed
  - **GET** /api/v1/parent/feed
  - parameters:
    - page
  - Response:
    - Success:
      - 200 OK
      - [ { type, entry } ]

