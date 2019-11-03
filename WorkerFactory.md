## workers generator

### Functionalities
#### create(worker_type, router, config)
&nbsp;&nbsp;&nbsp; Create new worker <br /><br />
&nbsp;&nbsp;&nbsp; **Params** 

1. **worker_type**: SQS, RabbitMQ - TBD
```js
const workerFactory = require('queue-router').workerFactory;
// workerFactory.Types.SQS
// workerFactory.Types.RabbitMQ
```
2. **router**: route table
```js
  const Router = require('queue-router').Router;
  const router = new Router();
  // ...
```
3. **config**: queue configuration 
&nbsp;&nbsp;&nbsp; <br />
+ SQS Config
``` js
{
   "queue": { // object, required
      "aws": { // object, required
         "credentials": { // object, optional
            "region": "", // string, optional, (default from env AWS_REGION)
            "accessKeyId": "", // string, optional, (default from env AWS_ACCESS_KEY_ID)
            "secretAccessKey": "", // string, optional, (default from env secretAccessKey)
         },
         "batchSize": "", //int, optional, (size of batch, default 10)
         "queueUrl": "", //string, required, (url to sqs)
}
```