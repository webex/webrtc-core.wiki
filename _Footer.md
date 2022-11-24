test result of invoking `audioTrack.getMediaStreamTrack().getSettings()` and `audioTrack.getMediaStreamTrack().getConstraints()`:
For Chrome:
	1.	I passed customized microphoneDeviceId, echoCancellation, bitrate and sampleRate to create microphone track, but in result of `audioTrack.getMediaStreamTrack().getSettings()`, only device id is set correctly. echoCancellation result is always true, no bitrate in result, sampleRate is higher then what I pass.
		The result of `audioTrack.getMediaStreamTrack().getConstraints()` just contains correct deviceId and sampleRate.
	2.	After apply constraints manually. getSettings result doesn't change, getConstraints result does not change directly, but after several seconds, getConstraints changes.
	3.	When I wait for more seconds, getSettings result still doesn't change any more.
For Firefox:
	1.	Create microphone track situation: in both getSettings and getConstraints result, sampleRate and bitrate info are hidden, deviceId is right. But echoCancellation is always true in getSettings, meanwhile it's hidden in getConstraints
	2.	Apply constraints situation: getSettings result keeps same, getConstraints result can not see echoCancellation directly, but after several seconds, it changes.
	3.	When I wait for more seconds, echoCancellation in getSettings finally changes. Both autoGainControl and noiseSuppression changes to false with it.

***

![image](https://user-images.githubusercontent.com/15974131/203677870-be802389-457b-4fdb-89fd-8ad5b8918276.png)
![image](https://user-images.githubusercontent.com/15974131/203677887-92ad5206-173f-4d8d-aac3-97d701f2bb3f.png)
![image](https://user-images.githubusercontent.com/15974131/203677907-0edf9e16-ffc7-40b8-9fc8-1d25abe218e1.png)
![image](https://user-images.githubusercontent.com/15974131/203677916-98c9ee20-6807-435e-a617-cad9ef6957bf.png)
![image](https://user-images.githubusercontent.com/15974131/203677896-531c45f7-bdbc-46c0-b3de-dc67fb5f07ba.png)
