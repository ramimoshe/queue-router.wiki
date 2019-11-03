## Route Table
### Functionalities
#### add(message_type, config_object)
&nbsp;&nbsp;&nbsp; add new route
<br /><br />
### Entities

#### message_type
&nbsp;&nbsp;&nbsp; Your message type to listen to

#### config_object
&nbsp;&nbsp;&nbsp; route configuration
```js
{
   "handler": "", // function, required"
   "validation": { // object, optional
      "schema": "" // Joi Schema, required 
   }
}
```