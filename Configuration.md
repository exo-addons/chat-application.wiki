eXo Chat can be configured with properties file or system properties.

# Available Properties

## Services

### servicesImplementation
2 possible services implementations : **mongo** or **jcr** (jcr implementation is available as demo mode only, it can't be used in Production)

Default value : _mongo_

### weemoKey
Weemo gives access to Video conferencing and screen sharing features. A key is needed.
If empty, Video conferencing is deactivated.

Default value : EMPTY







## MongoDB

### dbServerType
If using MongoDB, you can set **mongo** db or an **embed**

Default value : _mongo_

### dbServerHost
Host of DB server.

Default value : _localhost_

### dbServerPort
Port of DB server.

Default value : _27017_

### dbName
Name of the Chat database in Mongo

Default value : _chat_

### dbAuthentication
Is authentication needed?

Default value : _false_

### dbUser
If authentication, database username

Default value : EMPTY

### dbPassword
If authentication, database password

Default value : EMPTY






## Chat Server

### chatServerBase
Base URL of the Chat Server. Chat server can run on a dedicated server.
Base URL must use a format like : _http://127.0.0.1:8080_

If empty, eXo Chat will use the Client server as the Chat Server BaseURL. Thus, this automatic mode won't run with a Two-Servers installation. 

Default value : EMPTY

### chatServerUrl
URL to access Chat Server

Default value : _/chatServer_

### chatPortalPage
Page where is installed eXo Chat

Default value : _/portal/intranet/chat_

### chatCronNotifCleanup
Cron job value to clean read notifications

Default value : _0 0/60 * * * ?_

### publicAdminGroup
eXo group who will answer to Public discussions

Default value : _/platform/administrators_

### teamAdminGroup
eXo group who can create Teams

Default value : _/platform/administrators_

### chatPassPhrase
Secret passphrase to access Rest services

Default value : _chat_

### publicMode
Public mode allows to have unauthenticated discussions in the Chat with a Support team

Default value : _false_

### chatReadDays
When getting message from a room. How many days in the past should we go.

Default value : _30_

### chatReadTotalJson
How many messages can we get in the Chat room?

Default value : _200_

### chatReadTotalTxt
How many messages can we export in the Chat room?

Default value : _2000_








## Chat Client updates

### chatIntervalChat
Interval to refresh Chat messages in milliseconds

Default value : _3000_ 

### chatIntervalSession
Interval to keep Chat session alive in milliseconds

Default value : _60000_

### chatIntervalStatus
Interval to refresh User status in milliseconds

Default value : _15000_

### chatIntervalNotif
Interval to refresh Notifications in the main menu in milliseconds

Default value : _3000_

### chatIntervalUsers
Interval to refresh Users list in milliseconds

Default value : _5000_

### chatTokenValidity
Time after which a token won't be valid. A use will then be considered _offline_

Default value : _25000_





## SMTP Mail Server

### mailHost
For report support in Meeting notes, Host of the SMTP Mail Server.

Default value : _smtp.gmail.com_

### mailPort
Port of SMTP Mail Server

Default value : _587_

### mailUser
User used for SMTP Authentication

Default value : _exo_

### mailPassword
Password used for SMTP Authentication

Default value : EMPTY

# How to change default values

## Properties file

you can copy a _chat.properties_ file into _tomcat/conf/_.
Each property will override default values.
Example :
> servicesImplementation=mongo

> weemoKey=---

> dbServerType=mongo

> dbServerHost=127.0.0.1

> dbServerPort=27017

> dbName=chat

> dbAuthentication=false

> dbUser=admin

> dbPassword=pass

> chatServerBase=localhost

> chatServerUrl=/chatServer

> chatPortalPage=/portal/intranet/chat

> chatIntervalNotif=3000

> chatIntervalChat=3000

> chatIntervalSession=60000

> chatIntervalStatus=15000

> chatIntervalUsers=5000

> chatPassPhrase=chat

> chatCronNotifCleanup=0 0/60 * * * ?

> publicMode=false

> publicAdminGroup=/platform/administrators

> teamAdminGroup=/platform/users

> chatTokenValidity=25000

> chatReadDays=30

> chatReadTotalJson=200

> chatReadTotalTxt=2000

> mailHost=smtp.gmail.com

> mailPort=587

> mailUser=exo

> mailPassword=---



## System properties
You can also use System properties when starting tomcat.
In this case, you will use a prefix "_chat._".

To override the DB name for example you can use :
-Dchat.dbName=chatProd