When utilizing Essence as a full-fledged tool, the goal is to create a **Display** of data retrieved from an API. That's the framework in a nutshell. That **display** is composed of a **List** of individual **Profiles** which are the formatting of those retrieved records in a visually pleasing (or functional) way.

The **Display** class is part of the **view** portion of the MVC pattern. The profile data is the **model** portion, and the APIFactory acts as a **"model generator."** It is it's own beast; an anti-pattern if there ever was an anti-pattern, you get the picture. It's unique superpower is it's use of static properties and methods, whereby the act of extending it is essentially creating an instance of the extended class. One of the inherited methods is getProfiles, and this is the API engine's main purpose; to define the API for a single type of content and retrieve records via it's getProfiles method.

It's static properties and methods include:

* **getProfiles**: Accepting (as an argument) a key/value object of query parameters that would be passed in to the body of a post request, or query parameters in the url.

* **endpoint**: (optional) The url for the resource.

* **cache**: Provides a very basic caching mechanism that can be used for profiles. Fetched profiles can be stashed based on the query parameters; i.e. if it has records stashed that used the same query parameters as those passed in, it will pull up those instead of performing the same query again.


**Among the instance properties are:**

* **fields**: (optional) An array of keys for the fields we'll be using from records retrieved by the API.

* **templates**: (optional) This one is a little controversial, as templates aren't related to data, but they are associated with the retrieved records. Thus, they are simply passed along (as another attribute of the profile( for the Display to process.

* **displayProps**: (optional) Along with the templates, there are a number of other properties that a given profile needs to pass along to the Display in order to render. The viewProps are simply that. And they include the templates, fields, metadata, along with any "hooks" that the profile needs to utilize during the render process. Pagination in particular, is an important piece of metadata often retrieved from the external API. Metadata meaning any additional properties that aren't used for the display of the profile; but still need to be passed along and used by the View (Display).

**Rough example:**

    class  Book  extends  APIFactory;

    Book.endpoint  =  'https://jsonplaceholder.typicode.com/comments'
    Book.fetchProfiles  =  function(params) {

    /* Just a quick and dirty string method for tacking url params to the end of a url */
    const  endpoint  =  this.createEndpoint(this.endpoint,params);
    
    fetch(endpoint)
    .then(response  =>  response.json())
    .then(json  =>  json)
    
    }
    const  BooksDisplay  =  new  Display(Book)
    Display.execute()


In this sense, the Display and the API are linked to the point that you literally pass in an API factory instance to the Display to cement that association. It relies on the Model for not just the raw data, but all of it's other unique properties related to how it's displayed, or that have an impact on re-rendering. 

In summary: **The main thing to keep in mind is that there are no hard fast rules surrounding the APIFactory.** It just needs to have a method for retrieving records, and any other functionality can be implemented on a case-by-case.