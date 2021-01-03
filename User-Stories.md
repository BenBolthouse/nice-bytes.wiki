## New User Registration
---
> **As an** _unauthenticated_ user, **I want to** register for a NiceBytes account **so that I can** accept privilege to use features that are only available for those who have an account.

**Owner**: Ben

#### Q & A

1.  - [ ] What are the minimum requirements for having an account on NiceBytes?
    1.  - [ ] A username unique to the user
    1.  - [ ] An email unique to the user
    1.  - [ ] A password that only the user knows
1.  - [ ] What are the criteria for choosing a username?
    1.  - [ ] A username must be between 4 and 20 characters in length
    1.  - [ ] A username can only contain alphanumeric characters, hyphens and underscores
1.  - [ ] What are the criteria for choosing a password?
    1.  - [ ] A password must be between 8 and 20 characters in length
    1.  - [ ] A password can only contain alphanumeric characters, hyphens, underscores and a small set of special characters, e.g. `!@#$%^&*?+`
    1.  - [ ] A password must have at least one of the aforementioned special characters, an uppercase letter, a lowercase letter and a number
1.  - [ ] Where can users go to create an account on NiceBytes?
    1.  - [ ] At a dedicated registration page located at the url `http://nicebytes.com/register`
    1.  - [ ] Links to the dedicated registration page are visible on all pages of the website
    1.  - [ ] Where applicable, links to registration may also be presented where certain "users-only" features are locked from the unauthenticated user, e.g. writing a review
1.  - [ ] What does the user need to provide NiceBytes to register for an account?
    1.  - [ ] A chosen username that meets the criteria (see above)
    1.  - [ ] An email address
    1.  - [ ] A chosen password that meets the criteria (see above)
    1.  - [ ] A reiteration of the chosen password for confirmation
1.  - [ ] What happens when the user submits their request to register?
    1.  - [ ] If the request is invalid then the registration view notifies the user of which fields to correct
    1.  - [ ] If the request is valid and the registration is successful then return the user to the location that they were in prior to registration
    1.  - [ ] When a user registers successfully they are also automatically logged into NiceBytes

#### Acceptance Criteria

**Given** that I am a new user without an account...<br>
**when** I arrive at any page of the website **then** the website presents me a link to register for an account<br>
**when** I arrive at the registration page **then** I request to register by choosing a username and password<br>
**when** I make a mistake on my registration request **then** I am told which information was invalid while registering<br>
**when** I succesfully register my new account **then** I am automatically logged into NiceBytes and arrive back at the page I was viewing prior to registration<br>

...
...


## User Login & Logout
---
> **As an** _unauthenticated_ user, **I want to** login to my NiceBytes account **so that I can** access privileged content and features.<br>
> **As an** _authenticated_ user, **I want to** logout of my NiceBytes account **so that I can** prevent others from maliciously accessing my private account information.

**Owner**: Ben

#### Q & A

1.  - [ ] How does the NiceBytes application handle secure login?
    1.  - [ ] NiceBytes leverages JWT authentication in Node for secure login
1.  - [ ] How long will a user remain logged in until they are automatically logged out due to inactivity?
    1.  - [ ] 24 hours
    1.  - [ ] A user's session expiration and JWT expiration will be set 24 hours from the time of the user's last HTTP request
1.  - [ ] How is a user made aware that they are logged in or logged out of the web application?
    1.  - [ ] A component of the website that shows on every page displays the username and other details of the user while logged in
    1.  - [ ] The abovementioned component instead shows a prompt to login or register if the user is not logged in
1.  - [ ] Where can a user go to login?
    1.  - [ ] A dedicated login page located at the url `http://nicebytes.com/login`
    1.  - [ ] Links to the dedicated login page are visible from every page of the website
1.  - [ ] What information does the user need to provide to login?
    1.  - [ ] The user's email address
    1.  - [ ] The user's chosen password
