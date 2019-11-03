## Queue Listener

### Functionalities
#### init()
&nbsp;&nbsp;&nbsp; inititalize worker 

#### start()
&nbsp;&nbsp;&nbsp; start worker (start listen to queue and pull messages)
<br /><br />

### Events
- error:              Fired on general errors.
- message_error:      Fired when an error occurs processing the message.
- message_received:   Fired when a message is received.
- message_processed:  Fired when a message is successfully processed and removed from the queue.
- stopped:            Fired when the consumer finally stops its work.
- idle:               Fired when the queue is empty (All messages have been consumed).