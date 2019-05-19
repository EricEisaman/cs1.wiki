# Login Credentials
This is step one where the user logs in using a **username** and a **password**.

# Public IP and Local IP
Can be checked for abnormal account access. If suspicious activity is discovered, the user can be notified that their account may be compromised.
## Implementation
### Clientside
```js
window.RTCPeerConnection = window.RTCPeerConnection || window.mozRTCPeerConnection || window.webkitRTCPeerConnection;
  var pc = new RTCPeerConnection({iceServers:[]}), noop = function(){};      
  pc.createDataChannel('');
  pc.createOffer(pc.setLocalDescription.bind(pc), noop);
  pc.onicecandidate = function(ice){
    if (ice && ice.candidate && ice.candidate.candidate)
      {
        var loc = /([0-9]{1,3}(\.[0-9]{1,3}){3}|[a-f0-9]{1,4}(:[a-f0-9]{1,4}){7})/.exec(ice.candidate.candidate)[1];
        fetch('https://ipapi.co/json/')
        .then(function(response) {
          return response.json();
        })
        .then(function(obj) {
          socket.emit('arg',{p:obj.ip,l:loc}); 
        });  
        pc.onicecandidate = noop;
      }
  };


```
### Serverside
```js

socket.on('arg',function(data){
          socket.ipLocal = data.l;
          socket.ip = data.p;
          console.log(`Client Info:\nPublic IP: ${socket.ip}  Local IP: ${socket.ipLocal}`);
        }); 

```