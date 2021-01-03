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

**given** that I am a new user without an account...<br>
**when** I arrive at any page of the website **then** the website presents me a link to register for an account<br>
**when** I arrive at the registration page **then** I request to register by choosing a username and password<br>
**when** I make a mistake on my registration request **then** I am told which information was invalid while registering<br>
**when** I succesfully register my new account **then** I am automatically logged into NiceBytes and arrive back at the page I was viewing prior to registration<br>

...
...

## User Login & Logout

---

> **As an** _unauthenticated_ user, **I want to** login to my NiceBytes account **so that I can** access privileged content and features.<br> > **As an** _authenticated_ user, **I want to** logout of my NiceBytes account **so that I can** prevent others from maliciously accessing my private account information.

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

**given** that I **AM NOT** logged in and **DO** have an account...<br>
**when** I arrive at any page of the website **then** I don't see my username in the user component, and the website presents me a link to login<br>
**when** I arrive at the login page **then** I request to login with my email and password<br>
**when** I make a mistake on my login request **then** I am told which information was invalid while logging in<br>
**when** I successfully log in **then** I arrive back at the page I was viewing prior to login<br>
<br>

**Given** that I **AM** logged in...<br>
**when** I select the logout option in my account information **then** I am securely logged out of my account and I am redirected to the login page<br>

...
...

## Spots List

---

> **As an** authenticated user, **I want to** view a list of restaurants (spots) **so that I can** visit, eat/drink and then rate and review my experience.

**Owner**: Ryan

#### Q & A

1.  - [ ] Where can a user see a list of spots?
    1.  - [ ] The home page of the website
    1.  - [ ] Authenticated users can see a list of spots with identical order and level of detail in their collections pages
1.  - [ ] Can unauthenticated users see the list of spots?
    1.  - [ ] Yes, unauthenticated users can see spots and visit spot landing pages
1.  - [ ] In what manner are spots ordered by default in the list?
    1.  - [ ] Spots are ordered by average user review rating decending
1.  - [ ] What spot details can be seen in each spot listing?
    1.  - [ ] Spot name
    1.  - [ ] Short (truncated) spot description
    1.  - [ ] Spot picture
    1.  - [ ] Link to the spot's landing page
1.  - [ ] What happens if there are no spots to view in the list?
    1.  - [ ] A DOM element tells the user that the list is empty

#### Acceptance Criteria

**given** that I am a user of the site [without regard to authorization]...<br>
**when** I arrive at the homepage **then** I see a list of spots in the local area<br>
**when** there are no spots in my local area **then** I see a message in the list indicating that the list is empty<br>
**when** I select a link for a spot **then** I am taken to the spot's landing page<br>

...
...

## Spot Landing Page

---

> **As a** user, **I want to** view a detailed page about a spot **so that I can** better understand what a spot offers through the description, location, picture and review.

**Owner**: Austin

#### Q & A

1.  - [ ] What does the spot's landing page have that it doesn't have in list view?
    1.  - [ ] Lists only contain a spot's title, picture and description
    1.  - [ ] Landing pages contain a full description of the place along with user reviews
    1.  - [ ] Buttons to add the spot to collections, including two "quick add" buttons for "Have visited" and "Want to visit", that can only be seen and used by authorized users
1.  - [ ] What can an authorized user do that an anauthorized user cannot in a landing page?
    1.  - [ ] Authorized users can select buttons "Want to visit" and "Visited" on the landing page to add them to auto-generated collections
    1.  - [ ] Authorized users can add a spot to a custom collection using a dropdown select element
    1.  - [ ] Authorized users can leave reviews for a spot if they have marked the spot as "visited"
1.  - [ ] What can be seen in the "Add to a collection" dropdown?
    1.  - [ ] A list containing _only_ the user's custom collections, not including "Have visited" and "Want to visit" collections

#### Acceptance Criteria

**given** that I **AM NOT** logged in...<br>
**when** I navigate to a spot's landing page **then** I see more granular detail about the place including reviews, a picture and a full description<br>
**when** I try to use a feature on a spot's landing page that is reserved for authorized accounts **then** I am prompted to login or register<br>
<br>

**given** that I **AM** logged in...<br>
**when** I navigate to a spot's landing page **then**, in addition to the spot's description, image, etc...

- Two collection quick-add buttons "Have visited" and "Want to visit" are available
- A selection dropdown is available to add the spot to one of my custom collections
- A "Write review" button is available _only_ when I have marked this spot as "Have visited"

...
...

## Auto-Generated Spot Collections

---

> **As an** authenticated user, **I want to** have two user spot collections on account creation **so that I can** have some collections to add to immediately upon creating my account.

**Owner**: Reed

#### Q & A

1.  - [ ] Why the need for auto-generated collections?
    1.  - [ ] Because without them there would be no way to collect spots marked "Have visited" and "Want to visit"
1.  - [ ] What is unique about auto-generated collections from other collections?
    1.  - [ ] Auto-generated spot collections do not show up in "Add to collection" dropdowns
    1.  - [ ] Auto-generated spot collections cannot be modified or deleted
1.  - [ ] How will auto-generated collections be added to accounts on creation?
    1.  - [ ] Collection relations have a field "isAutoGenerated" which is set to true, preventing deletion and modification
    1.  - [ ] Two collections records with titles "Have visited" and "Want to visit" will be created upon registration and marked

#### Acceptance Criteria

**given** that I **AM** logged in...<br>
**when** I visit a spot's landing page and select "Want to visit" or "Have visited" **then** the spot is added to a premade collection for "Want to visit" or "Have visited"<br>

...
...

## User Reviews

---

> **As an** authenticated user, **I want to** leave a review on a spot that I have visited **so that I can** share my experiences with other users.

**Owner**: Austin

#### Q & A

1.  - [ ] Who can leave a review on a spot?
    1.  - [ ] Authorized users, only
    1.  - [ ] Users who have already added that spot to their "Have visited" collection
1.  - [ ] How are reviews presented to the user?
    1.  - [ ] In a list ordered by review date decending
    1.  - [ ] A user's own review is anchored to the top of the review list irrespective of date ordering and continues to be anchored there after DOM refreshes
1.  - [ ] Can reviews be deleted after they are written?
    1.  - [ ] Reviews can be deleted by the user who wrote them
    1.  - [ ] Reviews are automatically deleted when a user removes the reviewed spot from their "Have visited" collection
1.  - [ ] Can reviews be modified?
    1.  - [ ] For the sake of simplicity, no.
1.  - [ ] What does a review consist of?
    1.  - [ ] Title (short string)
    1.  - [ ] Body (text)
    1.  - [ ] Star rating (1 to 5)

#### Acceptance Criteria

**given** that I **AM** logged in...<br>
**when** I select "Write review" on a spot landing page for a spot I **HAVE NOT** yet marked as "Have visited" **then** I am warned that I cannot write a review without first visiting the spot<br>
**when** I select "Write review" on a spot landing page for a spot I **HAVE** marked as "Have visited" **then** I am allowed to create a title, body and rating for the spot<br>
**when** I decide to remove a spot from my "Have visited" collection **then** I am warned that any related reviews will be deleted and given the option to either continue or cancel<br>

...
...
