The integration of Solar2MQTT in HomeAssistant has changed fundamentally. SoftWareCrash and Jarnsen did a Discover together. This means that no entries are required in the configuration.yaml to create the sensors.

# Requirements:


**1. MQTT broker installed in HomeAssistant**

<a href="http://www.youtube.com/watch?feature=player_embedded&v=44vWgvT_wQc" target="_blank">
 <img src="http://img.youtube.com/vi/44vWgvT_wQc/0.jpg" alt="Watch the video" />
</a>


**2. Solar2MQTT must be installed and MQTT configured.**

![286875122-5ab012f5-f492-4c4e-af9f-31ad1d70b6d8](https://github.com/softwarecrash/Solar2MQTT-ESP8266/assets/44615614/05bbb8e1-9e05-4015-bc6e-9b1e49d2c0c1)


**3. There must be data in the WebUI.**


![286875434-e29a9808-b203-48ab-987a-08353fc59809](https://github.com/softwarecrash/Solar2MQTT-ESP8266/assets/44615614/afc132a1-eeed-499d-8173-f3adc7965b92)




# Integration in HomeAssistant:



**1. Check whether data is available in the WebUI!!**


![286875488-c789eeaf-ce74-4ee9-8445-78ce7ed1d70c](https://github.com/softwarecrash/Solar2MQTT-ESP8266/assets/44615614/1e87b4e8-b2d6-4dc1-876e-0d55771af4cd)



**2. Go to Settings**


![286875842-cd29daa6-cf3a-48a3-a871-f452f3382f9a](https://github.com/softwarecrash/Solar2MQTT-ESP8266/assets/44615614/bd6aac72-3446-4372-be9c-2b169906edc4)

**3. Go to Configure and click HA Discovery on**

![286876559-3dfb34f1-1ba1-47e5-8564-34471bea3f2c](https://github.com/softwarecrash/Solar2MQTT-ESP8266/assets/44615614/9e4701e6-4df0-40e0-9768-b815f98d2796)


**4. Click Save settings, the ESP will do a reboot**

![286876767-d18b0abd-721b-4a93-ab7b-55bbaf254e4b](https://github.com/softwarecrash/Solar2MQTT-ESP8266/assets/44615614/07892d9b-12c2-48b7-ab11-7720f7c23a72)
![286876917-72fa6812-21ff-4800-8757-57f095b33fb3](https://github.com/softwarecrash/Solar2MQTT-ESP8266/assets/44615614/9f2df6ce-65a3-410b-a183-7b4f5cdba0fe)





# Display in HomeAssistant


**1. As a device in MQTT list**

![268757485-0469b123-a505-4977-8b05-1776b8dac098](https://github.com/softwarecrash/Solar2MQTT-ESP8266/assets/44615614/722f2562-1aa1-48c8-9f1b-ff1485e82bc3)



**2. The device itself**

![286884383-fdb01b83-3373-4861-a6b6-b0890a15d4b3](https://github.com/softwarecrash/Solar2MQTT-ESP8266/assets/44615614/6d2610aa-ca7e-4038-90ca-a7ecb64f11e5)
![286884661-4be9e998-352a-46fc-a380-d19f8d836764](https://github.com/softwarecrash/Solar2MQTT-ESP8266/assets/44615614/0016dbd2-1100-419a-9276-9202134c36ef)





**3. In the dashboard**

![286884872-c0322e9b-1f2e-4eeb-b82d-535642d53d72](https://github.com/softwarecrash/Solar2MQTT-ESP8266/assets/44615614/d06f61fe-babc-4764-bc8b-c10213cd5b93)
![286884964-bcff0937-ddb3-4f6e-bb52-e20c20b0aa8c](https://github.com/softwarecrash/Solar2MQTT-ESP8266/assets/44615614/f0429b9b-65e0-403b-8d3a-44c67fd75d67)


# If there no data in the dashboard, reboot Home Assistant!

thanks to @Jarnsen for the work!