1.  - [ ] What happens when the user submits their request to login?
    1.  - [ ] If the request is invalid then the login view notifies the user of which fields to correct
    1.  - [ ] If the request is valid and the login is successful then return the user to the location that they were in prior to login
    1.  - [ ] If successful, the user receives a JWT from the application and is authorized to access certain resources until logout
1.  - [ ] Where can a user go to logout?
    1.  - [ ] The webpage component that displays the username of the logged in user also presents an option to log out
1.  - [ ] What happens when the user submits thier request to logout?
    1.  - [ ] They are redirected to the login page

#### Acceptance Criteria

**Given** that I **AM NOT** logged in and **DO** have an account...<br>
**when** I arrive at any page of the website **then** I don't see my username in the user component, and the website presents me a link to login<br>
**when** I arrive at the login page **then** I request to login with my email and password<br>
**when** I make a mistake on my login request **then** I am told which information was invalid while logging in<br>
**when** I successfully log in **then** I arrive back at the page I was viewing prior to login<br>
<br>

**Given** that I **AM** logged in...<br>
**when** I select the logout option in my account information **then** I am securely logged out of my account and I am redirected to the login page<br>

...
...

## Homepage Spots List
---
> **As an** authenticated user, **I want to** view a list of restaurants (spots) **so that I can** visit, eat/drink and then rate and review my experience.

**Owner**: Ryan

#### Acceptance Criteria

1. **Given** that I am logged in, **when** I arrive at the homepage **then** I see a list of spots in the area that I could visit and review.

...
...

## Spot Landing Page
---
> **As a** user, **I want to** view a detailed page about a spot **so that I can** better understand what a spot offers through the description, location and pictures.

**Owner**: Austin

#### Acceptance Criteria

1. **Given** that I am logged in, **when** I arrive at the homepage **then** I see a list of spots in the area that I could visit and review, **then** I can select a spot to learn more, **then** I am directed to a page dedicated to the spot, **then** finally, I can view pictures of and read more about the spot.

...
...

## Auto-Generated Spot Collections
---
> **As an** authenticated user, **I want to** have two user spot collections on account creation **so that I can** have some collections to add to immediately upon creating my account.

**Owner**: Reed

#### Acceptance Criteria

1. **Given** that I am logged in and previously created an account, **when** I mark spots as "want to visit", "have visited" **then** I want the website to put those spots in auto-generated collections of the same name.

...
...





### **As an** authenticated user, **I want to** mark that I want to visit a spot **so that I can** keep track of the spots that I want to visit.

**Owner**: Austin

#### Acceptance Criteria

1. **Given** that I am logged in and I am viewing the page of a spot I want to physically visit, **when** I select the "Want to visit" button **then** the spot will be added to my auto-generated "want to visit" collection.

### **As an** authenticated user, **I want to** mark that I have visited a spot **so that I can** keep track of which spots I have visited.

**Owner**: Austin

#### Acceptance Criteria

1. **Given** that I am logged in and I am viewing the page of a spot I have physically visited, **when** I select the "Visited" button **then** the spot will be added to my auto-generated "have visited" collection.

### **As an** authenticated user, **I want to** write a review on a spot that I have visited **so that I can** share unique insight with other users about my experiences.

**Owner**: Ryan

#### Acceptance Criteria

1. **Given** that I am logged in and I am viewing the page of a spot I have physically visited, **when** I select the "Write a review" button **then** I can write and submit a detailed review with a title and a one-to-five star rating, **then** my review will be added immediately to the top of the list of reviews of other users who have visited that spot.

### **As a** user, **I want to** see a list of spots on the homepage ordered by highest rated restaurants first **so that I can** view the most popular restaurants in my town.

**Owner**: Reed

#### Acceptance Criteria

1. **Given** that I am an unauthenticated user, **when** I visit the home page of NiceBytes **then** I see a list of spots that are ordered by highest spot rating.
