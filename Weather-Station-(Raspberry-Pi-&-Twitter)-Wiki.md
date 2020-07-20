**Description**: This IoT project sends the sensor's data to Twitter over Raspberry Pi

**Material Used**:
* Weather Station from previous ICP
* Raspberry Pi

* Other: Twitter API

**Code Snippet**s:
* Weather Station Code
[https://github.com/lvp4b/CS490/tree/master/ICP4](https://github.com/lvp4b/CS490/tree/master/ICP4)

** INCLUDE BONUS **
```
import socket, requests, twitter
from datetime import datetime
from time import time, sleep
from picamera import PiCamera
# setup twitter
api = twitter.Api(consumer_key="<Enter Key>",
                  consumer_secret="<Enter secret>",
                  access_token_key="<Enter Key>",
                  access_token_secret="<Enter secret>")
# setup UDP
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind(("0.0.0.0", 25565))
# setup camera
with PiCamera(resolution = "HD") as camera:
    next = time() + 5
    while True:
        data, _ = sock.recvfrom(128)
        airQuality = str(data, "utf-8").split(",")[2]
        requests.post(f"https://io.adafruit.com/api/v2/lvp4b/feeds/air-feed/data",
                      headers = {"X-AIO-Key": "<Enter Key>"},
                      data = {"value": airQuality})
        api.PostUpdate(f"At {datetime.now()}, the air quality was {airQuality} PPM")
        # post a twitter picture every 60 seconds
        if next < time():
            camera.capture("tmp.jpg", format = "jpeg")
            api.PostUpdate(f"At {datetime.now()}... are there any cats?", media = "tmp.jpg")
            next = time() + 60
```

**Video Link**: [https://youtu.be/ZtqWXrOwbUM](https://youtu.be/ZtqWXrOwbUM)

**Screenshot**:
* Twitter : https://twitter.com/lvp4b

![](https://i.imgur.com/lHjZY0j.png)

**Learning from lesson**: Learned how to use twitter api for auto tweets.