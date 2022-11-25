test result of invoking `audioTrack.getMediaStreamTrack().getSettings()` and `audioTrack.getMediaStreamTrack().getConstraints()`:

For Chrome:

1. passed customized microphoneDeviceId, echoCancellation, bitrate and sampleRate to create microphone track, but in result of `audioTrack.getMediaStreamTrack().getSettings()`, only device id is set correctly. echoCancellation result is always true, no bitrate in result, sampleRate is higher then what I pass.

The result of `audioTrack.getMediaStreamTrack().getConstraints()` just contains correct deviceId and sampleRate.

2. After apply constraints manually. getSettings result doesn't change, getConstraints result does not change directly, but after several seconds, getConstraints changes.

3. When I wait for more seconds, getSettings result still doesn't change any more.

For Firefox:

1. Create microphone track situation: in both getSettings and getConstraints result, sampleRate and bitrate info are hidden, deviceId is right. But echoCancellation is always true in getSettings, meanwhile it's hidden in getConstraints

2. Apply constraints situation: getSettings result keeps same, getConstraints result can not see echoCancellation directly, but after several seconds, it changes.

3. When I wait for more seconds, echoCancellation in getSettings finally changes. Both autoGainControl and noiseSuppression changes to false with it.

***

conclusion: We can check current browser supported constraint list via `navigator.mediaDevices.getSupportedConstraints()`, for constraints that are not in the list, it doesn't work if we pass to browser.

***

![04_51_03](https://user-images.githubusercontent.com/15974131/203678521-d59c26b9-84cc-4d02-9cb5-488d8b51744e.jpg)
![04_54_34](https://user-images.githubusercontent.com/15974131/203678517-5a2790c7-434f-4981-a527-8fa03c2186d5.jpg)
![04_55_54](https://user-images.githubusercontent.com/15974131/203678514-5840a758-9c05-408e-8634-145e0d16abba.jpg)
![05_01_25](https://user-images.githubusercontent.com/15974131/203678507-4abbcd44-0548-449c-a854-92590533ec8c.jpg)
![05_04_26](https://user-images.githubusercontent.com/15974131/203678502-b9ac47d2-0e99-4352-8c52-1291cc248400.jpg)
![05_05_59](https://user-images.githubusercontent.com/15974131/203678496-3d437cc2-785e-4987-bb10-3ff0e88c1dcb.jpg)
![05_11_11](https://user-images.githubusercontent.com/15974131/203678483-1e58543f-600d-4bc1-ae85-ad1cd1c77c9f.jpg)
