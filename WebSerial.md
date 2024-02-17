# WebSerial

WebSerial is used to publish MQTT commands  on the MQTT broker. These commands are simultaneously read by Solar2MQTT and forwarded to the inverter. In addition, WebSerial issues a message each time Solar2MQTT has received data from the inverter and has published it on the MQTT broker: „Data sent to MQTT Server… Done“.

Warning: Commands are not checked by Solar2MQTT. Incorrect commands can damage the inverter and whatsoever. Command lists can be found here: <https://github.com/softwarecrash/Solar2MQTT/tree/master/Protocol>    

WebSerial publishes the commands in the MQTT-broker at the address: 

`HAS2ML1/DeviceControl/Set\_Command`, 

where "HAS2ML1" stands for the MQTT-topic. If you don’t know your MQTT-topic, you may look it up under "Solar2MQTT > Settings > Configure".

 WebSerial publishes the response from the inverter in the MQTT broker at the following address:

`HAS2ML1/DeviceControl/Set\_Command\_answer` 

where "HAS2ML1" again has to be replaced with your MQTT topic.

## CALL WebSerial

![Aspose Words b10c2ea8-6b76-442b-ba9f-8fb48c37d40a 001](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/106c27f8-ee98-49ba-9476-584aae901283)

## FUNCTION

![Aspose Words b10c2ea8-6b76-442b-ba9f-8fb48c37d40a 002](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/ce9298b7-24c6-4381-9c7f-0dbcd12ff02c)

| Button                                                         | Explanation                       |
|:--------------------------------------------------------------:|:--------------------------------- |
|  
![Aspose Words b10c2ea8-6b76-442b-ba9f-8fb48c37d40a 003](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/6edafcfb-0755-4317-8a82-602a437ac8e2) | Show time marks in the log ON/OFF |
| ![Aspose Words b10c2ea8-6b76-442b-ba9f-8fb48c37d40a 004](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/42767875-22c8-4e03-a882-5120a2042a7f) | Stop scrolling ON/OFF             |
| ![Aspose Words b10c2ea8-6b76-442b-ba9f-8fb48c37d40a 005](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/5288c3a0-6ff3-453d-bb18-ca7f506701e2) | Clear display                     |
|  ![Aspose Words b10c2ea8-6b76-442b-ba9f-8fb48c37d40a 006](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/deda7d7b-4db0-477a-aed5-10f1eab814bf) | Send command                      |

The following two commands can be tried if your inverter uses the P18 protocol:

| Command | Function           |
|:-------:|:------------------ |
| ^P005PI | Query protocol ID  |
| ^P004T  | Query current time |

The response to the commands is not shown in WebSerial. It can be viewed within the [MQTT Explorer](https://mqtt-explorer.com/). The description for this can be found in the Solar2MQTT-Wiki in the chapter "Set Parameters".
