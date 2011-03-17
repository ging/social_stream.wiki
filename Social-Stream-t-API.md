## 1. Description

Social Stream t-API (transmitter API) is the easy to use data api for social stream. Right now the API is just a draft and all methods and policies are open for discussion.

## 2. Authentication

Currently t-API is being authenticated trough devise authentication_token.

If you want to try the API, visit 

`http://myssnode.com/api/keygen`

For now you will able to find your api key in your profile page.

## 3. Signing api requests

Once you know your api key use:

`http://myssnode.com/api/method/optiones?auth_token=yourtokengoeshere`

## 4. Current api methods
### 4.1 Users

<table>
<tr>
  <td>api/me</td>
  <td>Return the xml for the current user</td>
</tr> 
<tr>
  <td>api/user/user-slug</td>
  <td>Return the xml for the current identified by user-slug</td>
</tr>
<table>

![userxml](https://github.com/ging/social_stream/wiki/images/userxml.png)

