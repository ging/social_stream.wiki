## 1. Description

Social Stream API are methods available to get information from any social network built with Social Stream.

## 2. Authentication

Currently t-API is being authenticated through Devise's authentication_token.

If you want to try the API, visit 

`http://myssnode.com/api/keygen`

You can also find your api key in your settings page.

## 3. Signing api requests

Once you know your api key use:

`http://myssnode.com/api/method/options?auth_token=yourtokengoeshere`

For example:

`http://example.com/api/users/options?auth_token=88YeDq13BVzUX4caGt6R`

## 4. Current api methods

### Home

<table>
<tr>
<th>Method</th>
<th>Path</th>
<th>Purpose</th>
</tr>
<tr>
<td>
GET
</td>
<td>
<tt>/home.json</tt>
</td>
<td>
JSON with useful information for the logged user (name, timeline, etc.)
</td>
</tr>
</table>

### User

<table>
<tr>
<th>Method</th>
<th>Path</th>
<th>Purpose</th>
</tr>
<tr>
<td>
GET
</td>
<td>
<tt>/user.json</tt>
</td>
<td>
JSON with basic information about the logged user (name, email, etc.)
</td>
</tr>
</table>

### Images
<table>
<tr>
<th>Method</th>
<th>Path</th>
<th>Params</th>
<th>Purpose</th>
</tr>
<tr>
<td>
GET
</td>
<td>
<tt>/search.json</tt>
</td>
<td>
q=lince&type=picture
</td>
<td>
Search the word "lince" in the image pool. Returns the json object of the matching images
</td>
</tr>
<tr>
<td>
POST
</td>
<td>
<tt>/documents.json</tt>
</td>
<td>
document[file]=<data>&
document[title]=lince&
document[description]=description&
document[tag_list]=one,two
</td>
<td>
Create a new image from file. Returns the json of the new object
</td>
</tr>
</table>

### Global search
<table>
<tr>
<th>Method</th>
<th>Path</th>
<th>Purpose</th>
</tr>
<tr>
<td>
GET
</td>
<td>
<tt>/search?q=lince&type=slide</tt>
</td>
<td>
Search in resources. The `query` parameter includes the search string. The `type` parameter filters by content type
</td>
</tr>
</table>

# Old stuff (needs review)

### 4.1 Feeds

<table>
<tr>
  <td>api/me/home</td>
  <td>Return ostatus compliant atom feed for the current user home wall</td>
</tr> 
<tr>
  <td>api/user-slug/home</td>
  <td>Return ostatus compliant atom feed for the user-slug home wall</td>
</tr>
</table>

### 4.2 Users

<table>
<tr>
  <td>api/me</td>
  <td>Return the xml for the current user</td>
</tr> 
<tr>
  <td>api/user/user-slug</td>
  <td>Return the xml for the current user identified by user-slug</td>
</tr>
</table>

[[/images/userxml.png]]

### 4.3 Contacts

Contact's json follow the [Activity Stream's schema](http://activitystrea.ms/specs/json/1.0/#json)

<table>
<tr>
  <td>api/me/contacts</td>
  <td>Return the json for the contacts of current user</td>
</tr> 
<tr>
  <td>api/subjects/subject-slug/contacts</td>
  <td>Return the json for the contacts of subject identified by subject-slug, if the authenticated user has permissions to access them.</td>
</tr>
<tr>
  <td>api/subjects/subject-slug/contacts?relation=n</td>
  <td>Return the json for the contacts of subject identified by subject-slug in relation n (a number), if the authenticated user has permissions to access them.</td>
</tr>
</table>