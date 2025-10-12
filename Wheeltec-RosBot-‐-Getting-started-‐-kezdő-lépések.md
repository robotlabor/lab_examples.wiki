# Turning on the robot

1. Press the main power button on the robot platform. 
2. Turn to your laptop. After a couple of minutes, a WiFi network with a unique SSID should appear following this format: 192.168.0.nnn, where nnn depends on the number of your robot. 
3. Open a terminal on your laptop. Connect to your robot using ssh with the following terminal command: 
```
ssh wheeltec@192.168.0.nnn
```
Example, if the robot platform's unique ID is 101:
```
ssh wheeltec@192.168.0.101
```

# Connecting to the Internet

While working with the robot platform, Internet connection might be necessary (VS Code server, GitHub, etc.).

### Option 1. (Preferred)
1. After a successful ssh connection, open NetworkManager text-based user interface by typing:
```
sudo nmtui
```
2. Choose `Activate a connection`and follow the steps.

### Option 2. Connect an Ethernet cable to the Ethernet port located on the robot platform's on-board SBC computer. 

# Default settings

|Property | default |
|---|---|
|`user@hostname` | `wheeltec@roboworks` <br />`wheeltec@192.168.0.1##` |
|SSID | `wheeltec_robo_##` |
|Password | `dongguan` |

# Battery status

|status | volt |
|---|---|
|🟢 | 21.0 `V`- 25.0`V` |
|🟡 | 20.0`V`- 21.0`V` |
|🔴 | < 20.0 `V` |


# A robot bekapcsolása

1. Nyomd meg a robotplatform fő bekapcsológombját.  
2. Néhány perc elteltével meg kell jelennie egy WiFi hálózatnak a laptopodon, amelynek egyedi SSID-je a következő formát követi: `192.168.0.nnn`, ahol `nnn` a robot sorszámától függ.  
3. Nyiss egy terminált a laptopodon, majd csatlakozz a robothoz az alábbi parancs segítségével:  
```
ssh wheeltec@192.168.0.nnn
```
Példa: ha a robotplatform egyedi azonosítója `101`, akkor:  
```
ssh wheeltec@192.168.0.101
```


# Csatlakozás az internethez

A robotplatform használata közben előfordulhat, hogy szükség van internetkapcsolatra (pl. VS Code szerver, GitHub stb.).

### 1. lehetőség (ajánlott)

1. A sikeres SSH kapcsolat után indítsd el a NetworkManager szöveges felületét az alábbi paranccsal:  
```
sudo nmtui
```
2. Válaszd ki az `Activate a connection` menüpontot, majd kövesd a lépéseket.

### 2. lehetőség

Csatlakoztass egy Ethernet-kábelt a robotplatform fedélzeti SBC számítógépének Ethernet portjához.  

# Alapértelmezett beállítások

| Tulajdonság | Alapértelmezett |
|---|---|
| `user@hostname` | `wheeltec@roboworks` <br />`wheeltec@192.168.0.1##` |
| SSID | `wheeltec_robo_##` |
| Jelszó | `dongguan` |

# Akkumulátor állapota

| Állapot | Feszültség |
|---|---|
| 🟢 | 21.0 V – 25.0 V |
| 🟡 | 20.0 V – 21.0 V |
| 🔴 | < 20.0 V |


