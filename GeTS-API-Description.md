##### Table of Contents
[Authorization using Google account](#googleAuth)  
[Load points](#loadPoints)  
[Get Categories](#getCategories)  
[Create track](#createTrack)  
[Load tracks list](#loadTracks)  
[Load track](#loadTrack)  
[Delete track](#deleteTrack)  
[Update track](#updateTrack)  
[Publish](#publishTrack)  
[Unpublish](#unpublishTrack)  
[Add point](#addPoint)  
[Delete point](#deletePoint)  
[Update point](#updatePoint)  
[Share track](#shareTrack)  
[Unshare track](#unshareTrack)  
[Subscribe track](#subscribeTrack)  
[Unsubscribe track](#unsubscribeTrack)  

<a name="googleAuth"/>
## Authorization using Google account

Authorization using Google OAuth2 is performed in 2 steps.

**First step.** Client sends empty request. In response server will send an id and a redirect link. Then client must open this redirect link in a web browser or some web view, so that user can enter their authorization data. An id will be used in the second step, so client must save it.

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
status of authorization (in case of success - Login success). Then a web page must be closed 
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
        <longitude>...</longitude>
        <radius>...</radius>
        <category_id>...</category_id>
        <space>...</space>
    </params>
</request>
```

* _auth_token_ - auth token string (optional)
* _latitude_ - float value
* _longitude_ - float value
* _radius_ - float non-negative value (kilometers)
* _category_id_ - id of category - integer (category ID can be obtained by getCategories request)
* _space_ - [(all, public, private) default=all] this field is used for determine the space from 
            which to retrieve data. If auth_token wasn't set this field can not be used, because in this 
            case only public data can be retrieved. (optional)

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

Extra points data will be placed inside ExtendedData tag.
If point has many photos, they will be placed in tags `<gets:photo></gets:photo>` inside ExtendedData tag.

## Categories

<a name="getCategories"/>
### Get Categories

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
                <default>...</default>
                <published>...</published>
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
* _default_ - defined if category will be used by default (always true)
* _published_ - is category published (boolean). Field presents only if auth_token provided. 

<a name="addCategory">
### Add Category

Method creates category. It requires admin rights.

**Request: http://oss.fruct.org/projects/gets/service/addCategory.php**
```
<request>
  <params>
    <auth_token>...</auth_token>
    <name>...</name>
    <url>...</url>
    <description>...</description>
  </params>
</request>
```

* _auth_token_ - auth token string (string)
* _name_ - name of new category (string)
* _description_ - category description (string)
* _url_ - category url (string)

**Response:**

```
<response>
    <status>
        <code>...</code>
        <message>...</message>
    </status>
    <content>
        <category>
            <id>...</id>
            <name>...</name>
            <description>...</description>
            <url>...</url>
        </category>
    </content> 
</response>
```

<a name="createTrack"/>
## Create track

Method creates or updates track.

**Request should be http://oss.fruct.org/projects/gets/service/createTrack.php**

**Request:**
```
<request>
    <params>
        <auth_token>...</auth_token>
        <name>...</name>
        <description>...</description>
        <url>...</url>
        <lang>...</lang>
        <category_id>...</category_id>
        <photoUrl>...</photoUrl>
    </params>
</request>
```    
                    
* _auth_token_ - auth token string (string)
* _name_ - name of new track (string)
* _description_ - track's description (string)
* _url_ - track's url (string)
* _lang_ - track's language (language code string)
* _category_id_ - id of track's category
* _photoUrl_ - optional url of photo

**Response:**
```
<response>
    <status>
        <code>0</code>
        <message>success</message>
    </status>
    <content>
        <track_id>new_track_id</track_id>
    </content>
</response>
```

<a name="loadTracks"/>
## Load tracks

Method loads track list.

**Request should be http://oss.fruct.org/projects/gets/service/loadTracks.php**

**Request:**
```
<request>
    <params>
        <auth_token>...</auth_token>
        <category_name>...</category_name>
        <space>...</space>

        <radius>...</radius>
        <latitude>...</latitude>
        <longitude>...</longitude>
    </params>
</request>
```                        

* _auth_token_ - auth token string (string, optional)
* _category_name_ - filter tracks by category (string, optional)
* _space_ - load private, public or all tracks. 'all' is default

* _radius_, _latitude_, _longitude_ - optional circle to filter tracks

**Response:**
```
<response>
    <status>
        <code>0</code>
        <message>success</message>
    </status>
    <content>
        <tracks>
            <track>
                <name>...</name>
                <description>...</description>
                <category_id>...</category_id>
                <lang>...</lang>
                <hname>...</hname>
                <photoUrl>http://example.com/image.png</photoUrl>
                <access>rw</access>
                <published>true</published>
                <shares>
                    <share>
                        <key>...</key>
                        <remain>...</remain>
                    </share>
                </shares>
            </track>
        </tracks>
    </content>
</response>
```                        

Response contains tracks with given category name.

* _name_ - track's id (string)
* _description_ - track's description (string)
* _category_id_ - id of track's category(string)
* _lang_ - language in format ru_RU, en_US, ...
* _hname_ - human readable name
* _photoUrl_ - url of track's photo (if exists)
* _access_ - string "r" or "rw"
* _published_ - is track published (boolean)
* _shares_ - shows keys for private track. remain '-1' means unlimited share

<a name="loadTrack"/>
## Load track

Method loads content of track.

**Request should be http://oss.fruct.org/projects/gets/service/loadTrack.php**

**Request:**

```
<request>
    <params>
        <auth_token>...</auth_token>
        <track_id>...</track_id>
    </params>
</request>
```
or
```
<request>
    <params>
        <auth_token>...</auth_token>
        <key>...</key>
    </params>
</request>
```
                        
* _auth_token_ - auth token string (string, optional)
* _track_id_ - id of track (string)
* _key_ - key of track share (string)

**Response:**
```
<response>
    <status>
        <code>0</code>
        <message>success</message>
    </status>
    <content>
        % data in KML format %
    </content>
</response>
```
                        
Response contains tracks points in KML format with optional data in ExtendedData tag.

<a name="deleteTrack"/>
## Delete track

Method deletes existing track.

**Request should be http://oss.fruct.org/projects/gets/service/deleteTrack.php**

**Request:**
```
<request>
    <params>
        <auth_token>...</auth_token>
        <name>...</name>
    </params>
</request>
```
                        
* _auth_token_ - auth token string (string)
* _name_ - name of track (string)

**Response:**
```
<response>
    <status>
        <code>0</code>
        <message>Channel successfully removed</message>
    </status>
    <content>Removed 1 channel(s)</content>
</response>
```

<a name="updateTrack"/>
## Update track

Method updates existing track.

**Request should be http://oss.fruct.org/projects/gets/service/updateTrack.php**

**Request:**
```
<request>
    <params>
        <auth_token>...</auth_token>
        <track_id>...</track_id>
    </params>
</request>
```
                        
* _auth_token_ - auth token string (string)
* _track_id_ - id of track (string)
* _name_ - new name of track (string)
* _description_ - new description of track (string)
* _url_ - new url of track (string)
* _category_id_ - new category_id of track (integer)
* _lang_ - new language of track (string)
* _photoUrl_ - new photo url of track (string)

**Response:**
```
<response>
    <status>
        <code>0</code>
        <message>success</message>
    </status>
    <content>success</content>
</response>
```

<a name="publish"/>
## Publish

Method publishes existing track, private channel or polygon to public space.

**Request should be http://oss.fruct.org/projects/gets/service/publish.php**

**Request:**
```
<request>
    <params>
        <auth_token>...</auth_token>
        <track_name>...</track_name>
        <!-- or -->
        <category_id>...</category_id>
    </params>
</request>
```
                        
* _auth_token_ - auth token string (string)
* _track_name_ - name of track (string)
* _category_id_ - id of private category (string)

**Response:**
```
<response>
    <status>
        <code>0</code>
        <message>success</message>
    </status>
    <content>success</content>
</response>
```

<a name="unpublishTrack"/>
## Unpublish

Method removes existing track, private channel or polygon from public space.

**Request should be http://oss.fruct.org/projects/gets/service/unpublish.php**

**Request:**
```
<request>
    <params>
        <auth_token>...</auth_token>
        <track_name>...</track_name>
        <!-- or -->
        <category_id>...</category_id>
    </params>
</request>
```
                        
* _auth_token_ - auth token string (string)
* _track_name_ - name of track (string)
* _category_id_ - id of private category (string)

**Response:**
```
<response>
    <status>
        <code>0</code>
        <message>success</message>
    </status>
    <content>success</content>
</response>
```

<a name="addPoint"/>
## Add point

Add point to given track.

**Request should be http://oss.fruct.org/projects/gets/service/addPoint.php**

**Request:**
```
<request>
    <params>
        <auth_token>...</auth_token>
        <channel>...</channel> <!-- or <category_id>...</category_id>
        <title>...</title>
        <description>...</description>
        <link>...</link>
        <latitude>...</latitude>
        <longitude>...</longitude>
        <altitude>...</altitude>
        <time>...</time>
        <extended_data>
            <uuid>...</uuid>
            <lang>ru</lang>
            ...
        </extended_data>
        <photos>
            <photo>...</photo>
            ....
        </photos>
    </params>
</request>
```

* _auth_token_ - auth token string
* _channel_ - channel to add point
* _category_id_ - category id to add point
* _title_ - Title of point
* _description_ - Description of point (optional)
* _link_ - URL (optional)
* _latitude_ - float value
* _longitude_ - float value
* _altitude_ - float value
* _time_ - time in format **dd MM yyyy HH:mm:ss.SSS**
* _extended_data_ - any extra data
* _photos_ - photos of points (optional)

**Response:**

```
<response>
    <status>
        <code>...</code>
        <message>...</message>
    </status>
    <content>
        <kml>

        </kml>
    </content>
</response>
```

Response contains kml of created point

<a name="updatePoint"/>
## Update point

Update point in given track or category.

**Request should be http://oss.fruct.org/projects/gets/service/updatePoint.php**

**Request:**
```
<request>
    <params>
        <auth_token>...</auth_token>
        <uuid>...</uuid>
        <channel>...</channel>
        <name>...</name>
        <category_id>...</category_id>

        <title>...</title>
        <description>...</description>
        <link>...</link>
        <latitude>...</latitude>
        <longitude>...</longitude>
        <altitude>...</altitude>
        <extended_data>
            ...
        </extended_data>
        <photos>
           <photo>...</photo>
        </photos>
    </params>
</request>
```

* _auth_token_ - auth token string
* _channel_ - channel from which to delete point
* _name_ - old point title (optional)
* _category_id_ - old point category id (optional)

Any parameters can be omitted
* _title_ - New title of point
* _description_ - New description of point
* _latitude_ - New latitude
* _longitude_ - New longitude
* _altitude_ - New altitude
* _link_ - New uRL

**Response:**

```
<response>
    <status>
        <code>...</code>
        <message>...</message>
    </status>
</response>
```

<a name="deletePoint"/>
## Delete point

Delete point from given track or category

**Request should be http://oss.fruct.org/projects/gets/service/deletePoint.php**

**Request:**
```
<request>
    <params>
        <auth_token>...</auth_token>

        <track_name>...</track_name>
        <category_id>...</category_id>

        <name>...</name>
        <uuid>...</uuid>
        <latitude>...</latitude>
        <longitude>...</longitude>
        <time>...</time>
        <description>...</description>
    </params>
</request>
```

* _auth_token_ - auth token string

* _track_name_ - channel from which to delete point OR
* _category_id_ - point category id 

* optional fields to filter points

**Response:**

```
<response>
    <status>
        <code>...</code>
        <message>...</message>
    </status>
</response>
```

<a name="shareTrack">
### Share track

Get key for sharing track with other users

**Request: http://oss.fruct.org/projects/gets/service/sharing/shareTrack.php**
```
<request>
  <params>
    <auth_token>...</auth_token>
    <track_id>...</track_id>
    <limit>...</limit>
  </params>
</request>
```

* _auth_token_ - auth token string (string)
* _track_id_ - id of track (string)
* _limit_ - limit subscriptions. Allowed values are positive numbers of 'unlimited'

**Response:**

```
<response>
    <status>
        <code>...</code>
        <message>...</message>
    </status>
    <content>
        <key>...</key>
    </content> 
</response>
```

<a name="unshareTrack">
### Unshare track

Remove share with key

**Request: http://oss.fruct.org/projects/gets/service/sharing/unshareTrack.php**
```
<request>
  <params>
    <auth_token>...</auth_token>
    <key>...</key>
  </params>
</request>
```

* _auth_token_ - auth token string (string)
* _key_ - key of track share (string)

**Response:**

```
<response>
    <status>
        <code>...</code>
        <message>...</message>
    </status>
    <content>
       success
    </content> 
</response>
```
Error codes:
* 0 - success
* 1 - invalid key

<a name="subscribeTrack">
### Subscribe track

Subscribe track with key

**Request: http://oss.fruct.org/projects/gets/service/sharing/subscribeTrack.php**
```
<request>
  <params>
    <auth_token>...</auth_token>
    <key>...</key>
  </params>
</request>
```

* _auth_token_ - auth token string (string)
* _key_ - key (string)

**Response:**

```
<response>
    <status>
        <code>...</code>
        <message>...</message>
    </status>
    <content>
        <track_id>...</track_id>
    </content> 
</response>
```

Error codes:
* 0 - success
* 1 - key invalid
* 2 - key expired
* 3 - channel already subscribed

<a name="unsubscribeTrack">
### Unsubscribe track

**Request: http://oss.fruct.org/projects/gets/service/sharing/unsubscribeTrack.php**
```
<request>
  <params>
    <auth_token>...</auth_token>
    <track_id>...</track_id>
  </params>
</request>
```

* _auth_token_ - auth token string (string)
* _track_id_ - track id to unsubscribe (string)

**Response:**

```
<response>
    <status>
        <code>...</code>
        <message>...</message>
    </status>
    <content>
...
    </content> 
</response>
```