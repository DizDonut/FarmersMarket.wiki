Title Page
 - Purpose
 - Technologies Used
	- CSS/Visual libraries
		-Materialize
	- Javascript Libraries
		-JQuery
		-Moment.js
	- APIs
		-USDA --> Farmers Market Directory
		-Google --> Embed Maps
		-Apifier --> Web Crawler to Scrape Web Elements
- Demonstration
	- Search functionality with ZIP validation
		-Validation built into USDA API
	- In season foods for North America
		-Grab current date and look for month
		-Apifier uses current month and scrapes eattheseasons.com
		 looking for foods within that month
		-loop through food results, trim as needed, splices into
		 food arrays
		-append foods to the DOM via table format
	- Utilize Google Maps Embed API to search for Farmers Markets
	  near the zip code that the user specifies
		-display results in a dynamically created iframe
	- Dynamically create collapsible elements with the name of farmers
	  market, and how many miles away it is from the zip code search
	- On click on the collapsible header:
		-make a second AJAX call using the USDA API to pull back the
		 details of the specific farmers market that was clicked
		-dynamically create elements to store and display details
		 such as address, products currently advertised, and a separate
		 google map link
		-dynamically create a comment button, where users can leave reviews
		 of the specific market
			-on click of the comment button, open a modal with a form
			 and a star rating
			-on submit of the form, save the data into firebase
	- We store the following elements in firebase
		-Zip Codes Searched
			-provide feedback on what zips are the most popular searches
		-Comments
			-comments pertaining to specific farmers market
			-display the 3 most recent comments on the collapsible body
		-Ratings
			-ratings for specific farmers markets
			-average star rating displays on the collapsible body

			 
