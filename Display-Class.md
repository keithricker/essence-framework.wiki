
## The Display Class:

***Arguments:***
1.  a ***factory class*** (class) for retreiving the desired records,
2.  a ***config object:*** (object) key/value pairs (optional).

**The Factory:** includes a static method that returns an array of ***profiles*** (records). Each record being an object with key/value pairs representing the data: i.e. { author:"JK Rowling", book: "Harry Potter" }

First you would extend the Base Factory Class (**APIFactory**) and define a ***getProfiles*** method that accepts filtering options (i.e. { author: "Mark Twain" } returns all books by Mark Twain) that calls an API and returns and array of records (profiles). The base Factory class has a lot of options, and it is highly recommend this class be extended and modified to suit your purposes.

**The Config Object:** Defines how the records are to be used. It's properties are:

-  <strong>parent:</strong> The id of the parent element to attach the records to.

-  <strong>fields:</strong> (optional but recommended) The fields that will be pulled from the returned profile record and actually displayed (i.e. title, author, image). Example: <i></i> By default, all record fields will be stored in memory, and if your *fetchRecords* method already returns only the necessary fields, you're good. It is useful for keeping track of which displays are utilizing which variables.

        { 
		  fields: ['author', 'image', 'description']
		}

-  <strong>template:</strong> a *function* that accepts property keys and values as an argument and returns an html string (Think comonents and props in a React component , only for this example we're using template literal strings as opposed to JSX). If you'd like to use JSX, then you can install a parser like babel that compiles it.

#### Example Template:

    const bookDisplay = (book) => {
    
	    return `<h1> ${book.title} </h1>
	    
	    <div> by: ${book.author} </div>`
   
    }

Similar to props in react, the template will be updated when changes to record values necessitate a re-render (with this framework it's more like a "strong likelihood" for need of rerender).

<img src="https://i.ibb.co/svFdjBm/diagram1.png" />

**For furture release:**

The following feature is currently **in development:**

	/* Assuming this is the record passed to the template function: */
	
    const book = {
      book.name = "Pride and Prejudice"
      book.author = "Austin, Jane"
    }
    
    / *This operation will trigger an update on the DOM (not currently functiona): */
    
    book.author = "Jane Austin"

#### You can also use templates within templates:

Start with the author profile
	
	const author = {
	  name: "Stephen King"
	  titles: [
	    "the Shining",
	    "Carrie",
	    "Pet Cemetary"
	  ]
	}
	
Create a template function that lists out each title

    const titles_template = (titles) => {
    
	    const list = ""
	    
	    titles.forEach(title => {
          list += `<li>${title}</li>`
        })
	      
	}
	
And finally a Template that shows the author followed by a list of their titles using the previous function. We're passing assing in the array of titles from the author profile.
    
    const author_template = (author) => (`
	    
	    <h2> ${author.name} </h2>
	    
	    <h3> Titles: </h3>
	    
	    <ul>
	      ${titles_template(author.titles)}
	    </ul>
	    
    `)

The Display's ***execute*** function will go about rendering each record using the supplied html template and attaching them to the dom. You can also supply it with a callback function/hook that it will run in case there are any additional things you want done during execution. It's **"this"** is a reference to the Display with some limitations.

### Caching (persistence):

The Display instance has a session object that handles persistence. The session.save() method (i.e. [Display Name].session.save), will save whatever parameters are used to produce the given query results. Since the Display's constructor is essentially a pure function, we can save on disk space by storing just the parameters. It uses the (browser) window's local storage, so it may not work in non-supporting browsers, in incognito mode, or if users have it disabled.

### html:

The **html** property of the **Display** instance allows for breaking out of the "list of things" nature of the framework thus far. The html property of the Display instance is an object mapping representing a collection of HTML elements outside of the Display (or inside) that you'd like to be dynamic. Like the elements discussed thus far, they do offer a level of control, including templating and auto-rerendering.

The diagram shows the basic flow. From the html, you apply a "data-html" property to the tags where you'd like dynamic content from an html item of the display.

In code, the html item looks like:

    this.html.pagination = {
	    
	    name: pagination,
	    template: templates.pagination,
	    vars: {
              page: 1,
              totalPages: 50
            }
	    
    }

<img src="https://i.ibb.co/NLZn07B/diagram3.png" style="max-width:600px"/>

Examples might be a search box, a "more from this author" button, or pagination. This is accomplished through the framework's **Element** class, which we'll get in to.

### Animation:

By default, the Display will do a basic fadein/fadeout on the parent element when loading new child elements (records). You can override this behavior by supplying an animation configuration object with the following params:

- style (default "opacity")

- value (default 1)

- starting value (defaults to 0 for fade in)

- time (defaults to .200s)

To disable the animation altogether, you can set the Display's animation property to ***false***

View further documentation of the other classes composing the framework:

- APIFactory

- Element Class