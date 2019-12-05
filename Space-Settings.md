**public/index.html**
___
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link
      rel="apple-touch-icon"
      href="https://cdn.glitch.com/158f7515-6108-45ef-a34a-c1b43b6c0940%2Fcs1_ios_icon_.png?v=1568572881691"
    />
    <link
      rel="apple-touch-icon"
      sizes="152x152"
      href="https://cdn.glitch.com/158f7515-6108-45ef-a34a-c1b43b6c0940%2Fcs1_ios_icon_152.png?v=1568572736051"
    />
    <link
      rel="apple-touch-icon"
      sizes="180x180"
      href="https://cdn.glitch.com/158f7515-6108-45ef-a34a-c1b43b6c0940%2Fcs1_ios_icon_180.png?v=1568572743810"
    />
    <link
      rel="apple-touch-icon"
      sizes="167x167"
      href="https://cdn.glitch.com/158f7515-6108-45ef-a34a-c1b43b6c0940%2Fcs1_ios_icon_167.png?v=1568572739969"
    />
    <meta name="viewport" content="width=device-width" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"
    />
    <meta name="HandheldFriendly" content="true" />
    <link rel="stylesheet" type="text/css" href="bundle.css" />
    <link rel="manifest" href="/manifest.json" />
    <link rel="canonical" href="https://cs1-space.glitch.me/" />
    <link
      rel="shortcut icon"
      href="https://cdn.glitch.com/e0de11d2-e441-4918-b281-cf84cc97401d%2FCS1_Space_64.png?v=1574405959069"
    />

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
      if (location.protocol == "http:") location.protocol = "https:";
      if ("serviceWorker" in navigator) {
        navigator.serviceWorker
          .register("/sw_cache_site.js")
          .then(reg => console.log("Service Worker registered", reg))
          .catch(err =>
            console.error("Service Worker **not** registered", err)
          );
      } else {
        console.warn("Service Worker not supported in this browser");
      }
    </script>
  </head>
  <body>
    <div style="position:absolute">
      <div id="loading-screen"></div>
    </div>

    <div id="scene-container" style="position:relative; display:none">
      <a-scene environment="preset: arches; ground: flat; seed: -2" game>
        <a-assets>
          <img
            id="grass"
            crossorigin="anonymous"
            src="https://cdn.glitch.com/36918312-2de3-4283-951d-240b263949f7%2Fgrass1.png?v=1561979604396"
          />
          <img
            id="cs1"
            crossorigin="anonymous"
            src="https://cdn.glitch.com/a66c3f5c-9aba-45c0-952e-ccc59d8b0df3%2FCS1_logo_512.png?v=1564891633017"
          />
        </a-assets>

        <!-- You can use a ground plane or simply add a floor in your scene model. -->
        <!--       <a-plane id="ground" material="src:#grass; repeat: 700 700; 
               transparent: true; shader: flat" height="500" width="500" 
               position="0 0.1 0" rotation="-90 0 0"></a-plane> -->

        <!-- Scene Model-->

        <!-- Nav Mesh -->
        <!--       <a-entity id="navmesh"
                gltf-model="url()"
                position="0 0 0"
                visible="false"
                nav-mesh></a-entity> -->

        <a-entity
          grabbable
          log="max:10;channel:grab"
          geometry="primitive: plane"
          position="0 2 -9.1"
          rotation="0 0 0"
          scale="2 2 2"
          material="color: #890b0b; side:double"
          text="color: #fff"
        >
        </a-entity>

        <!-- TEMPLATE FOR ADDING YOUR 3D MODELS  -->
        <a-gltf-model
          scale="0.2 0.2 0.2"
          position="0 3.66 0"
          rotation="0 180 0"
          src="https://cdn.glitch.com/e0de11d2-e441-4918-b281-cf84cc97401d%2Flobby.glb?v=1574116209279"
        >
        </a-gltf-model>

        <a-curve id="track1">
          <a-curve-point position="15.7 31.42 -60"></a-curve-point>
          <a-curve-point position="15.7 5.8 -26.5"></a-curve-point>
          <a-curve-point position="15.7 0 -1.16"></a-curve-point>
        </a-curve>

        <a-curve id="track2">
          <a-curve-point position="-15.7 31.42 -60"></a-curve-point>
          <a-curve-point position="-15.7 5.8 -26.5"></a-curve-point>
          <a-curve-point position="-15.7 0 -1.16"></a-curve-point>
        </a-curve>

        <a-curve id="track3">
          <a-curve-point position="0 31.42 -60"></a-curve-point>
          <a-curve-point position="0 30 -26.5"></a-curve-point>
          <a-curve-point position="0 0 25"></a-curve-point>
        </a-curve>

        <a-gltf-model
          id="max-delta"
          alongpath="curve: #track1; dur:3000"
          scale="0.8 0.8 0.8"
          position="16 0 0"
          src="https://cdn.glitch.com/e0de11d2-e441-4918-b281-cf84cc97401d%2Fmax_delta_space_ship.glb?v=1574090454042"
        >
        </a-gltf-model>

        <a-gltf-model
          id="gold"
          src="https://cdn.glitch.com/21fc8213-335d-4ea0-b1cf-7b03acb5be26%2FGold_Ingots.glb?v=1574594492892"
          grabbable
          position="-4 0 -4"
        >
        </a-gltf-model>

        <a-player></a-player>

        <a-entity light="type: ambient; color: #BBB; intensity: 0.4"></a-entity>
        <a-entity
          light="type: directional; color: #FFF; intensity: 0.5"
          position="-0.5 100 100"
        ></a-entity>
      </a-scene>

      <div id="mobile-btn-container"></div>

      <input id="mobile-chat-input" placeholder="Enter message ..." />

      <div style="width:0;overflow:hidden;z-index:-1000">
        <input id="standard-chat-dummy" />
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
  "gameName": "CS1 Space",
  "welcomeMsg": "Welcome to CS1 Space Station!  Our leadership council has just arrived from the recent interstellar conference.  Please make yourself at home.",
  "playerLeftMsg": "... has packed up and headed for home.",
  "theme": {
    "fontFamily": "Arial",
    "titleFontColor": "#C4A43C",
    "formColor": "#fff",
    "formFontColor": "white",
    "formButtonColor": "#A82F1E",
    "overlayColor": "rgba(0,0,0, 1)",
    "fontSize": 2,
    "logo": "https://cdn.glitch.com/e0de11d2-e441-4918-b281-cf84cc97401d%2FCS1_Space_64.png?v=1574405959069"
  },
  "avatar": {
  "models": [
      {
        "type": 1,
        "url": "https://cdn.glitch.com/7001d18b-ab06-4934-84ee-f9bc0645e42c%2Fchip_eyes_pack.glb?1553596528401",
        "thumbnail":"https://cdn.glitch.com/fec96da0-7526-4b9a-aecf-3abbbe7fcdc5%2Fchip.png?v=1567384714024",
        "name":"Chip",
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
      },
      {
        "type": 1,
        "url": "https://cdn.glitch.com/fec96da0-7526-4b9a-aecf-3abbbe7fcdc5%2Fmel.glb?v=1567388543651",
        "thumbnail":"https://cdn.glitch.com/fec96da0-7526-4b9a-aecf-3abbbe7fcdc5%2Fmel.png?v=1567389128396",
        "name":"Mel",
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
      },
      {
        "type": 2,
        "url": "https://cdn.glitch.com/984a335f-9425-469e-8978-85c88c06d624%2Fboz_head.glb?v=1566741683664",
        "lefthand": "https://cdn.glitch.com/984a335f-9425-469e-8978-85c88c06d624%2Fboz_lefthand.glb?v=1566749593952",
        "righthand": "https://cdn.glitch.com/984a335f-9425-469e-8978-85c88c06d624%2Fboz_righthand.glb?v=1566749593705",
        "thumbnail":"https://cdn.glitch.com/fec96da0-7526-4b9a-aecf-3abbbe7fcdc5%2Fvr.png?v=1567383953311",
        "name":"VR-1",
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
      }
    ]
  },
  "sounds": {
    "playerJoined": {
      "url": "https://cdn.glitch.com/376a6bb1-e9b2-4998-af7a-cc4ea70344b8%2Fwheer.mp3?v=1572442693465"
    },
    "playerLeft": {
      "url": "https://cdn.glitch.com/376a6bb1-e9b2-4998-af7a-cc4ea70344b8%2Fwheer.mp3?v=1572442693465"
    }
  },
  "bgm": {
    "songs": [96037874],
    "volume": 0.03,
    "playAll": true,
    "initialDelay": 5000
  },
  "voice": {
    "name": "Google UK English Female",
    "rate": 0.9,
    "pitch": 1,
    "volume": 1,
    "welcomeDelay": 4000
  }
}


