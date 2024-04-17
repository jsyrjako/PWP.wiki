# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you must include an auxiliary service that interacts with your API (and possibly the client). 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 26 points)</strong>
</summary>

<bloquote>
You can get a maximum of 26 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
The main goal of the application is to provide a platform where people can access relevant weather information from different locations.
Users can also quickly check weather information about their favourite locations and add new favourites to different locations for easy access.

The RESTful API of the BikingHub application provides several functionalities:

1. **User Management**: The API allows for the creation, retrieval, and management of user profiles. This is handled by the `UserCollection` and `UserItem` resources in [`bikinghub/resources/user.py`](https://github.com/jsyrjako/PWP/blob/main/bikinghub/resources/user.py).

2. **Location Management**: Users can add and retrieve locations. This is managed by the `LocationCollection` and `LocationItem` resources in [`bikinghub/resources/location.py`](https://github.com/jsyrjako/PWP/blob/main/bikinghub/resources/location.py).

3. **Favourites Management**: Users can mark certain locations as favourites. This is handled by the `FavouriteCollection` and `FavouriteItem` resources in [`bikinghub/resources/favourite.py`](https://github.com/jsyrjako/PWP/blob/main/bikinghub/resources/favourite.py).

4. **Weather Information**: The API provides weather information for different locations. This is managed by the `WeatherCollection` and `WeatherItem` resources in [`bikinghub/resources/weather.py`](https://github.com/jsyrjako/PWP/blob/main/bikinghub/resources/weather.py).

The API also provides a login endpoint for user authentication, as seen in [`bikinghub/apy.py`](https://github.com/jsyrjako/PWP/blob/main/bikinghub/api.py). The API is documented using the OpenAPI specification in [`bikinghub/docs`](https://github.com/jsyrjako/PWP/tree/main/bikinghub/docs).

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---
![Functional requirements](./pictures/functional_requirements.PNG)

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

![GUI layout1](./pictures/image1.png)

![GUI layout2](./pictures/image2.png)

![GUI layout3](./pictures/image3.png)

![GUI layout4](./pictures/image4.png)

![GUI layout5](./pictures/image5.png)

![GUI layout6](./pictures/image6.png)

![GUI layout7](./pictures/image7.png)

![GUI layout8](./pictures/image8.png)

![GUI layout9](./pictures/image9.png)

![GUI layout10](./pictures/image10.png)

![GUI layout11](./pictures/image11.png)

![GUI layout12](./pictures/image12.png)

![GUI layout13](./pictures/image13.png)

![GUI layout14](./pictures/image14.png)

![GUI layout15](./pictures/image15.png)

![GUI layout16](./pictures/image16.png)

![GUI layout17](./pictures/image17.png)

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

![Screen Workflow](./pictures/Screen_Wokflow.png)

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

---


# Auxiliary Service


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.).

</bloquote>

</details>

---

Our auxiliary service is a Text-to-Speech (TTS) service that converts weather information into speech. The service interacts with the BikingHub API to retrieve weather information for a given location and then converts this information into speech. The service can be used by the client application to provide an audio version of the weather information, which can be useful for visually impaired users or for users who prefer audio content.
The auxiliary service also supports requests to convert user's text to speech.

The speech generation is a heavy task that could clog the API server itself, especially with longer texts. Therefore, the auxiliary service is used to offload this task from the API server.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: *Put your diagram here*

![Auxiliary Service Communication](./pictures/aux_service_graph.png)

1. User can request the auxiliary service through client.

2. The client application can send a request to the auxiliary service to convert weather information into speech.

3. The auxiliary service then sends a request to the BikingHub API to retrieve the weather information.

4. Once the weather information is received, the auxiliary service converts it into speech.

5. Auxiliary service sends the link to download the audio file to the client application.

6. The client application can plays the audio file to the user.

All communication between the client application and the auxiliary service is done through HTTP requests.

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Client implementation|Joona Syrjäkoski|54h|
| Client implementation|Janne Yrjänäinen|54h|
| Client implementation|Joonas Ojanen|54h|
| Client implementation|Lasse Rapo|54h|