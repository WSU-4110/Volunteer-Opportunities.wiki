# Sprint 1

### Parsa Nematollahe

For sprint 1, I completed a functional explore page. The explore page allows users to view listings from organizations. The listings require backend calls to the database, and the data is represented accurately on the page. However, there are some additional aspects to the listings I would like to modify/add.

* Firstly, there are aesthetic changes I would like to make: have a black background behind the images so that all the images look uniform and add an appropriate amount of spacing to the text in the listngs. 

* Secondly, I would like to add filtering features to the listings based on the talents; one possibility would be to explicitly state the talents you would like to filter for (**FR-10 \<Search for Keywords\>**) and another possiblity would be to filter by the talents that you have listed on your profile (**FR-12 \<View Compatible Listings\>**). For sprint 1 I planned on starting these features and now for sprint 2 I wish to complete these 2 features.

### Ian Crowe-Sittig

For sprint 1 I worked on the forms for organization and volunteer along with their associated viewer pages.  Since I focused mostly on backend for the sprint 1 presentation some of the pages need more styling. 

For sprint 2 I plan to work on [FR-7] to allow users to Edit their picture by implementing file storage in an AWS bucket.  Next is to improve the styling and overall look of the pages.  The third is to decide how to display listings and organizations on the Organization and Volunteer pages.

### Jacob Ulbrich

For sprint 1, I created the home page for the website. I wanted to make a good looking page for the user to see as soon as they get on the site and provide the user with information of our page.

- However, after the sprint 1 presentation I realized that there are a few changes I wanted to implement on my page. An example of this would be a carousel for all of our profiles instead of listing all of them. 

- I also want to implement some animations on my page to make the site look more sleek. An example of this would be a typewriter at the top of the page instead of just plain text. Along with this, I want to implement something like an image slideshow to go along with the typewriter to make the page look more professional.

### Sebastian Newberry

For sprint 1, I was able to setup all of the platforms and third-party services that our website is going to use. I setup the general structure of our database including the columns and tables that we are going to use in our website. We are still adjusting things as we go, and we are still making changes to our schema, but we are getting very close to finalizing this part of our website.

Additionally, I helped work on some of the features of the site. I worked on:

- Configuring a toggle switch to allow users of the website to switch between volunteer and organization profiles. I implemented a Zustand store to make getting the current status of a user as a volunteer or organization very easy.
- Creating the navigation bar and setting up links to all of the other pages. I also setup 404 pages, and error pages for debugging purposes and just in case the user does something unexpected.
- A messaging page where a user is able to initiate conversations with other users. I am planning on implementing the messaging functionality of the website into this page eventually. For now, it is just a page to initiate conversations with other volunteers on the platform. I will add to this functionality in sprint 2 to allow for users to initiate conversations with organizations and also for users to message each other within conversations.

### Loc Phan

For sprint 1, I created the simple version of the viewer pages. These pages allow volunteers to view organization profiles and organizations to view volunteer profiles. The pages work but they could look better and more professional.

For sprint 2, I want to focus on enhancing the overall look of the pages to make them more visually appealing. I also plan to improve the spacing of the page because it feels a bit crowded. I will give the contents more room by adding proper spacing between each sections.

# Sprint 2

### Parsa Nematollahe

For sprint 2, I updated the aesthetics of the explore page and its listings, I created various search bars that users can use to find their desired listing, and I started working on an edit page for listings so that elements of that listings can be modified and additional talents can be added.

For sprint 3, I wish to add deadline, date, and contact information to the listings, add a search compatible listing button to the explore page, make aesthetic changes to the navigation bar and the chatting page, and complete the edit listing page.

### Ian Crowe-Sittig

For sprint 2 I worked on the setting up s3 to be used to store images on the bucket. Also added the image upload to organization and user pages

For sprint 3 I want to continue working on s3 and the edit pages adding fields and trying to improve the appearance of the pages.

### Jacob Ulbrich

For sprint 2, I focused on updating the home page to add some visual effects to make the page look more professional. I first added a typewriter at the top of the page to catch the eye of the user. I also added a carousel at the bottom of the page as previously it was just one long list. I added an auto-scroll function on the carousel as well as some minor design changes at the end of the sprint.

For sprint 3, I want to implement a different typewriter as it would fit better for our site and implement an image slideshow. I am also going to help with any aesthetic changes to the other pages and assist with the messaging page as needed.

### Sebastian Newberry

For sprint 2, I completed the messaging page. I was able to grab all of the messages and conversations from the database that belong to an organization or a volunteer. I also was able to configure the database to support group chats so that we can add people to conversations. Lastly, I added support for creating conversations between two organizations, one volunteer and one organization, and two volunteers.

For sprint 3, I plan on working on fixing the frontend and styling for most of our pages. I also plan on adding some functionality to the explore page to allow organizations to post listings that have a desired number of people and potentially listings that seek a desired number of people with specific talents. I also want to help configure adding groups and users to a conversation. Lastly, I plan on helping others integrate websockets into the messaging page.

### Loc Phan

For Sprint 2, I worked on improving the design of the viewer pages to make them look cleaner and more professional. I added new elements, rearranged the content to improve the layout, and focused on making the page easy to read and use. I also created a login page that allows users to sign in with their Google accounts, making it quicker and easier for them to access their profiles.

For Sprint 3, I plan to add a map feature to the organization viewer page. This will let organizations enter their address, which will then show up as a pin on the map. Additionally, I will focus on wrapping up all my pages, making sure each is fully complete and consistent with the project’s overall design and functionality.

# Sprint 3

### Parsa Nematollahe

For Sprint 3, I focused on functional and aesthetic features on the explore and edit page. I implemented various UI improvements to the explore and edit page, and I implemented a pagination on the explore page so that users can more easily explore through all the listings. 

### Ian Crowe-Sittig
For Sprint 3, I focused of debugging the s3 interface.  I added delete from s3 to the listings for when a listing is deleted. I made some changes to the User Interface of the other forms pages. Finally I spent worked on setting up the build script and integrating the unit tests for CI.

### Jacob Ulbrich

For Sprint 3, I focused all of my time on completely finishing the website's home page. I implemented a different typewriter component and added an image slideshow that moves in sync with it. I also made a few small UI changes to the page as well. Lastly, I edited some of the text and images to make the page look better on smaller windows.

### Sebastian Newberry

For Sprint 3, I focused on finishing all features of the messaging, and also helping out with the explore page. I helped with the aesthetics and design of the explore page, and I also implemented realtime messaging into the messenger that I have been working on throughout the project. I was also able to add the feature of adding other users to a conversation, and I was able to finish all of the group chat functionality around the messaging feature. I was also able to implement mapbox into our forms to allow for addresses to be searched and verified, and to also display maps with markers on them to show where listings were taking place.

### Loc Phan

For Sprint 3, I worked on making the organization viewer page look better and work well on mobile devices. I improved the layout, fixed spacing issues, and made sure the design looks good on different screen sizes. I also added a new feature that shows a list of volunteers for the listings directly on the organization viewer page. This makes it easier for organizations to see and manage volunteers for their opportunities.
