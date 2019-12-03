**public/index.html**
___
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <link rel="apple-touch-icon" href="https://cdn.glitch.com/158f7515-6108-45ef-a34a-c1b43b6c0940%2Fcs1_ios_icon_.png?v=1568572881691">
<link rel="apple-touch-icon" sizes="152x152" href="https://cdn.glitch.com/158f7515-6108-45ef-a34a-c1b43b6c0940%2Fcs1_ios_icon_152.png?v=1568572736051">
<link rel="apple-touch-icon" sizes="180x180" href="https://cdn.glitch.com/158f7515-6108-45ef-a34a-c1b43b6c0940%2Fcs1_ios_icon_180.png?v=1568572743810">
<link rel="apple-touch-icon" sizes="167x167" href="https://cdn.glitch.com/158f7515-6108-45ef-a34a-c1b43b6c0940%2Fcs1_ios_icon_167.png?v=1568572739969">
    <meta name="viewport" content="width=device-width">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
    <meta name="HandheldFriendly" content="true" />
    <link rel="stylesheet" type="text/css" href="bundle.css">
    <link rel="manifest" href="/manifest.json">
    <link rel="canonical" href="https://game-dev.glitch.me/">
    <link rel="shortcut icon" href="https://cdn.glitch.com/a66c3f5c-9aba-45c0-952e-ccc59d8b0df3%2FCS1_logo_64.png?v=1564891473540">
    
    
  
    <script src="//aframe.io/releases/0.9.2/aframe.min.js"></script>   
    <script src="https://cdn.jsdelivr.net/gh/EricEisaman/aframe-keyboard/dist/aframe-keyboard.min.js"></script>
    <script src="//cdn.rawgit.com/donmccurdy/aframe-extras/v6.0.0/dist/aframe-extras.js"></script>
    <script src="https://unpkg.com/aframe-environment-component@1.1.0/dist/aframe-environment-component.min.js"></script>    
    <script src="/socket.io/socket.io.js"></script>
  
<!--     <script src="https://cdn.jsdelivr.net/gh/EricEisaman/aframe-jukebox@v0.1.13/dist/aframe-jukebox.min.js" ></script> -->
    <!-- aframe-jukebox includes the htmlembed component used in vrui in the main bundle -->
    <script src="aframe-jukebox.min.js"></script>
  
    <script src="bundle.js"></script>
    
  
    
    <script>
      // This is just to force HTTPS (can't do it statically on glitch)
      if(location.protocol == 'http:') location.protocol = 'https:';
      if('serviceWorker' in navigator) {
        navigator.serviceWorker.register('/sw_cache_site.js')
          .then(reg => console.log('Service Worker registered', reg))
          .catch(err => console.error('Service Worker **not** registered', err));
      }
      else {
        console.warn('Service Worker not supported in this browser');
      }   
    </script>  
  </head>
<body>
  
  
   <div style="position:absolute">
      <div id="loading-screen"></div>
   </div>

  
   <div id="scene-container" style="position:relative; display:none" >
     
     
     <a-scene environment="preset: starry; ground: none;" game>       
       
       
      <a-assets>
        <img id="grass" crossorigin="anonymous" src="https://cdn.glitch.com/36918312-2de3-4283-951d-240b263949f7%2Fgrass1.png?v=1561979604396">
        <img id="vr1" crossorigin="anonymous" src="https://cdn.glitch.com/fec96da0-7526-4b9a-aecf-3abbbe7fcdc5%2Fvr.png?v=1567383953311">
        <img id="cs1" crossorigin="anonymous" src="https://cdn.glitch.com/a66c3f5c-9aba-45c0-952e-ccc59d8b0df3%2FCS1_logo_512.png?v=1564891633017">
        <img id="chip" crossorigin="anonymous" src="https://cdn.glitch.com/fec96da0-7526-4b9a-aecf-3abbbe7fcdc5%2Fchip.png?v=1567384714024">
        <img id="mel" crossorigin="anonymous" src="https://cdn.glitch.com/fec96da0-7526-4b9a-aecf-3abbbe7fcdc5%2Fmel.png?v=1567389128396">
      </a-assets>
       
      <!-- You can use a ground plane or simply add a floor in your scene model. --> 
      <a-plane id="ground" material="src:#grass; repeat: 700 700; 
               transparent: true; shader: flat" height="500" width="500" 
               position="0 0.1 0" rotation="-90 0 0"></a-plane>
      
      <!-- Scene Model-->
      <a-entity id="scene-model" 
                position="0 0.1 0"
                shadow="receive: true"
                gltf-model="url(https://cdn.glitch.com/376724db-dc5f-44ca-af35-36d00838079c%2Fnature_scene.glb?v=1562355917189)"></a-entity>

      <!-- Nav Mesh -->
