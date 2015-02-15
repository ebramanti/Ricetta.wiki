#1. Requirements Document for Ricetta

#1.1 Introduction
Ricetta is a web application divided into three parts. The most important component is a powerful API server that provides all of the content necessary for the end-user. The second component is a front-end server, which allows for a separation of concerns between the API and the front-end logic. Finally, the third component is the Single Page Application (SPA), which provides the front-end interface for users to access and use Ricetta. Each portion has been divided as so to make the requirements for this project easier to understand, and to separate portions of development work to make each stage of work more precise.

Section 1.2 contains the functional requirements of the app, and will cover mostly app functionality performed by the API as well as expections of the Single Page Application functionality. Section 1.3 will address the performance requirements of the API, the front-end web server, and the web application that users will interact with in their browsers. Finally, Section 1.4 will address simple environment requirements so that development and deployment requirements are clearly defined for both myself and fellow developers interested in the project.

#1.2 Functional Requirements
Most of the functional requirements for Ricetta are what the user sees in the front-end web application. However, beyond user-interface functionality there is the required functionality of serving the correct information to the user using Ricetta's API. Ricetta's data-serving functionality is just as critical for the end-user as the front-end interface. Therefore, these functional requirements are structured into both front-end interface and data-serving objectives. The most important aspects of the application will come first in the functional requirements, finishing up with a general summary of the functional requirements the user should expect to see in the front-end web application.
##1.2.1 User Recipe List
The user recipe list provides an area for the user to view each of their individual recipes. From this view, users will be able to manage their own personal recipes, edit certain attributes in batch format or individually, and will allow for access to more detailed views of the full recipe by selecting one of the recipes in their list. It will also provide some basic information about whether the recipe is public or private, allowing the user to quickly know whether their recipe is in the Curator. Finally, since sharing recipes between users will exist in Ricetta, this is expected to be viewable inline with the recipe as well.
###1.2.1.1 The user shall be able to view their own personal list of recipes.
###1.2.1.3 The recipe list shall display the title and a basic description of each recipe in a user's list.
###1.2.1.3 The user shall be able to select individual recipes for more detailed viewing.
###1.2.1.4 The user shall be able to remove individual recipes from their list.
###1.2.1.5 The recipe list shall allow for multiple tagging and deletions of recipes.
###1.2.1.6 The recipe list shall allow for a user to see the last time the recipe was edited.
###1.2.1.7 The recipe list shall allow for a user to see whether a recipe was shared with them from another user.
##1.2.2 Individual Recipe View
The individual recipe view allows a user to both view and edit a specific recipe in their list. While this view is dependent upon the existence of a user recipe list, its functional requirements differ from the recipe list because of the individual data represented in a recipe. This is where the important data is stored: title, steps, ingredients and more. Therefore, the functional requirements must allow for specific attributes to be viewable to the user, allow for instantaneous persistence of edited material to the API, and a usable interface for when a user wishes to use the recipe in the kitchen.
###1.2.2.1 The individual recipe view shall allow the user to view a recipe.
###1.2.2.2 The individual recipe view shall allow a user to edit the recipe (cook time, prep time, intro, steps, ingredients).
###1.2.2.3 The individual recipe view shall allow for sharing of the recipe to other users.
###1.2.2.4 The individual recipe view shall allow for privacy toggling (public to private, or vice versa).
###1.2.2.5 The individual recipe view shall allow for auto-save on keyboard activity when editing.
###1.2.2.6 The individual recipe view shall display the original author if shared from another user.
##1.2.3 User Profile
The user profile allows for editing the public-facing profile of a user account in Ricetta. This will be a very basic view, since social networking is not an emphasis of the application. However, it does have some specific functional requirements. A user must be able to change certain aspects of their profile, as well as have basic social functionality such as following and blocking other users on the application. Therefore, the User Profile view will have requirements to meet these expectations of users.
###1.2.3.1 The user profile shall provide the user with a view of their public-facing profile in the Ricetta community.
###1.2.3.2 The user profile shall allow users to modify certain attributes of their account (name, bio).
###1.2.3.3 The user profile shall allow users to set values that have never been set before (gender, birthday).
###1.2.3.4 The user profile shall allow users to change a profile photo.
###1.2.3.5 The user profile shall allow users to block other users in the Ricetta community.
###1.2.3.6 The user profile shall allow users to see users they follow in the Ricetta community.
###1.2.3.7 The user profile shall allow users to see which Ricetta users are following them in the community.
##1.2.4 Public Recipe Curator
The public recipe curator provides one of the most important features of Ricetta: global recipe curation. For all visitors to the website, the Recipe Curator provides users without accounts a peek into the Ricetta application, and provides normal users with an excellent way to curate public recipes into their own personal lists. Functionality of this view will vary between these two types of users: account vs. no account. 
###1.2.4.1 The recipe curator shall allow for public viewing of all recipes that are marked public.
###1.2.4.2 The recipe curator shall provide functionality to sort these public recipes by categories.
###1.2.4.3 The recipe curator shall provide the user a way to search all public recipes.
###1.2.4.4 The recipe curator shall provide the user a way to sort public recipes by their tags.
###1.2.4.5 The recipe curator shall provide a list of the most popular tags in the curator.
###1.2.4.6 The recipe curator shall provide a list of trending recipes, determined by most views per week.
##1.2.5 Front-End Web Application Interface
While many different aspects of the front-end web application have been defined above, this section allows for an explanation of general interface functions that span the entire app. Therefore, while the functional requirements in this section are more general and provide information that applies to all of the previous sections, there are a few functional requirements of the interface that can not be specifically designed to any category except the entire Ricetta application experience.
###1.2.5.1 The user shall be able to access a navigation bar that allows for access to different portions of the Ricetta app.
###1.2.5.2 A user shall be able to access any part of the app from any state from the navigation bar.
###1.2.5.3 The web application shall provide the ability to sign out from anywhere within the application.
###1.2.5.4 The web application shall be able to quickly switch between views without the need for a redirect.
###1.2.5.5 A user shall be able to view the public recipe curator without the need for a user account.
###1.2.5.6 The web application shall allow for signup at any time from either the recipe curator view or the landing page.

