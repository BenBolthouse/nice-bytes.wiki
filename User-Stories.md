### **As an** unauthenticated user, **I want to** authenticate myself **so that I can** access my privileged content.

#### Acceptance Criteria
1. **Given** that I am not logged in and have an account, **when** I arrive at any page of the website **then** the website presents me an option to login to my account, **then** I input and submit my email and password and, **then** finally, I arrive back at the page that I was visiting to continue browsing as an authenticated user.

### **As an** unauthenticated user without an account, **I want to** create an account **so that I can** access privileged content.

#### Acceptance Criteria
1. **Given** that I am not logged in and do not have an account, **when** I arrive at any page of the website **then** the website presents me an option to create an account, **then** I input and submit the minimum criteria for having an account, **then** the website automatically logs me in with my account details, **then** finally, I arrive back at the page that I was visiting to continue browsing as an authenticated user.

### **As an** authenticated user, **I want to** view a list of restaurants (spots) **so that I can** visit, eat/drink and then rate and review my experience.

#### Acceptance Criteria
1. **Given** that I am logged in, **when** I arrive at the homepage **then** I see a list of spots in the area that I could visit and review.

### **As an** authenticated user, **I want to** view a detailed page about a spot **so that I can** better understand what a spot offers through the description, location and pictures.

#### Acceptance Criteria
1. **Given** that I am logged in, **when** I arrive at the homepage **then** I see a list of spots in the area that I could visit and review, **then** I can select a spot to learn more, **then** I am directed to a page dedicated to the spot, **then** finally, I can view pictures of and read more about the spot.

### **As an** authenticated user, **I want to** have three user spot collections on account creation **so that I can** have some collections to add to immediately upon creating my account.

#### Acceptance Criteria
1. **Given** that I am logged in and previously created an account, **when** I mark spots as "want to visit", "visiting" or "have visited" **then** I want the website to put those spots in auto-generated collections of the same name.

### **As an** authenticated user, **I want to** mark that I want to visit a spot **so that I can** keep track of the spots that I want to visit.

#### Acceptance Criteria
1. **Given** that I am logged in and I am viewing the page of a spot I want to physically visit, **when** I select the "Want to visit" button **then** the spot will be added to my auto-generated "want to visit" collection.

### **As an** authenticated user, **I want to** mark that I have visited a spot **so that I can** keep track of which spots I have visited.

#### Acceptance Criteria
1. **Given** that I am logged in and I am viewing the page of a spot I have physically visited, **when** I select the "Visited" button **then** the spot will be added to my auto-generated "have visited" collection.

### **As an** authenticated user, **I want to** write a review on a spot that I have visited **so that I can** share unique insight with other users about my experiences.

#### Acceptance Criteria
1. **Given** that I am logged in and I am viewing the page of a spot I have physically visited, **when** I select the "Write a review" button **then** I can write and submit a detailed review with a title and a one-to-five star rating, **then** my review will be added immediately to the top of the list of reviews of other users who have visited that spot.

### **As an** unauthenticated user, **I want to** see a list of spots on the homepage ordered by highest rated restaurants first **so that I can** view the most popular restaurants in my town.

#### Acceptance Criteria
1. **Given** that I am an unauthenticated user, **when** I visit the home page of NiceBytes **then** I see a list of spots that are ordered by highest spot rating.