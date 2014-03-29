##### Table of Contents
[Authorization using Google account](#googleAuth)  
[Load points](#loadPoints)  
[Get Categories](#getCategories)  

<a name="googleAuth"/>
## Authorization using Google account

Authorization using Google OAuth2 is performed in 2 steps.

**First step.** Client sends empty request. In response server will send an id and a redirect link. Then client must to open this redirect link in a web browser or some web view, so that user can enter their authorization data. An id will be used in the second step, so client must to save it.

**Request should be http://oss.fruct.org/projects/gets/service/userLogin.php**

**Request for the first step:**
```
<request>
    <params></params>
</request>
```

**Response for the first step:**
```
<response>
    <status>
        <code>2</code>
        <message>redirect</message>
    </status>
    <content>
        <id>...</id>
        <redirect_url>...</redirect_url>
    </content>
</response>
```

* _id_ - id string
* _redirect_url_ - url string

_Note:_ code for all redirect responses is **2**.

**Second step.** After user has entered their data and pressed OK on this web page will appear a 
status of authorization (in case of success - Login success). Then the web page must be closed 
(it will happen automatically, if a web browser supports javascript). Client must receive some signal 
from a web browser about authorization's status (it could be just a signal on web browser closing). 
Now when client is sure that authorization in Google is successful, it sends second request to server. 
This request must contain id. In response server will send auth token.

**Request for the second step:**
```
<request>
    <params>
        <id>...</id>
    </params>
</request>
```

_id_ - id which was received in the first step

**Response for the second step:**
```
<response>
    <status>
        <code>0</code>
        <message>success</message>
    </status>
    <content>
        <auth_token>...</auth_token>
    </content>
</response>
```

* _auth_token_ - auth token string

<a name="loadPoints"/>
## Load points

Loads points for circle defined by given: category, radius, latitude and longitude; or radius, latitude and longitude; or category.

**Request should be http://oss.fruct.org/projects/gets/service/loadPoints.php**

**Request:**
```
<request>
    <params>
        <auth_token>...</auth_token>
        <latitude>...</latitude>
        <longitude>...</longitude>sss
        <radius>...</radius>
        <category_id>...</category_id>
    </params>
</request>
```

* _auth_token_ - auth token string (optional)
* _latitude_ - float value
* _longitude_ - float value
* _radius_ - float non-negative value
* _category_id_ - id of category - integer (list of category IDs can be obtained by getCategories request)

Points can be retrieved by: only category_name, or latitude and longitude and radius, or combination of both previous possibilities.

**Response:**

```
<response>
    <status>
        <code>...</code>
        <message>...</message>
    </status>
    <content>
        %list of points in kml format%
    </content> 
</response>
```

<a name="getCategories"/>
## Get Categories

Method returns list of point's categories which are available in GeTS service.

**Request should be http://oss.fruct.org/projects/gets/service/getCategories.php**

**Request:**

```
<request>
    <params>
        <auth_token>...</auth_token> 
    </params>
</request>
```

* _auth_token_ - auth token string (optional)

**Response:**

```
<response>
    <status>
        <code>...</code>
        <message>...</message>
    </status>
    <content>
        <categories>
            <category>
                <id>...</id>
                <name>...</name>
                <description>...</description>
                <url>...</url>
            </category>
        </categories>
    </content> 
</response>
```

Tag "categories" contains list of categories placed in tags "category". Each tag category contains tags:

* _id_ - identifier of category (positive integer)
* _name_ - category's name (string)
* _description_ - category's description (string)
* _url_ - category's url (string)
