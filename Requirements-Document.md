#1. Requirements Document for Ricetta

#1.1 Introduction
Ricetta is a web application divided into three parts. The most important component is a powerful API server that provides all of the content necessary for the end-user. The second component is a front-end server, which allows for a separation of concerns between the API and the front-end logic. Finally, the third component is the Single Page Application (SPA), which provides the front-end interface for users to access and use Ricetta. Each portion has been divided in order to make the requirements for this project easier to understand, and to separate portions of development work to make each stage of work more precise.

These three components of the app are divided amongst three different types of requirements: functional, performance and environment requirements. Section 1.2 contains the functional requirements of the app, and will cover mostly app functionality performed by the API as well as expections of the Single Page Application functionality. Section 1.3 will address the performance requirements of the API, the front-end web server, and the web application that users will interact with in their browsers. Finally, Section 1.4 will address simple environment requirements so that development and deployment requirements are clearly defined for both myself and fellow developers interested in the project.

#1.2 Functional Requirements
Most of the functional requirements for Ricetta are what the user sees in the front-end web application. However, beyond user-interface functionality there is the required functionality of serving the correct information to the user using Ricetta's API. Ricetta's data-serving functionality is just as critical for the end-user as the front-end interface. Therefore, these functional requirements are structured into both front-end interface and data-serving objectives. The most important aspects of the application will come first in the functional requirements, finishing up with a general summary of the functional requirements the user should expect to see in the front-end web application.
##1.2.1 User Recipe List
The user recipe list provides an area for the user to view each of their individual recipes. The system shall be able to manage personal recipes, edit certain attributes in batch format or individually, and allow for access to more detailed views of the full recipe by selecting one of the recipes in the list. It will also provide some basic information about whether the recipe is public or private, allowing the user to quickly know whether their recipe is in the Curator. Finally, since sharing recipes between users will exist in Ricetta, this is expected to be viewable inline with the recipe as well.
###1.2.1.1 The system shall be able to display a user's personal list of recipes.
###1.2.1.2 The system shall display personal recipes in a list format.
  - The list should display to the left of the page.

###1.2.1.3 Each recipe element in the list shall display the title of each recipe.
###1.2.1.4 Each recipe element in the list shall display a basic description of each recipe.
###1.2.1.5 Each recipe element in the list shall display a date last modified for each recipe.
###1.2.1.6 Each recipe element in the list shall display the tags for each recipe.
###1.2.1.7 The system shall allow for recipes to be selected by clicking it from the recipe list.
###1.2.1.8 The system shall allow the user to select individual recipes for more detailed viewing.
  - The individual recipes should display to the right of the recipe list.

###1.2.1.9 The system shall allow for removal of individual recipes from a recipe list.
###1.2.1.10 The system shall allow for removal of individual recipes by clicking a button.
###1.2.1.11 The system shall allow for batch deletions of recipes by selecting a batch select button.
###1.2.1.12 The system shall allow for batch selection of recipes by selecting a checkbox.
###1.2.1.13 The system shall confirm batch deletions by clicking on a batch delete button.
###1.2.1.14 The system shall update the recipe list with the deleted items removed.

###1.2.1.15 The system shall allow for tags to be added to individual recipes.
###1.2.1.16 The system shall provide a button for tags to be added to recipes in the list.
###1.2.1.17 The system shall allow for batch additions of tags to multiple recipes in the list.
###1.2.1.18 The system shall provide a button to perform these batch adds of tags to the recipes.
###1.2.1.19 The system shall update the recipe list with the new tags added.

