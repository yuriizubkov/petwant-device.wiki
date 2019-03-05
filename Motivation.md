# Vulnerabilities
Original IP Camera module has a bunch of known vulnurabilities. [You can read great article about that here](https://pierrekim.github.io/blog/2017-03-08-camera-goahead-0day.html). Based on the same chip with the same Firmware.

Found hardcoded accounts:

System account *etc/shadow* <br/>
root:FCb/N1tGGXtP6:10957:0:99999:7:::<br/>
**root 059AnkJ** - so you can SSH into this thing.

App accounts *usr/ipcam/bak/login.cgi* <br/>
var loginuser="admin"; <br/>
var loginpass="MTIzNDU2"; (123456)

*get_params.cgi* <br/>
var user1_name="admin"; <br/>
var user1_pwd="jgmgqb0lXu"; <br/>
var user2_name="operate"; <br/>
var user2_pwd="p8e6t1s3"; <br/>
var user3_name="visit"; <br/>
var user3_pwd="p8e6t1s3"; <br/>
var dns="user.jiake.info"; <br/>
var dns_port=80; <br/>
var dnsuser="F162997"; <br/>
var dnspass="35944532"; <br/>

By the way, Android app has a check if your phone is rooted or not, ask yourself for what reason?? ;) Almost all code is obfuscated.

# Lack of functionality

- "Cloud" is just a PHP script on some server. So i don't know how long it will stay online.

- You don't have access to any functions of your device without that "cloud", or even from LAN when internet is disconnected.

- Device can't record videos automatically when scheduled feeding started. You can only watch your cat in real time. It is not very convinient when you on vacation for example and just want to know whether your cat ate or not.

# Parts needed

That said is enough for me to decide to throw out original camera module and replace it with Raspberry Pi Zero W and my own server software.

What you need to buy:<br/>
- Raspberry Pi Zero W [Banggood link](https://www.banggood.com/Raspberry-Pi-Zero-W-1GHz-Single-Core-CPU-512MB-RAM-Support-Bluetooth-and-Wireless-LAN-p-1204454.html?cur_warehouse=CN)
- Camera module for Raspberry Pi [Banggood link](https://www.banggood.com/5-MP-Wide-Angle-Fisheye-Lens-Night-Vision-Camera-2PCS-IR-Sensor-LED-Light-For-Raspberry-Pi-23-p-1293694.html?cur_warehouse=CN) (or similar without IR LEDs)
- Longer ribbon cable for the camera [Banggood link](https://www.banggood.com/Camera-Ribbon-FFC-Cable-Connection-Wire-for-Raspberry-Pi-Zero-V1_3-p-1158026.html?cur_warehouse=CN)
- DS3231 real time clock module for Rpi [Banggood link](https://www.banggood.com/DS3231-Clock-Module-3_3V-5V-High-Accuracy-For-Raspberry-Pi-p-938038.html?cur_warehouse=CN)
- USB Sound card for Rpi [Banggood link](https://www.banggood.com/USB2_0-5_1-Channel-External-Audio-Sound-Card-Mic-Record-Speaker-Audio-Adapter-Headphone-Jack-p-1119007.html?ID=224&cur_warehouse=CN)
- 8002 mono sound amplifier (same as on original camera board) [Aliexpress link](https://www.aliexpress.com/item/10pcs-lot-3V-5V-Supply-Voltage-3W-Audio-Player-Power-Amplifier-Module-Board-PCB-mono-Mini/32750718067.html)

# Goals
- Reverse engineering of UART protocol of the ZEN3309A microcontroller to be able to control device from the Rpi :white_check_mark:
- [WebRTC](https://webrtc.org/) support (p2p 2-way video and audio) (in progress)
- [Progressive web app](https://developers.google.com/web/progressive-web-apps/) on Vue.js (in progress)