```
___

**src/core/components/vrui/controls.js**
___
```
import config from "../../../../.data/client-config.json";
import page1 from "./page1.html";
import page2 from "./page2.html";
import page3 from "./page3.html";
import page4 from "./page4.html";

export const controls = {
  init: function() {
    const m1 = document.querySelector("#menu1");
    const m = document.querySelector("#main");
    const m2 = document.querySelector("#menu2");
    const avatar1 = config.avatar.models[0];
    const avatar2 = config.avatar.models[1];
    const avatar3 = config.avatar.models[2];
    CS1.ui = {};
    CS1.ui.controls = {};

    /* 
  ___           _                     ___    _ _ _       
 | _ ) ___ __ _(_)_ _  _ _  ___ _ _  | __|__| (_) |_ ___ 
 | _ \/ -_) _` | | ' \| ' \/ -_) '_| | _|/ _` | |  _(_-< 
 |___/\___\__, |_|_||_|_||_\___|_|   |___\__,_|_|\__/__/ 
 / __| |_ |___/_ _| |_  | || |___ _ _ ___                
 \__ \  _/ _` | '_|  _| | __ / -_) '_/ -_)               
 |___/\__\__,_|_|  \__| |_||_\___|_| \___|  
     
    */

    const box = document.createElement("a-box");
    box.setAttribute("scale", "0.7 0.7 0.7");
    box.object3D.visible = true;
    box.object3D.position.set(0, 2.3, -0.25);
    box.setAttribute("material", `src:${avatar2.thumbnail}`);
    m2.appendChild(box);

    CS1.ui.controls.showBox = e => {
      box.object3D.visible = box.object3D.visible ? false : true;
    };

    CS1.ui.controls.resetShips = e => {
      const ship = document.querySelector("#max-delta");
      const ship2 = document.querySelector("#max-delta2");
      const ship3 = document.querySelector("#max-delta3");
      if (ship) {
        ship.components.alongpath.reset();
        ship2.components.alongpath.reset();
        ship3.components.alongpath.reset();
      }
    };

    CS1.ui.controls.addBlasterBall = e => {
      const sphere = document.createElement("a-sphere");
      sphere.setAttribute("color", "brown");
      sphere.setAttribute("collectible", "affects:energyDial ; value: -10");
      sphere.setAttribute("launchable", "");
      sphere.classList = "blasterball";
      const pp = CS1.myPlayer.object3D.position;
      sphere.object3D.position.set(pp.x, pp.y + 4, pp.z);
      CS1.scene.appendChild(sphere);
    };

    CS1.ui.controls.addMagicPellet = e => {
      const sphere = document.createElement("a-sphere");
      sphere.setAttribute("color", "purple");
      sphere.setAttribute("scale", "0.3 0.3 0.3");
      sphere.setAttribute("collectible", "affects:magicDial ; value:10");
      sphere.setAttribute("grabbable", "");
      sphere.classList = "magicpellet";
      const pp = CS1.myPlayer.object3D.position;
      sphere.object3D.position.set(pp.x, pp.y + 4, pp.z);
      CS1.scene.appendChild(sphere);
    };

    CS1.callbacks["ESP8266"] = name => {
      CS1.grabbables[name].setAttribute("rotation", "0 0 0");
    };

    CS1.ui.controls.addESP8266 = e => {
      const model = document.createElement("a-gltf-model");
      model.setAttribute(
        "src",
        "https://cdn.glitch.com/e93942d2-015d-47d7-aae4-9f92f2a7d6b5%2FESP8266_lp.glb?v=1557589195138"
      );
      model.setAttribute("grabbable", "postRelease:ESP8266");
      model.setAttribute("scale", "0.2 0.2 0.2");
      model.classList = "esp8266";
      const pp = CS1.myPlayer.object3D.position;
      model.object3D.position.set(pp.x, pp.y + 4, pp.z);
      CS1.scene.appendChild(model);
    };

    /* 
  ___           _                     ___    _ _ _       
 | _ ) ___ __ _(_)_ _  _ _  ___ _ _  | __|__| (_) |_ ___ 
 | _ \/ -_) _` | | ' \| ' \/ -_) '_| | _|/ _` | |  _(_-< 
 |___/\___\__, |_|_||_|_||_\___|_|   |___\__,_|_|\__/__/ 
  ___     |___/   _  _                                   
 | __|_ _  __| | | || |___ _ _ ___                       
 | _|| ' \/ _` | | __ / -_) '_/ -_)                      
 |___|_||_\__,_| |_||_\___|_| \___|
     
    */

    function runOnce() {
      m.setAttribute(
        "sound",
        "src:url(https://cdn.glitch.com/36918312-2de3-4283-951d-240b263949f7%2Fclick.mp3?v=1561929149589)"
      );
      document.removeEventListener("click", runOnce);
    }

    document.addEventListener("click", runOnce);

    const m1b1 = document.querySelector("#menu1-b1");
    if (m1b1)
      m1b1.onclick = e => {
        CS1.__display__stats();
      };

    const m1b2 = document.querySelector("#menu1-b2");
    if (m1b2)
      m1b2.onclick = e => {
        m.innerHTML = page2;
      };

    const m1b3 = document.querySelector("#menu1-b3");
    if (m1b3)
      m1b3.onclick = e => {
        m.innerHTML = page3;
        const mbs = document.querySelectorAll(".main button ,.main.imgLink");
        if (mbs)
          mbs.forEach(b => {
            CS1.ui.controls.addHoverSound(b);
          });
      };

    const m1b4 = document.querySelector("#menu1-b4");
    if (m1b4)
      m1b4.onclick = e => {
        m.innerHTML = page4;
      };

    const m2b1 = document.querySelector("#menu2-b1");
    if (m2b1)
      m2b1.addEventListener("click", e => {
        e.preventDefault();
        box.setAttribute("material", `src:${avatar1.thumbnail}`);
        CS1.socket.playerData.faceIndex = 0;
        CS1.myPlayer._avatarType =
          config.avatar.models[CS1.socket.playerData.faceIndex].type;
      });

    const m2b2 = document.querySelector("#menu2-b2");
    if (m2b2)
      m2b2.addEventListener("click", e => {
        e.preventDefault();
        box.setAttribute("material", `src:${avatar2.thumbnail}`);
        CS1.socket.playerData.faceIndex = 1;
        CS1.myPlayer._avatarType =
          config.avatar.models[CS1.socket.playerData.faceIndex].type;
      });

    const m2b3 = document.querySelector("#menu2-b3");
    if (m2b3)
      m2b3.addEventListener("click", e => {
        e.preventDefault();
        box.setAttribute("material", `src:${avatar3.thumbnail}`);
        CS1.socket.playerData.faceIndex = 2;
        CS1.myPlayer._avatarType =
          config.avatar.models[CS1.socket.playerData.faceIndex].type;
      });

    const m2b1img = document.querySelector("#m2-b1-img");
    const m2b1name = document.querySelector("#m2-b1-name");
    const m2b2img = document.querySelector("#m2-b2-img");
    const m2b2name = document.querySelector("#m2-b2-name");
    const m2b3img = document.querySelector("#m2-b3-img");
    const m2b3name = document.querySelector("#m2-b3-name");

    m2b1img.src = avatar1.thumbnail;
    m2b2img.src = avatar2.thumbnail;
    m2b3img.src = avatar3.thumbnail;

    m2b1name.innerHTML = avatar1.name;
    m2b2name.innerHTML = avatar2.name;
    m2b3name.innerHTML = avatar3.name;

    CS1.ui.controls.addHoverSound = b => {
      b.addEventListener("mouseenter", e => {
        if (CS1.stats.container.getAttribute("visible") && m.components.sound)
          m.components.sound.playSound();
      });
    };
    const mbs = document.querySelectorAll(".menu button , .imgLink");
    if (mbs)
      mbs.forEach(b => {
        CS1.ui.controls.addHoverSound(b);
      });
  }
};



