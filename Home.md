# SPScript
### Easily use the SharePoint 2013 REST API
My favorite SharePoint 2013 feature is the powerful REST API. However, [as I've written before](http://www.skylinetechnologies.com/Blog/Article/2480/Using-the-SharePoint-2013-Search-REST-API.aspx), sometimes the code can become a little verbose.  [**SPScript**](https://github.com/DroopyTersen/spscript) is a javascript library that aims to minimize the effort to use the SharePoint 2013 Rest API. 

For example, lets say we wanted to query a **Tasks** list and show all the items with a **Status** of **Completed**.  With SPScript, we can do this fairly quickly:
```javascript
var showCompletedTasks = function() {
	var dataService = new SPScript.RestDao("http://MySharePointSite.com");

	var displayTasks = function(tasks) {
		$("#completed-tasks").html(JSON.stringify(tasks));
	};

	dataService.lists("Tasks").findItems("Status", "Completed").then(displayTasks);
};
```

To do the exact same work without SPScript requires much more code. We must consider advanced nuances like asynchronous callbacks, request headers, and OData response processing.
```javascript
var showCompletedTasks = function() {
	// Api url to all the Task items
	var webUrl = "http://MySharePointSite.com";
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
				//spit out the results into a div
				$("#completed-tasks").html(JSON.stringify(data.d.results));
			}
		},
		// if it fails, display an alert
		error: function() {
			alert("Something went wrong");
		}
	};

	$.ajax(ajaxOptions);
};
```