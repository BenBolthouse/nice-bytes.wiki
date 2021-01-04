A comprehensive list of available frontend routes and their respective resources, and role-based access to those resources.

## `GET: http://nicebytes.com/`
Authorization: none<br>
Home page of the website.

## `GET: http://nicebytes.com/users/signup`
**Authorization**: none<br>
User registration splash page.

## `GET: http://nicebytes.com/users/login`
**Authorization**: none<br>
User login splash page.

## `GET: http://nicebytes.com/spot/:id`
**Authorization**: none<br>
Landing page for a spot

## `GET: http://nicebytes.com/collections`
**Authorization**: user<br>
Shows a list of auto-generated and custom user collections.

## `GET: http://nicebytes.com/collections/:id`
**Authorization**: user<br>
Page to display a single user collection.