<!--       <a-entity id="navmesh"
                gltf-model="url()"
                position="0 0 0"
                visible="false"
                nav-mesh></a-entity> -->


      <a-entity grabbable  log="max:10;channel:grab" geometry="primitive: plane" 
                position="-9.25 2 -11.2" rotation="0 90 0" scale="2 2 2" 
                material="color: #153D0F; side:double" text="color: #CEA579">
      </a-entity>
       
       
     <a-entity gltf-model="https://cdn.glitch.com/8294eaa5-5d27-4cd6-9c0c-ce42d3cabdfc%2Fpotion.glb?v=1566412875364"
               position="12 0 -13"
               grabbable
               id="potion"
               ></a-entity>  
       
       
       
  
         
       
     
     <a-player></a-player>
     
       
       
     <a-jukebox position="0 2.2 -8" 
                scale="2 2 2"
                tracks="539018871 , 471053673 , 207323417 , 587979555 , 289829014 , 154728402 , 267080399 , 467164248 , 119221738 , 509421603"
                songs="Old Town Road , Boo'd Up Reggae Remix , See You Again , Sucker Remix , Rockabye , My Cherie Amour Remix , Holy , Take Me Home Country Roads , Camisado , Calma"
                cs1-jukebox></a-jukebox>
       
       
      <a-entity light="type: ambient; color: #BBB; intensity: 0.4"></a-entity>
      <a-entity light="type: directional; color: #FFF; intensity: 0.5" position="-0.5 100 100"></a-entity> 
       
       
     </a-scene>
     
     <div id="mobile-btn-container" ></div>
     
     <input id="mobile-chat-input" placeholder="Enter message ..." >
     
     <div style="width:0;overflow:hidden;z-index:-1000">
       <input id="standard-chat-dummy">
     </div>
     
     <div id="login"></div>
     
   </div>
  
  
</body>  
</html>


```

___
**src/core/config/client-config.js**
___

```
{
    "gameName": "CS1 Community Park",
	"welcomeMsg": "Welcome to CS1 Community Park . . . . . . Please join us at 9pm for some tasty roasted ... marshmallow smores.",
  "playerLeftMsg": "... has packed up and headed for home.",
    "theme": {
        "fontFamily": "Arial",
        "titleFontColor": "#C4A43C",
        "formColor": "#fff",
        "formFontColor": "white",
        "formButtonColor": "#A82F1E",
        "overlayColor": "rgba(0,0,0, 0.9)",
        "fontSize": 2,
        "logo":"https://cdn.glitch.com/a66c3f5c-9aba-45c0-952e-ccc59d8b0df3%2FCS1_logo_64.png?v=1564891473540"
    },
    "avatar": {
        "models": [{
            "type": 2,
            "url": "https://cdn.glitch.com/984a335f-9425-469e-8978-85c88c06d624%2Fboz_head.glb?v=1566741683664",
            "lefthand": "https://cdn.glitch.com/984a335f-9425-469e-8978-85c88c06d624%2Fboz_lefthand.glb?v=1566749593952",
            "righthand":"https://cdn.glitch.com/984a335f-9425-469e-8978-85c88c06d624%2Fboz_righthand.glb?v=1566749593705",
            "scale": 1,
            "yOffset": 0,
            "animations": {
                "idle": "idle",
                "walk": "walk"
            },
            "msg": {
                "color": "orange",
                "offset": "0 1.75 0"
            }
        }, {
            "type": 1,
            "url": "https://cdn.glitch.com/7001d18b-ab06-4934-84ee-f9bc0645e42c%2Fchip_eyes_pack.glb?1553596528401",
            "scale": 0.75,
            "yOffset": 0.1,
            "animations": {
                "idle": "idle",
                "walk": "walk"
            },
            "msg": {
                "color": "orange",
                "offset": "0 4 0"
            }
        }, {
            "type": 1,
            "url": "https://cdn.glitch.com/fec96da0-7526-4b9a-aecf-3abbbe7fcdc5%2Fmel.glb?v=1567388543651",
            "scale":0.75,
            "yOffset": 0.1,
            "animations": {
                "idle": "idle",
                "walk": "walk"
            },
            "msg": {
                "color": "orange",
                "offset": "0 4 0"
            }
        }]},
    "sounds": {
        "playerJoined": {
            "url": "https://cdn.glitch.com/c6f972e4-0e71-47c3-85c6-30f0ce9dcba1%2Fthunder.mp3?v=1562601088647"
        },
        "playerLeft": {
            "url": "https://cdn.glitch.com/c6f972e4-0e71-47c3-85c6-30f0ce9dcba1%2Fthunder.mp3?v=1562601088647"
        }
    },
    "bgm": {
        "songs": [247087410],
        "volume": 0.2,
        "playAll": true,
        "initialDelay": 5000
    },
    "voice": {
        "name": "Google UK English Female",
        "rate": 1,
        "pitch": 1,
        "volume": 1,
        "welcomeDelay": 4000
    }
}


```

___

**public/manifest.json**
___

```
{
  "name": "CS1",
  "short_name": "CS1",
  "description": "Introduction to Computer Science through Game Design and Development.",
  "icons": [
    {
      "sizes": "192x192",
      "type": "image/png",
      "src": "https://cdn.glitch.com/a66c3f5c-9aba-45c0-952e-ccc59d8b0df3%2FCS1_logo_192.png?v=1564891473987"
    },
    {
      "sizes": "512x512",
      "type": "image/png",
      "src": "https://cdn.glitch.com/a66c3f5c-9aba-45c0-952e-ccc59d8b0df3%2FCS1_logo_512.png?v=1564891633017"
    }
  ],
  "display": "fullscreen",
  "orientation":"landscape",
  "background_color": "white",
  "theme_color": "maroon",
  "start_url": "/index.html"
}

```