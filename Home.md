# SPScript
### Easily use the SharePoint 2013 REST API
My favorite SharePoint 2013 feature is the powerful REST API. However, [as I've written before](http://www.skylinetechnologies.com/Blog/Article/2480/Using-the-SharePoint-2013-Search-REST-API.aspx), sometimes the code can become a little verbose.  [**SPScript**](https://github.com/DroopyTersen/spscript) is a javascript library that aims to minimize the effort to use the SharePoint 2013 Rest API. 

For example, lets say we wanted to query a **Tasks** list and show all the items with a **Status** of **Completed**.  With SPScript, we can do this fairly quickly:
```javascript
var dataService = new SPScript.RestDao("http://MySharePointSite.com");
dataService.lists("Tasks").findItems("Status", "Completed").then(displayTasks);

var displayTasks = function(tasks) {
	// Do work to output tasks to html
};
```

To do the exact same work without SPScript requires much more code. We must consider advanced nuances like asynchronous callbacks, request headers, and OData response processing.
```javascript
var webUrl = "http://MySharePointSite.com";
// Api url to all the Task items
var itemsUrl = "/api/web/Lists/getByTitle('Tasks')/Items";
// Only get tasks whose status is 'Completed'
var odata = "?$filter=Status eq 'Completed'";

// Setup the AJAX request
var ajaxOptions = {
	url:  webUrl + itemsUrl + odata,
	method: "GET",
	// Make sure to set this Accept header
	headers: {
		"Accept": "application/json; odata=verbose"
	},
	// What to do when the request comes back
	success: function(data) {
		//validate the response
		if (data && data.d && data.d.results && data.d.results.length) {
			var tasks = data.d.results;
			// Do work to output tasks to html
		}
	},
	// if it fails, display an alert
	error: function() {
		alert("Something went wrong");
	}
};

$.ajax(ajaxOptions);
```
SPScript isn't only for querying list items.  It also provides useful helpers for adding/updating items, using SharePoint Search, and checking users' permissions.  Check out the [documentation](https://github.com/DroopyTersen/spscript#methods) for a full list of helper methods.

To get started, download one of the following files and include it on your page.
- If you are not already referencing jQuery, [use this version which comes with a lightweight version of jQuery](https://raw.githubusercontent.com/DroopyTersen/spscript/master/dist/v1/spscript.zepto.js)
- If you already are using jQuery, [use this version](https://raw.githubusercontent.com/DroopyTersen/spscript/master/dist/v1/spscript.js).

For much more info, including usage examples, check out the [official documentation](https://github.com/DroopyTersen/spscript#spscript)