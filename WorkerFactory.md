# workerFactory
workers generator

### Functionalities
#### create(worker_type, router, config)
&nbsp;&nbsp;&nbsp; Create new worker
<br /><br />

### Entities
#### Types (SQS, RabbitMQ - TBD) 
```js
const workerFactory = require('queue-router').workerFactory;
// workerFactory.Types.SQS
// workerFactory.Types.RabbitMQ
```
&nbsp;&nbsp;&nbsp; **SQS Config** <br />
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