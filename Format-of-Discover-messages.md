# Format of Discover messages

Discover is based on JSON messages. The purpose of this page is to indicate the format of messages. A description of the fields is done.

## Generic message

Generic message can be transmitted by the application itself. The format of the generic message is the following:
```
{
   "event":"<event name>",
   "pid":"<process id>",
   "iid":"<instance id>",
   "hostName":"<hostname>",
   "data":<JSON object>
}
```

The event name is the name of message. Data transmitted is a JSON object. Process and instance IDs are UUID4 strings that should be unique. The hostname is the hostname of the machine. IDs and hostname are computed by the library itself (but it is also possible to set them using `discover_set_option` function).

## Hello message

The hello message is a generic message with a specific data JSON format as shown below.
```
{
   "event":"<event name>",
   "pid":"<process id>",
   "iid":"<instance id>",
   "hostName":"<hostname>",
   "data":{
      "isMaster":<boolean>,
      "isMasterEligible":<boolean>,
      "weight":<double>,
      "address":"0.0.0.0"
   }
}
```

An optional "advertisement" object maybe specified by the application. An hello message example is provided below.
```
{
   "event":"hello",
   "pid":"8c503e2c-3077-421b-9ef7-a146fc3f7b05",
   "iid":"3291968f-2ebf-4121-b58d-4413cea9b4ba",
   "hostName":"kubuntu-VirtualBox",
   "data":{
      "isMaster":true,
      "isMasterEligible":true,
      "weight":-0.1607557088,
      "address":"0.0.0.0",
      "advertisement":{
         "type":"monitor",
         "name":"monitor",
         "key":"$$",
         "port":0
      }
   }
}
```
