# Kafka Connect Log Analytics
## Log Analytics sink connector for Kafka-Connect
* This connector pull messages from Kafka topic and send to log analytics custom logs
* Only supported message format is JSON with schema
* This derives log analytics columns based on the schema of the message received
* Messages appear in log analytics under "Custom Logs" with "_CL" as post fix to given topic i.e. if "DATASINKLOGS" is source topic then messages will be displayed in log analytics under custom logs with name "DATASINKLOGS_CL"

## Sample Connector
{	<br />
	 “name”:”sink-connector-1”<br />
	 "connector.class": "io.kafka.connect.log.anlaytics.sink.LogAnlayticsSinkTask",<br />
	 "tasks.max": "1",<br />
	 "workspace.id":"xxxxx-xxxx-xxxx-xxxx-xxxxxxxx",<br />
	 "workspace.key":"xxxxxxxxxx==",<br />
	 "topics": "DATASINKLOGS"<br />
}

## connector properties
<table>
<tr><th>Name</th><th>Description</th></tr>
<tr><td>name</td><td>connector name, should be unique across connect-config topic for log analytics</td></tr> 
<tr><td>connector.class</td><td>connector class responsible for data sync. in this case always "io.kafka.connect.log.anlaytics.sink.LogAnlayticsSinkTask" </td></tr> 
<tr><td>tasks.max</td><td>no. of parallel tasks (by default 1)</td></tr> 
<tr><td>workspace.id</td><td>workspace id for log analytics work space</td></tr> 
<tr><td>workspace.key</td><td>workspace key for log analytics work space</td></tr>
<tr><td>topics</td><td>topic from which messages need to be consumed and send to log analytics. For now only one topic per connector is supported</td></tr>
</table>
 

