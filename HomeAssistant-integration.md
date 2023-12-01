The integration of Solar2MQTT in HomeAssistant has changed fundamentally. SoftWareCrash and Jarnsen did a Discover together. This means that no entries are required in the configuration.yaml to create the sensors.

# Requirements:


**1. MQTT broker installed in HomeAssistant**

<a href="http://www.youtube.com/watch?feature=player_embedded&v=44vWgvT_wQc" target="_blank">
 <img src="http://img.youtube.com/vi/44vWgvT_wQc/0.jpg" alt="Watch the video" />
</a>


**2. Solar2MQTT must be installed and MQTT configured.**

![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/5ab012f5-f492-4c4e-af9f-31ad1d70b6d8)


**3. There must be data in the WebUI.**


![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/e29a9808-b203-48ab-987a-08353fc59809)




# Integration in HomeAssistant:



**1. Check whether data is available in the WebUI!!**


![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/c789eeaf-ce74-4ee9-8445-78ce7ed1d70c)



**2. Go to Settings**


![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/cd29daa6-cf3a-48a3-a871-f452f3382f9a)

**3. Go to Configure and click HA Discovery on**

![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/3dfb34f1-1ba1-47e5-8564-34471bea3f2c)


**4. Click Save settings, the ESP will do a reboot**

![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/d18b0abd-721b-4a93-ab7b-55bbaf254e4b)
![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/72fa6812-21ff-4800-8757-57f095b33fb3)





# Display in HomeAssistant


**1. As a device in MQTT list**

![4](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/0469b123-a505-4977-8b05-1776b8dac098)



**2. The device itself**

![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/fdb01b83-3373-4861-a6b6-b0890a15d4b3)
![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/4be9e998-352a-46fc-a380-d19f8d836764)





**3. In the dashboard**

![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/c0322e9b-1f2e-4eeb-b82d-535642d53d72)
![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/bcff0937-ddb3-4f6e-bb52-e20c20b0aa8c)


# If there no data in the dashboard, reboot Home Assistant!

thanks to @Jarnsen for the work!