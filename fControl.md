# About

fControl is the primary "engine" that allows fTerm to interact with F-Chat's servers as a standalone client. For the sake of easy extensibility it has been designed with the ability to drop-in new client-modules that can be loaded on start up.

# Usage

to use fControl is easy and simply requires the following lines of code to operate:

```
let client = new fControl(API_ROOT, API_ENDPOINTS, CREDENTIALS, CONSOLE_CALLBACK);

client.getTicket();

client.connect();
```

## API_ROOT

API_ROOT refers to the root URL of the authorization server. by default this points to `https://www.f-list.net` but you can use `undefined` and fControl will automatically fallback to the integrated definitions.

In the future this may be reworked to allow you to define all parameters in pure JSON.

## API_ENDPOINTS

API_ENDPOINTS, like API_ROOT can be replaced with `undefined` to make it fallback to it's integrated definitions. It is a JSON object as follows:

```
{
    "getApiTicket" : "URL",

    "bookmark_add" : "URL",

    "bookmark_list" : "URL",

    "bookmark_remove" : "URL",

    "character_data" : "URL",

    "character_list" : "URL",

    "group_list" : "URL",

    "ignore_list" : "URL",

    "info_list" : "URL",

    "kink_list" : "URL",

    "mapping_list" : "URL",

    "friend_list" : "URL",

    "friend_remove" : "URL",

    "request_accept" : "URL",

    "request_cancel" : "URL",

    request_deny"" : "URL",

    "request_list" : "URL",

    "request_pending" : "URL",

    "request_send" : "URL",

}

```



## CREDENTIALS

Credentials is also a JSON object, it follows the F-List GetTicket.php request requirements as this is passed directly to the F-List server.

```
{
    "account" : "username",
    "password" : "password
}
```

## CONSOLE_CALLBACK

By default this should be `console`, however in the case of fTerm this is defined with an instance of SimpleUI. Internally fControl will make calls to `term.log` though I intend to make it possible to callback to the `log` method if it does not detect SimpleUI-specific methods being available.

# Events

fcontrol produces the following events:

* unknowncmd: Reports when a server-side command is unknown.
    * Reports: payload(JSON)