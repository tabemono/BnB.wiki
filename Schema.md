### Users

***
Column Name|Data Type|Details
-----------|---------|-------
id|integer|not null, primary key
name|string|not null, indexed, 
email|string|not null, indexed, unique
first_name|string|not null
last_name|string|not null
birthdate|date|not null
password_digest|string|not null
session_token|string|not null, indexed, unique
created_at|datetime|not null
updated_at|datetime|not null
* indexes on emails and session tokens and uniqueness

### Rides
***
Column Name|Data Type|Details
-----------|---------|-------
id|integer|not null, primary key
model|string|not null
brand|string|not null
price|float|not null
style|string|not null
description|text| not null
borough|string|not null
location|string|not null
owner_id|integer|foreign key, indexed, not null
created_at|datetime|not null
updated_at|datetime|not null

*owner_id will reference the user who is the host
*index on owner id are also unique

### Bookings/reservations

***
Column Name|Data Type|Details
-----------|---------|-------
id|integer|not null, primary key
spot_id|integer|not null, indexed, foreign key
guest_id|integer|not null, indexed, foreign key
check_in|date|not null
check_out|date|not null
cancel|boolean|
created_at|datetime|not null
updated_at|datetime|not null

*guest_id references users as a guest
*spot_id references spot
*index on both keys

### Reviews

***

Column Name|Data Type|Details
-----------|---------|-------
id|integer|not null, primary key
author_id|string|not null, indexed, foreign key
body|string|not null
ride_id|integer|not null, indexed, foreign key
created_at|datetime|not null
updated_at|datetime|not null

*reviews belongs to the author(user)
*also belongs to a spot