###1.2.1.20 The system shall allow for a user to see whether a recipe was shared with them from another user.
###1.2.1.21 The system shall allow for users to view pending shares from a drop-down menu.
###1.2.1.22 The system shall allow for users to add pending shares to their recipe list from a drop-down menu.
##1.2.2 Individual Recipe View
The individual recipe view allows a user to both view and edit a specific recipe in their list. While this view is dependent upon the existence of a user recipe list, its functional requirements differ from the recipe list because of the individual data represented in a recipe. This is where the important data is stored: title, steps, ingredients and more. Therefore, the functional requirements must allow for specific attributes to be viewable to the user, allow for instantaneous persistence of edited material to the API, and a usable interface for when a user wishes to use the recipe in the kitchen.
###1.2.2.1 The system shall allow the user to view a recipe.
###1.2.2.2 The system shall allow a user to edit an individual recipe.
  - The system should allow for editing of the cook time, prep time, intro, steps, and ingredients.

###1.2.2.3 The individual recipe view shall allow for sharing of the recipe to other users via a modal interface.
###1.2.2.4 The system shall open this sharing modal with a button contained in the individual recipe view.
###1.2.2.5 The system shall provide a field for the user to be shared to.
  - The field should accept valid email addresses of Ricetta users.
  - The field should provide drop-down autocomplete.

###1.2.2.6 The system shall allow for privacy toggling using a switch (public to private, or vice versa).
###1.2.2.7 The system shall allow for auto-save on keyboard activity when editing.
###1.2.2.8 Saving shall be performed when keyboard presses cease in editing mode.
###1.2.2.9 The system shall provide a way to end editing using a button.
  - The system should provide this button towards the bottom right of the editing view.

###1.2.2.10 The system shall display the original author if shared from another user.
##1.2.3 User Profile
The user profile allows for editing the public-facing profile of a user account in Ricetta. This will be a very basic view, since social networking is not an emphasis of the application. However, it does have some specific functional requirements. A user must be able to change certain aspects of their profile, as well as have basic social functionality such as following and blocking other users on the application. Therefore, the User Profile view will have requirements to meet these expectations of users.
###1.2.3.1 The system shall provide the user with a view of their public-facing profile in the Ricetta community.
###1.2.3.2 The system shall allow users to modify certain attributes of their account.
  - The system will allow for name and bio editing.

###1.2.3.3 The system shall allow users to set values that have never been set before.
  - The system will allow for gender and birthday modification if never set before.

###1.2.3.4 The system shall allow users to add a profile photo.
###1.2.3.5 The system shall allow users to add a photo on account creation.
###1.2.3.6 The system shall allow users to add a photo after an account is created.
###1.2.3.7 The system shall allow users to modify their photo from the view.
###1.2.3.8 The system shall allow images less than 3MB in size.
###1.2.3.9 The system shall allow JPEG, GIF and PNG file formats for the profile photo.

###1.2.3.10 The system shall allow users to block other users in the Ricetta community.
###1.2.3.11 The system shall provide a field of current users blocked in the view.
###1.2.3.12 The system shall provide a form field for users to add a blocked user.
  - The system should accept usernames in this form field.
  - The system should provide a button next to this field to add the user as blocked.

###1.2.3.13 The system shall allow users to see the profile of other users in the Ricetta community.
###1.2.3.14 The system shall allow users to see which Ricetta users are following them in the community.
##1.2.4 Public Recipe Curator
The public recipe curator provides one of the most important features of Ricetta: global recipe curation. For all visitors to the website, the Recipe Curator provides users without accounts a peek into the Ricetta application, and provides normal users with an excellent way to curate public recipes into their own personal lists. Functionality of this view will vary between these two types of users: account vs. no account. 
###1.2.4.1 The system shall allow for public viewing of all recipes that are marked public.
  - The user should not be able to see public versus private in this view.
  - The system should only respond with public recipes in this view.

###1.2.4.2 The system shall provide functionality to sort these public recipes.
  - The system will provide categories, such as by tag(s) or title.

###1.2.4.3 The system shall provide this sorting using a button interface with the categories listed above.

###1.2.4.4 The system will provide the user a way to search all public recipes.
###1.2.4.5 The system shall provide the user a way to sort public recipes by their tags.
###1.2.4.6 The system shall provide a list of the most popular tags in the curator.
  - The system should determine the most popular tags by most recipes contained within a tag.

