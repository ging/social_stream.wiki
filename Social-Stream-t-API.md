## 1. Description

Social Stream t-API (transmitter API) is the easy to use data api for social stream. Right now the API is just a draft and all methods and policies are open for discussion.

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
