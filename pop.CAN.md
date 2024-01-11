Pop.CAN is easy and fast educational Library for CAN Protocol. It supports can communication and provides motor control and sensor monitoring using CAN communication.  


------------------
## Class Can
> Class used whe using CAN interface.  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Can(dev='can0', bitrate=500000)` : Can Object.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`write(msg_id, buf, is_extended=False)` : Sends a message via can communication.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`msg_id` : Number of Message ID.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`buf` : It is a message to be transmitted through can communication.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`is_extended` : Check if the set ID is extended id.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`read(timeOut=2)` : Recv a message via can communication.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`timeOut` : Time to wait for message.    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setFilter(can_id, mask=0x7FF)` : Set the id filter for incoming messages.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`can_id` : Can message id.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`mask ` : Can filter mask.  
<br/>

* **Example**
~~~python
from pop.CAN import Can
can = CAN()
can.write(0x0F0,[0x00])
recv = can.read()
print(recv)
~~~
