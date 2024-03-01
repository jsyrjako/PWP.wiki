# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment.

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|Location collection   |"/locations/"  |List all locations / Create a new location|GET, POST                   |YES         |
|Location item         |"/location/<location:location>/"|Get/update/delete a location|GET, PUT, DELETE                   |YES          |
|Favourite collection  |"/user/<user:user>/favourites/"|List user's all favourite locations / Create a new favourite location|GET, POST                |YES          |
|Favourite item        |"/user/<user:user>/favourite/<favourite:favourite>/"|Get/update/delete user's favourite location|GET, PUT, DELETE          |YES          |
|Weather collection    |"/weather/"   |Get all weather reports|GET          |YES          |
|Weather item          |"/location/<location:location>/weather/"|Get a specific weather report for a location|GET          |YES          |

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail).
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

Addressability: every resource has a unique URI assigned to them (api.py), for example a location: /location/<location:location>/

Uniform interface: HTTP methods used in the API are GET, PUT, POST and DELETE. 

GET Method:
- Used for retrieving resources.
- In the LocationCollection resource, the get() method retrieves all locations or a subset of locations based on pagination parameters.
- In the LocationItem resource, the get() method retrieves a specific location.
- In the FavouriteCollection resource, the get() method retrieves all favorite locations for a user.
- In the FavouriteItem resource, the get() method retrieves a specific favorite location for a user.
- In the UserCollection resource, the get() method retrieves all users.
- In the UserItem resource, the get() method retrieves a specific user.
- In the WeatherCollection resource, the get() method retrieves all weather reports.
- In the WeatherItem resource, the get() method retrieves the latest weather report for a specific location.

POST Method:
- Used for creating new resources.
- In the LocationCollection resource, the post() method creates a new location.
- In the FavouriteCollection resource, the post() method creates a new favorite location for a user.
- In the UserCollection resource, the post() method creates a new user.

PUT Method:
- Used for updating existing resources.
- In the LocationItem resource, the put() method updates a location by overwriting its entire resource.
- In the FavouriteItem resource, the put() method updates a favorite location for a user by overwriting its entire resource.
- In the UserItem resource, the put() method updates a user by overwriting its entire resource.

DELETE Method:
- Used for deleting existing resources.
- In the LocationItem resource, the delete() method deletes a location.
- In the FavouriteItem resource, the delete() method deletes a favorite location for a user.
- In the UserItem resource, the delete() method deletes a user.

Statelessness: the server does not maintain any session state between requests. Authentication is done by using API keys, allowing the server to authenticate requests without storing session data.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

The converters serve two main purposes: mapping between user-friendly representations and database objects, and handling data retrieval and validation. Weather data does not use a converter, because the server handles the data retrieval from the external APIs.

Here's a breakdown of what each converter does:

1. UserConverter:

    to_python(self, user):
    - Retrieves a User object from the database based on their name.
    - Raises a NotFound exception if the user is not found.
    - Returns the User object if found.

    to_url(self, user):
    - Converts a User object back into a string representation of their name for use in URLs.

2. FavouriteConverter:

    to_python(self, value):
    - Retrieves a Location object from the database based on its ID.
    - Raises a NotFound exception if the favorite location is not found.
    - Returns the Location object if found.

    to_url(self, value):
    - Converts a Location object into its ID for use in URLs.

3. LocationConverter:

    to_python(self, value):
    - Retrieves a Location object from the database based on its ID.
    - Raises a NotFound exception if the location is not found.
    - Returns the Location object if found.

    to_url(self, value):
    - Converts a Location object into its ID for use in URLs.



---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field.
</bloquote>
</details>

---

Each model class has a static json_schema that is used in POST and PUT validation. Each schema defines the required fields and their data types, such as strings for names and descriptions, and integers for identifiers like "locationId". Validation is done by calling the validate function from jsonschema that performs validation against a schema, and raises an exception if the validation fails.

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

Each model has collection and item resource and all of them have GET method. User Collection and Item, its not cached because it is dynamic and change constantly. Weather Collection and Item, its not cached, because the weather data is constantly fetched and updating. Location Item it self doesn't use cache but Collection uses cache, because the location data such as names and coordinates of places, are relatively static, for cache clear it uses manual clearing in post, put and delete operations. Favourite Item it self doesn't use cache but Collection uses cache, because the favourite data such as titles and descriptions are relatively static, for cache clear it uses manual clearing in post, put and delete operations. Both location and favourite are cached for one week, because the data changes relatively slow if at all. 

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *Write your text here*

Authentication is done by using API keys. Each user has a unique API key that is used to authenticate requests. The API key is passed as a header in the request.

The API key is used to identify the user and to authorize access to the API. The API key is required for certain requests to the API. PUT and DELETE requests require the request to include authorization, if the data is "critical". Admin authorization is required for handling user objects.

It is possible to create multiple API keys for a single user. Distribution of API keys is not currently implemented, but it could be done by creating a user interface for users to create and manage their API keys.

There are few API keys that are inserted to the database manually for testing purposes. One of the keys is admin key that has access to all resources and other keys are for different users.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Api implementation and documentation|Joona Syrjäkoski|21h|
|Api implementation and documentation|Janne Yrjänäinen|42h|
|Api implementation and documentation|Joonas Ojanen|42h|
|Api implementation and documentation|Lasse Rapo|42h|


