# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

Database consist of 6 different models that are used to store users, linking them to favourite locations which hold data about weather and traffic. Database also stores comments made by users about weather and traffic.

Model 1: Users model represent user where user data is stored, login credentials, favourites etc.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|Int|Positive|id|Unique, Not null|Primary key|
|name|String(64)|Alphanumeric|Username|Not null||
|password|String(256)|Alphanumeric|Hashed version of the password|Not null||

Model 2: Favourites model represents a list of users favourite locations.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|Int|Positive|Favourite ID|Unique, Not null|Primary key|
|title|String(64)|Alphanumeric|Username|Not null||
|description|string(256)|Alphanumeric|Description of the favourite location|Nullable|||
|userId|Int|Positive|Relation to User|Not null|Foreign Key|
|locationId|Int|Positive|Relation to Location|Not null|Foreign Key|

Model 3: Comments model represents comment made by user about route or etc.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|Int|Positive|id|Unique, Not null|Primary key|
|userId|Int|Positive|Relation to User|Not null|Foreign Key|
|title|String(64)|Alphanumeric|Comments title|Not null||
|information|String(256)|Alphanumeric|Comment|Not null||
|time|String(32)||20240129T065124Z (ISO 8601)|Not null||

Model 4: Location model represenst location, where the data about location is stored.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|Int|Positive||Unique, Not null|Primary key|
|name|String(64)|Alphanumeric||Not null|| 
|latitude|Float||Latitude of the location|Not null||
|longitude|Float||Longitude of the location|Not null||

Model 5: WeatherData model represents weather data of specific location.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|Int|Positive||Unique, not null|Primary key|
|rain|Float|Positive|Precipitation amount (mm)|Nullable||
|humidity|Int|Positive|Relative humidity (%)|Nullable|| 
|windSpeed|Float|Positive|Avg wind speed during the previous 10 min (m/s)|Nullable|| 
|windDirection|Int|Positive|In degrees. 0/360 means that the wind is blowing from the north towards the south|Nullable|| 
|temperature|Float|Positive/Negative|Air temperature in celsius|Nullable|| 
|temperatureFeel|int|Positive/Negative|Feels like air temperature in celsius||| 
|cloudCover|String(32)|Alphanumeric|Clear to cloudy (1-8)|Nullable|| 
|weatherDescription|String(32)|Alphanumeric|Information about any significant weather|Not null|| 
|locationId|Int|Positive|Relation to Location|Not null|Foreign Key| 

Model 6: TrafficData model represents traffic data of specific location.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|Int|Positive||Unique, not null|Primary key|
|name|String(64)|Alphanumeric||Not null||
|count|Int|Positive|vehicles/h|Nullable|||
|speed|Int|Positive|average speed km/h|Nullable|||
|flowLevel|Int|Positive|Flow level (1-4)|Nullable|||
|latitude|Float||Latitude of the location|Not null||
|longitude|Float||Longitude of the location|Not null||
|locationId|Int|Positive|Relation to Location|Not null|Foreign Key| 


![API](./pictures/PWP_DB_Diagram.png)

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database design and implementation, Documentation|Joona Syrjäkoski|15h| 
|Database modeling + implementation, Documentation |Janne Yrjänäinen|15h| 
|Database design + implementation, Documentation|Joonas Ojanen|15h|
|Database modeling and implementation, Documentation|Lasse Rapo|15h| 
 