#1.3. Performance Requirements
Performance is an important consideration for Ricetta. Users need quick ways to access their own personal recipes in order to meet the initial product expectations. Since Ricetta is being designed to digitize cookbooks and remove a user's need for paper copies of recipes, good performance is even more critical than ever for Ricetta's goals. Below are a listing of the requirements Ricetta must meet for the end-user.
##1.3.1 Recipe List Search
As a user's recipe list gets longer, users will depend on fast search performance in order to retrieve a recipe they want. While sorting functionality by tag is provided, many users find it faster to just perform a search to get what they are looking for. Therefore, these expected performance requirements are listed below.
###1.3.1.1 A search of a user's recipe list shall take less than 10 seconds.
###1.3.1.2 An advanced search of a user's recipe list (which includes specific attributes) shall take less than 5 seconds.
This requirement is listed with less time due to the more specific nature of the query itself. This only applies if the search is performed on multiple specific attributes of the recipe in a user's list.
##1.3.2 Recipe List Filtering
In addition to search, sorting a list is an important performance consideration. Much like search, users depend on sorting functionality to sort their recipes. Attributes like last saved or most made recipes will provide a user with access to his recipes even faster.
###1.3.2.1 The recipe list shall be able to filter the user's personal list in 5 seconds or under, depending on the constraint.
###1.3.2.2 The recipe list shall be able to sort a user's personal list by tag in under 5 seconds.
##1.3.3 Curator Search
Curator search functionality is of given importance: it allows a user to look through all globally curated recipes, and quickly add things to their own personal list. However, since this portion of the database is large, it is necessary for some consideration to be taken in regards to performance. Therefore, the performance expectations of the Recipe Curator are listed below.
###1.3.3.1 A user shall be able to search the curator for any recipe in under 10 seconds from the time of request submission.
###1.3.3.2 A user shall be able to sort the current viewed recipes by tag within 5 seconds of the time of sort by tag request.
##1.3.4 Front-End Interface Performance
Below are some basic front-end interface expectations. These are included specifically regarding the performance of the front-end MVC framework that users will view whenever they login to the site, and the expectation of this framework in the browser.
###1.3.4.1 The front-end interface shall be able to switch between views of the application almost instantaneously (less than 1 second).
Since Ricetta is structured using views in a Single Page Application (SPA), this expectation is consistent with the expected performance of front-end MVC web frameworks.
###1.3.4.2 The front-end interface shall provide pagination of information in order to maintain the performance of the web application.

