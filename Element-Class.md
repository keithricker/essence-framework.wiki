In the Display Class documentation, one of the features outlined was the html property, and how it allows for dynamic element creation that updates based on property changes. These elements of the Display's **html** property are instances of their own class, aptly titled **Element**.   

Some of this will be a repeat of previous documentation, but we'll be taking a bit of a deeper dive. Here is an outline of the Element class' structure:

<img src="https://i.ibb.co/80LPQC6/diagram4.png" width="70%" />

#### Returns: An object with the above attributes, and the following methods:

* **render** : returns the **HTML element** derived from the HTML returned from the object's template function + variables.
* **setProperties:** All individual properties of the Element object are read-only. In order to set or alter any of the properties of the Element instance, you need to call the setProperties function, passing in an object with the keys/value pairs for the properties you want to set/alter.

Let's say you have the following Element object:

    const newElement = new Element({
      name: "header",
      template: (vars) => {
        return `<h1>${vars.headerText}</h1>`
      }
      vars: {
        headerText: "Welcome"
      }
      style: {
        color: "#ccc"
      }
    })
<br />
To change the name to "caption," and text to read "Welcome to the Team":  
<br />

    const newProperties = { 
      name: "caption",
      vars: { 
        headerText: "Welcome to the Team" 
      } 
    }
    
    newElement.setProperties(newProperties)
<br />
The reason for this:  
<br />

    newElement.name = "caption";
    /* Element is re-rendered */
    
    newElement.vars.headerText = "Welcome to the team"
    /* Element is re-rendered again. */
    
    newElement.set:Properties(newProperties)
    /* Only one re-render */