The integration of Solar2MQTT in HomeAssistant has changed fundamentally. SoftWareCrash and Jarnsen did a Discover together. This means that no entries are required in the configuration.yaml to create the sensors.

# Requirements:


**1. MQTT broker installed in HomeAssistant**

<a href="http://www.youtube.com/watch?feature=player_embedded&v=44vWgvT_wQc" target="_blank">
 <img src="http://img.youtube.com/vi/44vWgvT_wQc/0.jpg" alt="Watch the video" />
</a>


**2. Victon2MQTT must be installed and configured.**

![268757065-3e64a4b7-74dc-4ff0-b835-d271351c3f61](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/2ce4fc5d-f0b0-4305-85f5-56e07068d1c2)



**3. There must be data in the WebUI.**

![268757125-3b1c7c6c-72dd-4b83-9cce-ec6430364eaa](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/02e94056-5acb-4299-ba11-fae16a309d88)



# Integration in HomeAssistant:



**1. Check whether data is available in the WebUI!!**


![268757189-ed410dfa-9396-4aff-9d81-096cc360031f](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/56eeaa56-af99-49e8-83dd-f48b38f333da)



**2. Go to the address bar of the browser in WebUI and enter http://WebUI-IP/set?ha**


![268757357-5378d5df-1fe3-4ecb-a1ce-6b3bc4e84a7c](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/753800af-7c39-4f0d-ac7e-c82d4c5e1d57)
![268761336-2eb41c60-0d3c-42e8-ab39-04da0a13cf74](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/f1587d04-ed73-45e3-a747-931b25b4e9b6)




# Display in HomeAssistant


**1. As a device in MQTT list**

![268757485-0469b123-a505-4977-8b05-1776b8dac098](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/788f521f-1ffd-4544-b3bd-a4d003d4c5d9)



**2. The device itself**


![268760815-88496533-d174-4019-9d51-46eaeae3c4ac](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/af7ea262-f585-48a6-a2a1-1219e5a6b45a)
![268761388-b08f7b05-d241-4c03-9ea3-d880d962d575](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/80cced29-6207-4ace-b5d9-f00b847480e4)



**3. In the dashboard**


![268757579-7fa2a8a2-6d35-4cad-8161-1ed296bc6e01](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/fdaa36ac-e203-4924-8ddf-c2ea179fd312)
![268757599-82cc15e4-8b67-4901-9000-011e5e33b012](https://github.com/softwarecrash/Solar2MQTT/assets/44615614/fd4db9bb-3fe1-49e5-9e29-eecfe728091c)

If there no data in the dashboard, reboot system!!!

thanks to [@Jarnsen](https://github.com/Jarnsen) for the work!