To publish to a specific topic, you will need to first create this topic in PubSub. 

Then you can use `publishTelemetry(String subfolder, String data)` to publish the data. 

You would use this function as follows:

> `publishTelemetry("/topic-name","Data");`