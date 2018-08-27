### Assignment Frontend : 

**Objective** :  Build a netflix type feature . You can visit netflix.com and even get an idea, what we are only trying to test is if you can build a sample page which looks something like that of netflix using basic knowledge of javascript / css / html / ajax .

The app does 2 things :  
1. Gives you a search feature where you can search from given list of tv shows .  
2. You can view the trailer and details of a selected show . 

We will provide you with a json data . Sample of that json is :  

```javascript

{
	"shows": [
		{
			"title": "House of Cards",
			"year": "2013–",
			"description": "A Congressman works with his equally conniving wife to exact revenge on the people who betrayed him.",
			"poster": "hoc.jpg",
			"imdbID": "tt1856010",
			"trailer": "NTzycsqxYJ0"
		},
		{
			"title": "Daredevil",
			"year": "2015–",
			"description": "A blind lawyer with his other senses superhumanly enhanced fights crime as a costumed superhero.",
			"poster": "dd.jpg",
			"imdbID": "tt3322312",
			"trailer": "m5_A0Wx0jU4"
		}
	]
}

```

**Use this link  [Complete Assignment JSON](https://s3-ap-southeast-1.amazonaws.com/assignments-interview/react-js/data.json) to get the complete json while doing the assignment .**

**All the images to be used can be found at** -> 
[All Images Zip File](https://s3-ap-southeast-1.amazonaws.com/assignments-interview/react-js/img.zip)

The json has a key ‘shows’ which contains a list of shows and their details like title, year, imdbID etc . We have provided a list of 21 shows in the complete json for the assignment.

On page load the web app will show all the shows and a search box in the header . The user can use the search box to filter the shows shown or click on one of the shows . 


Page load view :   

![On Page Load](	https://s3-ap-southeast-1.amazonaws.com/assignments-interview/react-js/On_Page_Load.jpg)

View when doing some search : 

![When_using_search](https://s3-ap-southeast-1.amazonaws.com/assignments-interview/react-js/when_using_search.jpg)



When one of the show is clicked the view will change to details page where we can see the details of the show . The details page other than the details already in the json provides two relevant data :

 * The imbd rating of the show .
 * The trailer of the show .

Details Page View : 

![Details Page](https://s3-ap-southeast-1.amazonaws.com/assignments-interview/react-js/Details_Page.jpg)



To get the imbd rating there is a simple api ->  
http://www.omdbapi.com/?apikey=<API Key>i=< imdbID >    
Eg. http://www.omdbapi.com/?apikey=<Api Key>i=tt2372162   
You have the imdbID for all the shows in the json already . On hitting the api you get a response which will have the **imdbRating** . You have to use this response to display the rating on the details view as shown in the image above.

You can generate a API key from the following url ->
http://www.omdbapi.com/apikey.aspx

and select **FREE (1,000 daily limit)** option to generate an API for this project.

The trailer can be shown using a iframe  
Eg. usage :   

    <iframe src="https://www.youtube-nocookie.com/embed/m5_A0Wx0jU4?rel=0&amp;amp;controls=0&amp;amp;showinfo=0" frameborder="0" allowfullscreen=""></iframe> 
 

https://www.youtube-nocookie.com/embed/< trailer >  where  trailer is already available in the json for each show .

**Note ::**

Things to be analyzed from the assignment: 

1. Code quality to be shown with optimal use of modules / organized code .
2. Try to follow the best practices of any library/framework you use . 
3. The css does not have to be exact, but the functionality should be clear to understand where to click .
4. Try to make use of any javascript library to maintain the application state
4. Subsequent rounds may be based on modifications to assignment so have thorough grasp on how and why your code works. 
5. We have kept this assignment close to a real world use case . Feel free to think and add something more to the feature . 
6. Additional knowledge Async Programming in Javascript , Core Javascript (clear understanding of closures / variable hoisting ) , ES6 , any other modern JS frameworks (Angular2 / Ember / React / Vue .. you can also surprise us with the same assignment done in an additional framework :) ) will help you stand out among candidates . 

We at Porter love to build amazing features with new technologies . 
Hope you have fun with the assignment and learn or try to do something new . 