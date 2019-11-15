### emit_log.py

```
#!/usr/bin/env python
import pika
import sys

# Init connection between client and broker
connection = pika.BlockingConnection(
    pika.ConnectionParameters(host='localhost'))

# Init one channel in this connection
channel = connection.channel()

# defined the exchanged that we wanted to connect to
channel.exchange_declare(exchange='logs', exchange_type='fanout')

# Sending data through the channel established above
message = ' '.join(sys.argv[1:]) or "info: Hello World!"
channel.basic_publish(exchange='logs', routing_key='', body=message)
print(" [x] Sent %r" % message)
connection.close()
```

***
### receive_logs.py
```
#!/usr/bin/env python
import pika

# Init the connection with rabbitmq server
connection = pika.BlockingConnection(
    pika.ConnectionParameters(host='localhost'))
# Init 1 other channel in this new connection between the consumer and broker
channel = connection.channel()

# define and create the exchanged with fanout mode
# fanout mode send data received from the client to EVERY single queue connected with it
channel.exchange_declare(exchange='logs', exchange_type='fanout')

# Define queue = "" mean the broker will create a new queue attached with the new consumer
# exclusive = True to delete the queue when the consumer is diconnected or removed
result = channel.queue_declare(queue='', exclusive=True)

# Get the new queue name
queue_name = result.method.queue

# bind the new queue name to the exchange
channel.queue_bind(exchange='logs', queue=queue_name)

# Receive the data from the client( emitter )
print(' [*] Waiting for logs. To exit press CTRL+C')

def callback(ch, method, properties, body):
    print(" [x] %r" % body)

# Consume data from the queue defined above
channel.basic_consume(
    queue=queue_name, on_message_callback=callback, auto_ack=True)

channel.start_consuming()
```
