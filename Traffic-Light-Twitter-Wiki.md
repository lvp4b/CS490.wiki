**Description**: This is an IoT project that uses the previous project [Traffic Light Simulator](https://github.com/lvp4b/CS490/wiki/Traffic-Light-Wiki) and configure raspberry pi and node-red so the text that is input to node-red should go to twitter as tweet through raspberry pi rather than node-red itself.

**Materials Used**:

* Arduino Mega 2560
* Red LED
* Green LED
* Yellow LED
* Dupont wires
* 220 Ohm resistors
* Raspberry pi

* Twitter API

**Code Snippets**:

* _Code for Raspberry Pi_
```
from datetime import datetime
import twitter
import socket
api = twitter.Api(consumer_key="<ENTER CONSUMER KEY>",
                  consumer_secret="<ENTER CONSUMER SECRET>",
                  access_token_key="<ENTER TOKEN KEY>",
                  access_token_secret="<ENTER TOKEN SECRET KEY>")
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind(("0.0.0.0", 25565))
while True:
    data, _ = sock.recvfrom(128)
    print(api.PostUpdate(f"At {datetime.now()}, the stoplight turned {str(data, 'utf-8')}"))
```

**Video Link**: [ICP 9 Video](https://www.youtube.com/watch?v=OqEceIsW9S4)

**Screenshots**:
![](https://i.imgur.com/cCOnJ3K.png)

![](https://i.imgur.com/Wh3qpHJ.png)

**Learning from lesson**:  None, project consist of putting ICP 4 and 7 together.

**Reference**: Traffic light [Code](https://github.com/lvp4b/CS490/wiki/Traffic-Light-Wiki)