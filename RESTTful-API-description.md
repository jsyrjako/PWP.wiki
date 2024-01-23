# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

 Oulu is famously a cycling city where people commute year-round by bike, but the city is also windy and in the winter rather snowy. This is why people often seek information about the weather and biking conditions in a specific location. The Weather and Biking Data API is designed to provide users with comprehensive and real-time information about weather forecasts and biking-related data in their routes. 

This API could exist as part of a smart city system or a mobile application where it is responsible for offering weather and biking data that can be included in other components of the system. The system can also be a part of a smart home system in which the API can be used to provide information about the weather and biking conditions for the user's commuting trip to work and home.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

API permits users to get weather and traffic data. The API allows users to get weather data for a specific location and traffic data for a specific route. User has ability to add specific locations to their favorites. Users can post comments about the weather and traffic conditions in a specific location or route. A user has a profile, basic information, activity information (comments posted by the user), favorite locations. 

GET:

    get a favourite: return list of favourite locations
    get weather data: return weather data for a specific location
    get traffic data: return traffic data for a specific route
    
POST:

    create favourite: add a favourite location to user's "profile"
    create comment: add a comment about the weather and traffic conditions in a specific location or route
    
PATCH/PUT:
    
    edit favourite: edit a favourite location in user's "profile"
    edit comment: edit a comment about the weather and traffic conditions in a specific location or route
    
DELETE:

    delete favourite: delete a favourite location from user's "profile"
    delete comment: delete a comment about the weather and traffic conditions in a specific location or route

Relations:

![API](./pictures/relations.png)

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

One example of a client could be a mobile application that integrates with the API to retrieve real-time weather forecasts and road conditions. When the user selects a location, the app makes a request to the API, specifying the selected location to get interesting data from that location, to help users choose suitable biking routes.

One example of a service could be a Weather-Triggered Biking Event Notification Service that sends event notifications based on real-time weather conditions. The service queries the API periodically to retrieve the current weather information for a specific location and also checks for upcoming biking events. Based on the weather data, the service determines if the weather conditions align with the preferences set by the user for a specific event, and triggers notifications based on that.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---


[Finnish Meteorological Institute's Open Data](http://opendata.fmi.fi/wfs?service=WFS&request=getCapabilities&) WFS (non-RESTful RPC) API, api allows for specific, predefined operations.
This API provides weather data for a specific location. The API is used by the Finnish Meteorological Institute's website to provide weather data for a specific location. The API is also used by the Finnish Meteorological Institute's mobile application to provide weather data for a specific location. The API is used by 'saaasema.com' website for weather forecasts.


[Slip Hazard Warning API](https://liukastumisvaroitus-api.beze.io/api/v1/) REST API
This API provides information about the slipperiness of a City. The API is used by Oulu City to provide information about the slipperiness for users. The API is used by 'liukastumisvaroitus.fi' website for slipperiness information.


[Oulu City Open Data](https://data.ouka.fi/fi/) GraphQL/REST API
This API provides information on where snow has been ploughed in the Oulu area. There is also information about the number of cyclists, walkers and traffic. The API is used by city of Oulu to provide information about snow ploughing, traffic flow, public transport etc. The API is by 'osl.fi' to provide information about bus stops, bus routes, bus timetables, bus locations etc. The API is also used by [Oulu City Maps](https://kartta.ouka.fi/ims) to provide information about the city of Oulu.


---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Documentation|Joona Syrjäkoski|4h| 
|Documentation, API exploring, telling good jokes|Janne Yrjänäinen|4h| 
|Documentation and diagram creation|Joonas Ojanen|4h|
|Documentation|Lasse Rapo|4h| 
|||| 