#1.4. Environment Requirements
Ricetta takes two different environments into account: development, and the user's experience of the environment post-deployment. With development, a few frameworks need to be considered and moved to their proper places in order to properly test the environment. After execution and deployment, the end-user must meet some basic requirements as well in order to use the product.
##1.4.1 Development Environment Requirements
One of the requirements in development for Ricetta is the use of the `$GOPATH` for the proper function of the Ricetta API. Since the application code is divided into API and front-end server for the single-page application, the proper dependencies will need to be installed for the front-end server as well.
##1.4.2 Execution Environment Requirements
Ricetta is a web application, therefore the application requires a browser environment for execution. The web application will support Chrome and Safari at launch. Therefore, a user will only require these specifications to run the app after deployment. Below are Chrome minimum system requirements, since this browser represents the greater set of platforms.

      Category           Requirement
      ----------------   -----------------
      Processor          Intel Pentium 4 or later
      Hard Drive Space   350 MB
      RAM                512 MB
      OS                 Win XP or later, 
                         OS X 10.6 or later,
                         Ubuntu 12.04+, 
                         Debian 7+, 
                         OpenSuSE 12.2+, 
                         Fedora Linux 17

-----
### Instructor Notes and Feedback Comments
#### Introduction Section
1. Nice description here.  Fix "as so to" to say "so as to" near the end of paragraph 1.
2. General note: Specify your "shall" statements from the system point of view: "The system shall ...." rather than "the user shall be able to ...."
3. You say there are three parts, but you describe five parts in your document.  Maybe expand the description a but to tell which of the "three parts" concerns which of the five sub-sections in your requirements.

#### Functional Requirements Section
1. Missing requirement 1.2.1.2 (mis-numbered?) -- this would be a good place to insert a requirement that says what the recipe display list will appear; will it be a table?  A drop down list? A single web page with a div for each recipe?
2. 1.2.1.3 -- What is the mechanism for the user to select recipes?  Clicking on them?  What "will" happen when a recipe is selected?  At least 2-3 more requirements here.
3. 1.2.1.4 -- What is the mechanism for the user to remove recipes?  Clicking on them?  With a button?  With an icon?  What "will" the user see when the recipe is deleted?  At least 5-6 more requirements here.
4. 1.2.1.5 -- What is the mechanism for attached tags?  With a button?  With an icon?  How are the multiple selections done?  At least 2-3 more requirements here.
5. 1.2.1.6 -- What is the mechanism for displayed date for the recipe, meaning what does the application display to the user?  At least 4-5 more requirements here.
6. 1.2.1.7 -- How is the shared link displayed, meaning what does the application display to the user?  At least 2-3 more requirements here.
7. 1.2.2.2 -- Break this into a requirement and a "should" statement containing the parenthetical; "For example, entry of the cook time, prep time, steps, and ingredients should all be supported."
8. 1.2.2.3 -- What is the mechanism for the user to share recipes? With a button? With an entry field?  How will the other user be identified?  How will the user FIND the person's ID with which to share?  Several more requirements here.
9. 1.2.2.4 -- What is the mechanism for toggling?
10. 1.2.2.5 -- What is the mechanism/algorithm for auto-save?  How often will it occur?  Several more requirements here.
11. 1.2.3.2 and 1.2.3.3 -- break the parentheticals into "will" statements as I've described previously.
12. 1.2.3.4 -- what about adding the photo in the first place?  What is the maximum size of the photo?  What types of graphics are supported?  Several more requirements here.
13. 1.2.3.5 -- How is blocking accomplished from the user point of view (button, checkbox, etc.)?  What does the blocked user see?  What if any method is available to protest the blockage?
14. 1.2.3.6 -- What is meant by "see" other users?  Will the application facilitate dating?  I think you mean "see the profile of" other users.
15. 1.2.4.1 -- What is the mechanism for marking recipes "public"?  Specify.
16. 1.2.4.2 -- What is the mechanism for sorting?  Specify.
17. 1.2.4.3 -- Good place for a "will" statement...
18. 1.2.4.5 -- How is "most popular" determined?  Will this be kept in the database or will there be a "business logic" algorithm to determine it at the time the query is made?
19. 1.2.5.4 -- What is meant by the term "redirect"?  This needs explaining.

#### Performance Requirements Section
1. 1.3.1.2 -- Is it the case that more specific search will be faster than general search?  It's often been my experience that the opposite is true.  Also, what specific attributes will be allowed in search, and what mechanism will be employed to allow their selection?
2. 1.3.2.1 -- What filter criteria are provided?
3. 1.3.4.2 -- What is the mechanism for pagination division?

#### Environment Requirements Section
1. This section is fine, with two exceptions.  First, in 1.4.1 what are the "proper dependencies"?  These must be specified.  Second, I like how you specified Chrome requirements as the baseline, but how do you know that Chrome "represents the greater set of platforms"?  Making a claim requires some backup citation...