###1.2.4.7 The recipe curator shall provide a list of trending recipes.
  - The system should determine these trending recipes by most views per week.

##1.2.5 Front-End Web Application Interface
While many different aspects of the front-end web application have been defined above, this section allows for an explanation of general interface functions that span the entire app. Therefore, while the functional requirements in this section are more general and provide information that applies to all of the previous sections, there are a few functional requirements of the interface that can not be specifically designed to any category except the entire Ricetta application experience.
###1.2.5.1 The user shall be able to access a navigation bar that allows for access to different portions of the Ricetta app.
###1.2.5.2 A user shall be able to access any part of the app from any state from the navigation bar.
###1.2.5.3 The web application shall provide the ability to sign out from anywhere within the application.
###1.2.5.4 The web application shall be able to quickly switch between views without the need for a redirect.
  - As defined above, a Single Page Application (SPA) allows for requests to be made and views to be swapped without the need for a page redirect/refresh. All "pages" are stored as partial HTML files, part of a larger layout. This allows for an extremely responsive user interface for web applications.

###1.2.5.5 A user shall be able to view the public recipe curator without the need for a user account.
###1.2.5.6 The web application shall allow for signup at any time from either the recipe curator view or the landing page.

#1.3. Performance Requirements
Performance is an important consideration for Ricetta. Users need quick ways to access their own personal recipes in order to meet the initial product expectations. Since Ricetta is being designed to digitize cookbooks and remove a user's need for paper copies of recipes, good performance is even more critical than ever for Ricetta's goals. Below are a listing of the requirements Ricetta must meet for the end-user.
##1.3.1 Recipe List Search
As a user's recipe list gets longer, users will depend on fast search performance in order to retrieve a recipe they want. While sorting functionality by tag is provided, many users find it faster to just perform a search to get what they are looking for. Therefore, these expected performance requirements are listed below.
###1.3.1.1 A search of a user's recipe list shall take less than 10 seconds.
###1.3.1.2 An advanced search of a user's recipe list (which includes specific attributes) shall take less than 10 seconds.
This requirement is listed with similar time due to the persistance solution Neo4J. Even though the query is more specific, nodes and relationships provide quick traversal to the response. This only applies if the search is performed on multiple specific attributes of the recipe in a user's list. Allowed advanced attributes are tags and modified date.
##1.3.2 Recipe List Filtering
In addition to search, sorting a list is an important performance consideration. Much like search, users depend on sorting functionality to sort their recipes. Attributes like last saved or most made recipes will provide a user with access to his recipes even faster.
###1.3.2.1 The recipe list shall be able to filter the user's personal list in 5 seconds or under, depending on the constraint.
Filtering options include alphabetically, date modified, date created, and by tag.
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
This pagination will be included in the API endpoints of Ricetta. This will allow a certain-sized response to be returned, with a maximum limit set within the API codebase.

#1.4. Environment Requirements
Ricetta takes two different environments into account: development, and the user's experience of the environment post-deployment. With development, a few frameworks need to be considered and moved to their proper places in order to properly test the environment. After execution and deployment, the end-user must meet some basic requirements as well in order to use the product.
##1.4.1 Development Environment Requirements
One of the requirements in development for Ricetta is the use of the `$GOPATH` for the proper function of the Ricetta API. Since the application code is divided into API and front-end server for the single-page application, Node.js will need to be installed for the front-end server as well.
##1.4.2 Execution Environment Requirements
Ricetta is a web application, therefore the application requires a browser environment for execution. The web application will support Chrome and Safari at launch. Therefore, a user will only require these specifications to run the app after deployment. Below are Chrome and Safari minimum system requirements, respectively.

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
                         
      
      Category           Requirement
      ----------------   -----------------
      Processor          Intel Processor
      OS                 OS X 10.7.4 or later