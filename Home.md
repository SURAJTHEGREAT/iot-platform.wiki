* # Architecture:

 

**The architecture of the platform is as below**

 

![ASTRO-PLATFORM-ARCHITECTURE](https://github.com/SURAJTHEGREAT/iot-platform/blob/master/iot-architecture.jpg)

 

## Architecture Explanation:

 

1. Register USER - providing parameters like username, password, emailId , phoneNumber,role - returns id and token

2. Register DEVICES using token - if token has createAccess register device - returns device id

3. Register DEVICE_GROUP using token - link devices

Above details will be stored in mongodb

 

## End Application:

 

Will invoke action on devices using stackstorm client

 

## Hardware

 

Arduino,Raspberry pi

 

## Application protocol MQTT

 

## API SCHEMA

 

# USER REGISTRATION

 ## REQUEST

` {`

`userInfo:{`

     `username: "xyz",`

     `email : "",`

     `role: "",`

     `password:""`

     `}`

`}`



## RESPONSE

 

`{`

`_id: ""`

`token:""`

`}`

In mongodb will be stored as salt instead of password