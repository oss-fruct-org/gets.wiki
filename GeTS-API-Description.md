##### Table of Contents
[Authorization using Google account](#googleAuth)  
[Load points](#loadPoints)  
[Get Categories](#getCategories)  

<a name="googleAuth"/>
## Authorization using Google account

Authorization using Google OAuth2 is performed in 2 steps.

**First step.** Client sends empty requests. In response server will send an id and a redirect link. Then client must to open this redirect link in a web browser, so that user can enter their authorization data. An id will be used in the second step, so client must to save it.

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
