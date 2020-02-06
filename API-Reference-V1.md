## Heartbeat

This is used to check if the service is up.

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>GET</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/authentiq/v1/heartbeat</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>empty</td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>no response</td>
        </tr>
    </tbody>
</table>
<br />

## Register User
This is used to register a new user.

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>POST</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/authentiq/v1/user/register</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>
                <p> </p>
<pre>
{
    "email": "A VALID EMAIL ADDRESS",
    "password": "A VALID PASSWORD"
}
</pre>
            </td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>201</strong> Created
                <p> </p>
<pre>
{
    "message": "Registered successfully!",
    "user": {
        "userID": "GENERATED_USER_ID",
        "email": "THE USER'S EMAIL ADDRESS",
        "role": "user"
    },
    "token": "GENERATED_TOKEN"
}
</pre>
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>409</strong> Email Already Exists
            </td>
        </tr>
    </tbody>
</table>
<br />

## Login
This is used to login. It returns a `JWT` token which is used when authentication is required.

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>POST</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/authentiq/v1/user/login</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>
                <p> </p>
<pre>
{
    "email": "A VALID EMAIL ADDRESS",
    "password": "A VALID PASSWORD"
}
</pre>
            </td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
                <p> </p>
<pre>
{
    "token": "GENERATED_TOKEN"
}
</pre>
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>401</strong> Invalid Username or Password
                <br />
                <strong>429</strong> Too Many Requests
            </td>
        </tr>
    </tbody>
</table>
<br />

## Validate Token
This is to check if the user is logged in and his/her session is not expired. The token that needs to be validated is sent in Authorization header as `Bearer Token`.

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>GET</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/authentiq/v1/validate/token</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>empty</td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
                <p> </p>
<pre>
{
    "message": "You are logged in!",
    "userID": "GENERATED_USER_ID",
    "email": "THE USER'S EMAIL ADDRESS"
}
</pre>
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>401</strong> Invalid Token
                <br />
                <strong>403</strong> Invalid / Expired Session
                <br />
                <strong>404</strong> Email Not Found
                <br />
                <strong>429</strong> Too Many Requests
            </td>
        </tr>
    </tbody>
</table>
<br />

## Change Password
This is used to change user password. The user needs to login first to make this request. The acquired token must be provided in Authorization header as `Bearer Token`.

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>PUT</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/authentiq/v1/user/password</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>
                <p> </p>
<pre>
{
    "password": "CURRENT PASSWORD",
    "newPassword": "A NEW VALID PASSWORD"
}
</pre>
            </td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>401</strong> Invalid Token / Not Authorized
                <br />
                <strong>403</strong> Invalid / Expired Session
            </td>
        </tr>
    </tbody>
</table>
<br />

## List Users
This is used to get a dynamic list of users' email and role. The user needs to login first to make this request. The acquired token must be provided in Authorization header as `Bearer Token`.

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>GET</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/authentiq/v1/user/list</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>empty</td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>401</strong> Invalid Token / Not Authorized
                <br />
                <strong>403</strong> Invalid / Expired Session
            </td>
        </tr>
    </tbody>
</table>
<br />

## Get Role
This is used to get the current role of the user. The user needs to login first to make this request. The acquired token must be provided in Authorization header as `Bearer Token`. All roles can do this.

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>GET</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/authentiq/v1/user/role</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>empty</td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
                <p> </p>
<pre>
{
    "email": "THE USER'S EMAIL ADDRESS",
    "userID": "GENERATED_USER_ID",
    "role": "admin" | "user" | "guest"
}
</pre>
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>401</strong> Invalid Token
                <br />
                <strong>403</strong> Invalid / Expired Session
                <br />
                <strong>404</strong> Email Not Found
            </td>
        </tr>
    </tbody>
</table>
<br />

## Change Role
This is used to change the current role of a user. The user needs to login first to make this request. The acquired token must be provided in Authorization header as `Bearer Token`. Only `admin` role users can do this.

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>PUT</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/authentiq/v1/user/role</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>
                <p> </p>
<pre>
{
    "email": "A VALID AND REGISTERED EMAIL ADDRESS",
    "role": "admin" | "user" | "guest"
}
</pre>
            </td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>401</strong> Invalid Token / Not Authorized
                <br />
                <strong>403</strong> Invalid / Expired Session
                <br />
                <strong>404</strong> Email Not Found
                <br />
                <strong>406</strong> Not Acceptable
            </td>
        </tr>
    </tbody>
</table>

## Logout
This is used to logout, which makes the user's token invalid after request success. The user needs to login first to make this request. The acquired token must be provided in Authorization header as `Bearer Token`.

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>DELETE</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/authentiq/v1/user/logout</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>empty</td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>401</strong> Invalid Token / Not Authorized
                <br />
                <strong>403</strong> Invalid / Expired Session
            </td>
        </tr>
    </tbody>
</table>
<br />

## Delete User
This is used to delete a user completely from the service, which makes the user's credentials invalid after request success. The user needs to login first to make this request. The acquired token must be provided in Authorization header as `Bearer Token`.

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>DELETE</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/authentiq/v1/user/delete</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>
                <p> </p>
<pre>
{
    "password": "USER's PASSWORD",
}
</pre>
            </td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>401</strong> Invalid Token / Not Authorized
                <br />
                <strong>403</strong> Invalid / Expired Session
                <br />
                <strong>405</strong> Method Not Allowed on Primary Admin
            </td>
        </tr>
    </tbody>
</table>