```

___

**src/core/components/vrui/page3.html**
___
```
<h1>Control Panel</h1>

<button onclick='CS1.ui.controls.showBox()'>👩‍Show/Hide Current Avatar Box👩‍</button>

<button onclick='CS1.ui.controls.resetShips()'>🚀Reset Ships🚀</button>    

<button onclick='CS1.ui.controls.addBlasterBall()'>💥Blaster Ball💥</button> 

<button onclick='CS1.ui.controls.addMagicPellet()'>🔮Magic Pellet🔮</button>

<button onclick='CS1.ui.controls.addESP8266()'>⚡Add ESP8266⚡</button>

```

___

**src/core/components/my-components.js**
___

```
import alongpath from "../../com/components/alongpath";

export default (() => {
  function thruster(offset) {
    const t = document.createElement("a-sphere");
    t.setAttribute("radius", "0.6");
    t.setAttribute("position", offset);
    t.setAttribute("shader-frog", "name:Thruster_Shader");
    return t;
  }

  function thrusterSound() {
    const s = document.createElement("a-sound");
    s.setAttribute(
      "src",
      "https://cdn.glitch.com/4b320546-5c89-4b01-9e73-9a6ba6ffff98%2FThruster.mp3?v=1574344231359"
    );
    s.setAttribute("loop", true);
    s.setAttribute("volume", 5);
    s.setAttribute("autoplay", true);
    return s;
  }

  document.addEventListener("gameStart", e => {
    const cyl = document.createElement("a-cylinder");
    cyl.setAttribute("radius", "0.6");
    cyl.setAttribute("height", "3");
    cyl.setAttribute("animate", "");
    cyl.setAttribute("shader-frog", "name:Thruster_Shader");
    CS1.scene.appendChild(cyl);

    CS1.shaderfrog.Thruster_Shader.uniforms.backgroundColor.value.r = "0.2";
    CS1.shaderfrog.Thruster_Shader.uniforms.backgroundColor.value.g = "0.4";
    CS1.shaderfrog.Thruster_Shader.uniforms.backgroundColor.value.g = "1";
    const ship = document.querySelector("#max-delta");
    ship.appendChild(thruster("0 0 5"));
    ship.appendChild(thruster("3.2 0 -4"));
    ship.appendChild(thruster("-3.2 0 -4"));
    ship.appendChild(thrusterSound());
    const ship2 = ship.cloneNode();
    ship2.setAttribute("id", "max-delta2");
    ship2.appendChild(thruster("0 0 5"));
    ship2.appendChild(thruster("3.2 0 -4"));
    ship2.appendChild(thruster("-3.2 0 -4"));
    ship2.setAttribute("alongpath", "curve: #track2; dur:3000");
    ship2.appendChild(thrusterSound());
    CS1.scene.appendChild(ship2);
    const ship3 = ship.cloneNode();
    ship3.setAttribute("id", "max-delta3");
    ship3.appendChild(thruster("0 0 5"));
    ship3.appendChild(thruster("3.2 0 -4"));
    ship3.appendChild(thruster("-3.2 0 -4"));
    ship3.setAttribute("alongpath", "curve: #track3; dur:3000");
    ship3.appendChild(thrusterSound());
    CS1.scene.appendChild(ship3);

    CS1.callbacks["gold"] = e => {
      gold.setAttribute("rotation", "0 0 0");
    };
    const gold = document.querySelector("#gold");
    gold.components.grabbable.data.postRelease = "gold";
  });

  AFRAME.registerComponent("animate", {
    schema: {
      color: { default: "red" }
    },

    init: function() {},

    tick: function(t, dt) {
      const v = Math.sin(t / 600);
      this.el.object3D.position.y = 4 * v + 8;
      this.el.object3D.rotateY(v / 4);
    }
  });
})();


```

___

**public/manifest.json**

___

```
{
  "name": "CS1 Space",
  "short_name": "Space",
  "description": "Introduction to Computer Science through Game Design and Development.",
  "icons": [
    {
      "sizes": "192x192",
      "type": "image/png",
      "src": "https://cdn.glitch.com/e0de11d2-e441-4918-b281-cf84cc97401d%2FCS1_Space_192.png?v=1574405959516"
    },
    {
      "sizes": "512x512",
      "type": "image/png",
      "src": "https://cdn.glitch.com/e0de11d2-e441-4918-b281-cf84cc97401d%2FCS1_Space_512.png?v=1574405960751"
    }
  ],
  "display": "fullscreen",
  "orientation":"landscape",
  "background_color": "white",
  "theme_color": "maroon",
  "start_url": "/index.html"
}

```