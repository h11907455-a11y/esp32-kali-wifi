# ESP32 — Kali Linux private wifi

Ye flash file tumhare ESP32 ko ghar ke Wi-Fi se jodti hai, aur board apna
alag Wi-Fi deta hai:

- **Wi-Fi naam:** Kali Linux private wifi
- **Password:** kali@321

> **Password wali zaroori baat:** tumne `kali@32` bola tha, lekin wo sirf
> 7 akshar hai. Wi-Fi (WPA2) password kam se kam **8 akshar** ka hona
> chahiye — 7 akshar wala password ESP32 seedha mana kar deta hai aur
> Wi-Fi start hi nahi hota. Isliye ek ank jodkar **kali@321** rakha hai.
> Agar koi aur 8+ akshar wala password chahiye to bata do, nayi file bana dunga.

Ghar ke Wi-Fi ka naam/password is file me **nahi** dala gaya hai — wo tum
khud setup page par daloge, board apni memory (NVS) me yaad kar lega.

## Flash kaise karein

File: `kali-wifi-merged.bin` (poori merged file, offset 0 par lagti hai)

**Raasta 1 — ESP Web Flasher (browser se, sabse asaan):**
1. Board ko USB cable se laptop se jodo.
2. Chrome/Edge me https://esp.huhn.me/ kholo (ya koi bhi ESP Web Flasher).
3. Connect dabao, apna COM port chuno (pehle COM5 tha, number badal sakta hai).
4. File `kali-wifi-merged.bin` chuno, address/offset **0** rakho.
5. Program/Flash dabao. Agar atke to board ka **BOOT** button dabakar rakho,
   flash shuru hote hi chhod do.
6. Ho jaye to cable nikaal kar phir lagao (ya EN/reset button dabao).

**Raasta 2 — esptool (command se):**
```
esptool.py --chip esp32 --port COM5 write_flash 0x0 kali-wifi-merged.bin
```
COM5 ki jagah apna port number dalo.

## Setup (pehli baar)

1. Phone ke Wi-Fi me **Kali Linux private wifi** chuno, password **kali@321** dalo.
2. Sign-in/setup page khulega. Agar na khule to browser me `http://192.168.4.1` kholo.
3. Setup page par **ghar ke Wi-Fi ka naam aur password** dalo, Save Karo dabao.
   - Sirf **2.4 GHz** wala Wi-Fi chalega, 5 GHz wala nahi.
4. Board restart hoga. 10 second baad phone ko phir
   **Kali Linux private wifi** (password kali@321) se jodo.
5. Ab internet ghar ke connection se milega. Koi bhi site/app kholkar test karo.

## Auto-connect (khud judna)

Do jagah auto-connect hota hai:

**1. Phone ka auto-connect (Android setting hai, board ke code se nahi banta):**
1. Phone me Settings → Wi-Fi kholo.
2. **Kali Linux private wifi** par tap karo (ya uske saamne wale gear icon par).
3. **Auto-connect** wala switch ON kar do.
Ab jab bhi board paas hoga, phone khud is Wi-Fi se jud jayega, password
dobara nahi dalna padega. Dhyaan rahe: phone kabhi-kabhi zyada tez wale
ghar ke Wi-Fi ko pehle chun leta hai — ye phone ka apna faisla hai.

**2. Board ka auto-reconnect (code me laga hai):**
- Setup ek baar karne ke baad board ghar ka Wi-Fi yaad kar leta hai.
  Board restart ho, bijli jaye-aaye, ya router restart ho — board khud
  saved Wi-Fi se dobara jud jata hai, setup dobara nahi karna padta.
- Ghar ka Wi-Fi gir jaye to board 5, 10, 20, phir har 30 second me
  dobara judne ki koshish karta rehta hai, jab tak jud na jaye.
- Is pure time **Kali Linux private wifi chalu rehta hai** — phone board
  se juda rehta hai, sirf internet rukta hai. Ghar ka Wi-Fi wapas aate
  hi internet khud chalu ho jata hai.

## Dhyaan rahe

- ESP32 sirf 2.4 GHz par chalta hai.
- Speed router se kam hogi (board chhota hai, ek hi radio dono kaam karta hai).
- Ek saath zyada se zyada **4 device** jud sakte hain.
- Wi-Fi badalna ho to `http://192.168.4.1/setup` kholo.
- Saved ghar wala Wi-Fi bhulana ho to `http://192.168.4.1/reset` kholo.
- Board ko router ke paas rakho, deewar zyada ho to speed giregi.
- Loose-wire wali 18650 battery seedha board se mat jodo — pehle TP4056 +
  holder + 5V boost, phir VIN/GND.

## File ki pehchan

- `kali-wifi-merged.bin` — 4,194,304 bytes (4 MB merged)
- Version: **1.1.0** (27 Dec 2026, internet bug fix)
- MD5: `b82a19f467eea9598a65dc18ff2584a6`
- Sketch: `sketch/KaliWifi/KaliWifi.ino`
- Compile verified hai; asli board par test tumhare flash ke baad hoga.

## v1.1.0 me kya theek hua

Pehli file (1.0.0) me board ghar ke Wi-Fi se jud jata tha aur page
"Internet chalu hai" bolta tha, lekin phone "tap to sign in" par atka
rehta tha aur internet nahi chalta tha. Wajah: board phone ke
internet-check wale sawal ko bhi apne page par bhej raha tha, isliye
phone ko lagta tha internet hai hi nahi.

1.1.0 me:
- Ghar ka Wi-Fi judte hi board ka sign-in wala jaal poora band ho jata
  hai, phone ko seedha asli internet milta hai.
- Phone ko DNS seedha 8.8.8.8 milta hai, board beech me nahi aata.
- Board pehle ghar ke Wi-Fi se judta hai, phir apna Wi-Fi router wale
  channel par chalu karta hai (dono ek hi channel par rehne chahiye).
- Ghar ka Wi-Fi gir jaye to 20 second baad setup page wapas aa jata
  hai, aur judte hi internet mode khud chalu ho jata hai.
- Flash ke baad phone me Kali Wi-Fi ko ek baar "Forget" karke phir
  jodo, taaki purani setting saaf ho jaye.
