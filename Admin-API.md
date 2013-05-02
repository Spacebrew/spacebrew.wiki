## Add Client App
Message that is forwarded from Spacebrew server to Admin clients. It has the same format as the Client app connection message from the Client API, except that it also features a `remoteAddress` attribute that can be used to differentiate between clients with the same name. 

```
{
    "config": {
        "name": "APP NAME",
        "description":"APP DESCRIPTION",
        "publish": { 
            "messages": [ 
                {
                    "name":"PUB NAME",
                    "type":"DATA TYPE",
                    "default":"DEFAULT VALUE (OPTIONAL)"
                }
            ]
        },
        "subscribe":{
            "messages":[
                {
                    "name":"SUB NAME",
                    "type":"DATA TYPE"
                },
            ]
        }, 
        "remoteAddress":"127.0.0.1"
    }
}
```

## Remove Client App
Description of message that is sent from Spacebrew server to Admin apps to notify Admin when a Client app severs its connection from the Spacebrew server. 

```
{
    "remove":[
        {
            "name":"app_two",
            "remoteAddress":"127.0.0.1"
        }
    ]
}
```

## ROUTE MESSAGE DEFINITIONS TO COME SOON