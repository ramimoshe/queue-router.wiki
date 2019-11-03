## Route Table
### Functionalities
#### add(message_type, config_object)
&nbsp;&nbsp;&nbsp; add new route<br /> <br /> 
&nbsp;&nbsp;&nbsp; **Params** 

1. message_type: Your message type to listen to

2. config_object: route configuration
```js
{
   "handler": "", // function, required"
   "validation": { // object, optional
      "schema": "" // Joi Schema, required 
   }
}
```