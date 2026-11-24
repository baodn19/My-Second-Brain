---
excalidraw-plugin: parsed
tags:
  - excalidraw
  - "#Project"
categories:
  - "[[Projects]]"
year:
status:
  - ongoing
---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Trials & Errors
| Problems                                                                                                                                                                                                                                                                                                                                                                                                                              | Solution                                                                           | Take-away                                                                                                                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| I was tasked to build a camera system to capture image data to train a vision model detecting early detection of strawberry crown rot. I had no experience in DIY so I relied entirely on Claude to design the system for me. It over-engineered the system based on my constraints, so I ordered many things that aren't used and are hard to assemble (metal struts, rebar, guy lines, etc). Now, we have to return so many things. | Jacob proposed by using PVC which worked and is easier to put together and handle. | For physical systems, especially if under time constraints, start with simple materials like PVC and woods that are easy to cut or assemble. If not good enough, swap out for more high-quality and durable materials and assembly. |
|                                                                                                                                                                                                                                                                                                                                                                                                                                       |                                                                                    |                                                                                                                                                                                                                                     |


# Excalidraw Data

## Text Elements
Contribution ^KXSUf78F

- Real-time edge-cloud disease detection system
- Real field conditions ^Pkqreb3B

Disease: ^hqCfmCPI

Botrytis and anthracnose/ Classify 3 different fungal diseases that cause crown rot ^yxa7Iumd

Research Questions ^QAJlpX3j

Meeting Notes 10/26 ^uHALpz56

- Politics in strawberry retail: During times with many strawberries, retailers use disease as an excuse to reject orders => Farmers pay to destroy/ ship back.
- Around 21.07: What does "treating" mean? (treatment is field-wide)
- Ask Katrina to change the scope to pivot to crown rot & provide preliminary data
- Other modalities for early detection
- Tractors doing farm spray can affect the camera rig
- A camera to cover 4 plants ^CHo6WoHK

- Symptoms start at the bottom of plant due to trapped moisture
- Anthracnose: start on fruit's surface, discoloration of the flower,
spores spread via rain dropping on a colony 
- Disease develop faster => Autonomous onboard removal? ^tjpHL4uy

- Can you use a mobile device to disrupt the condition to prevent the disease from developing? ^s9AfS3gS

At least once, ideally twice weekly ^24uPEvBQ

* Capture from 30 min before sunrise to sunset, scheduled by sunrise and sunset times; sleep between captures and at night. Sensors log 24/7.
* Every 15 min, as a 3–5 frame burst; every 5 min in the afternoon and dawn windows if power allows.
* Sensors per system: thermal, RGB, near-infrared camera with a reference panel in view, shaded air temperature and humidity sensor, soil moisture and soil temperature sensor near the crowns.
* 1–2 plants per camera; at least 3 cameras per treatment group, spread across rows.
* Weather-resistant, including dew and condensation control for the lenses and thermal window.
* Clear of tractor spraying; first confirm whether the trial plots get sprayed at all. (Spray on Friday)
* Data stored locally, sized for the full visit interval plus margin.
* Self-powered for the visit interval plus at least 3–4 sunless days.
* Real-time clock, resynced at each visit.
* No manual photos; symptom onset labeled from the time-lapse, plus crown confirmation by culture or PCR at the end.
* Budget: 2k ^3vHo5HNG

Measurements:
- Thermal imaging: Vascular and crown diseases block water flow, which raises leaf temperature before visible symptoms (air temp & humidity readings) ^wwrujoAq

How do I prepare a matrix for CNN training for thermal image? ^4PoMTqjm

Camera System Constraints ^MxriWCbX

Goal: ^O3Yjdr4O

image a single Colletotrichum crown rot species before and after inoculation, as preliminary data ^Z0CTyqdv

Experiment Design ^YQk5J1IM

Cut each crown at the end of the trial and confirm infection by culture or PCR ^Tujj92ho

Pathologists can scroll back through that camera’s time-lapse and mark the first day symptoms were visible ^mOZamSmR

- Scoring each plant on a simple 0–5 wilting scale by staff at GCREC
- Resync real-time clock module regularly ^BDz0JJkl

BOM ^XzfGQHyy

Not plausible
* Daily LoRa status message (battery, storage, frame count, lens sharpness score), or cellular if a thumbnail is needed. ^wbT2AtMH

Faculty ^dRf25Z5c

- Dr. Daeun (Dana) Choi
- Dr. Natalia Peres
- Dr. Nathan Boyd ^7iHcOkpA

Timestamps: with no internet the Pi can’t sync its clock. The CR2032 battery in the RTC holder keeps the clock running. Let the Pi name each file by its own time rather than trusting the camera’s clock. ^XYWenx3k

Questions to ask Xiaomin ^JOFPI7VU

- Is 4 plants a good enough statistical sample? ^PIE3oOCS

split training and test sets by plant, not by image ^O6RkXWwZ

Check & Refocus camera  ^5yRpJdAy

Create a hotspot on the Pi with NetworkManager (nmcli device wifi hotspot ssid <name> password <pw>). The Pi is usually reachable at 10.42.0.1 once your phone connects. ^cXwd02rh

Test the full loop on the bench: capture, view, adjust. ^SfMepaKM

After the field check, turn the hotspot off (for example with nmcli radio wifi off) so it doesn’t draw power or leave an open network all season. Confirm it stays off after a reboot. ^5DhucJ9H

For a quick look, capture a reduced-size frame, which transfers fast, for example rpicam-still -o check.jpg --width 2312 --height 1736. Use the full 9152 × 6944 only for the final focus check. ^UjD1BE4p

Set focus to the crown distance with --lens-position, which is in dioptres (1 ÷ distance in metres). That’s about 0.79 at 1.27 m or about 0.89 at 1.12 m. ^D6EFtIbn

To view the frame on your phone, run python3 -m http.server 8000 in the folder with the images, then open http://10.42.0.1:8000 in the phone’s browser. ^kRJJHUTb

For a live view while you aim, rpicam-vid -t 0 --inline --listen -o tcp://0.0.0.0:8888 --width 1280 --height 960 can be opened in VLC on a laptop. The exact flags depend on Arducam’s driver fork, so confirm them on the bench. ^h8EHLKES

Set up viewing in the lab first ^TaD49cmy

Taking and viewing the check frames ^WDWqzfjM

Build Guide ^U3fGxRam

WAKE_ON_GPIO=0 ^sfcdryjU

-E ^lZpIP1DU

-E ^6EfMBJs8

WAKE_ON_GPIO=0 ^elMWsqdK

For on purpose update, run: sudo apt-mark unhold <names> ^dmeugija

$ sudo apt update && sudo apt full-upgrade
$ sudo reboot ^MaXFVr7Y

Install driver: https://docs.arducam.com/Raspberry-Pi-Camera/Native-camera/64MP-Hawkeye/#afmanual-focus-function ^alRfyZZi

1 ^KtXu6xOE

Fish eye distortion results in higher mm/px near
the edge; roughly double the center => Plants at
edge has lower-resolution & checkerboard to 
straighten the image ^GkF9ukKM

Fish-eye camera ^1Mk1rcsx

Data Backup Routine ^Tq0f8V9Z

- How does the enclosure has to change so I can backup data to 
my laptop via ethernet? ^qoVDQXXj

- We'd need button and external ledDoes ^5BQ00k1t

Train & Test ^Z8mawgmP

- Split train and test by plant, not by frame. ^xHzrNZ2h

Next Iteration ^DiesH9QN

Dataset Design ^mXWb8dqb

1. Group frames into levels: station (healthy/inoculated) → deployment (between weekly removals) → day → frame.
2. Split train & test by plant/ deployment
3. cam0 at t pairs with cam1 at t+30 s, and the pair is dropped if either frame is missing
4. Keep meta.jsonl as raw log and build curated manifest
5. Notate the North direction 
6. Report timing & quality statistics:
- capture latency
- missed frames by reason
- spread of shutter and gain
- frames per day, broken down by sun elevation (dawn, dusk, midday)
- days lost to power cuts or a lost clock
7. A sensor table (uScenes Table II)
8. Coordinate conventions
- image rotation/flip
- which image edge is the bed start or north
- cam0 ↔ cam1 overlap
- how pixels map to plant IDs (a per-deployment plant-position map) ^hmJHIGVH

FAWN is the Florida Automated Weather Network, a set of weather stations across the state run by UF/IFAS. Each station records a reading every 15 minutes:
- air temperature at several heights (60 cm, 2 m, 10 m)
- soil temperature
- relative humidity and dew point
- rainfall
- wind speed and direction
- solar radiation

The data is free to download from the FAWN website. I believe the Balm station is at GCREC, but check that it's close to your bed.

For your dataset it gives you weather covariates per frame. C. gloeosporioides favours warm, humid weather, so temperature and humidity help explain when symptoms appear. Rain and solar radiation help explain what a frame looks like (wet foliage, harsh sun). Weather comes every 15 minutes and you have a frame every minute. So each frame takes the nearest weather reading, and the gap can be at most ±7.5 minutes (half the 15-minute interval). That is the same rule uScenes uses for its camera–sonar matching.

Spreading labels between ratings

Disease ratings are weekly and frames come every minute. Most frames are taken between two ratings and have no rating of their own, so you need a written rule for what label they get.

Example: plant P3, rated on a 0–5 scale:

┌───────┬────────┐
│ Date  │ Rating │
├───────┼────────┤
│ Dec 1 │ 0      │
├───────┼────────┤
│ Dec 8 │ 2      │
└───────┴────────┘

Symptoms sDec 1 andDec 8, but you don't know when. A frame from Dec 4 could be labelled in several ways:

Rule: Near
Dec 4 frame gets: 0 (Dec 1 is closer)
Problem: Sint, Dec
  4–5, a date with no meaning
───────────
Rule: Last rating carried forward
Dec 4 fram
Problem: Labels early-symptom frames as healthy,
  and those are exactly the frames early detection

  is about
────────────────────────────────────────
Rule: Next rating carried backward
Dec 4 frame gets: 2
Problem: Ltoms as
  diseased
───────────
Rule: Linear interpolation
Dec 4 fram
Problem: Assumes steady progression. Crown rot can
  collapseftendoesn't
   progress steadily

None of thsecond half of the advice matters: flag the frames whose
label is a each frame a label_source:
- rated: fhis is aconfident label.
- between_s agree(e.g. 0 and 0). Also confident, because there was no change to miss.
- between_ngs differ(0 → 2). The label is uncertain. Keep these frames out of the test set, and either leave
  them out with lower weight.

Store prevdate oneach frame too, so the rule can be changed later without rebuilding the dataset.                   
A rule that suits early detection: label backwards from onset. Once the season is over, define onset for each plant as the first rating above 0. Then label every frame by days to onset (−10, −5, −1,  0, +3…). Tes intoexactly what you want: pictures of plants 3, 5 or 10 days bes. Onset is only known to within one rating interval, so    ting twives thatuncertainty. Agree that with the pathologist before symptoms start in late December.         
Handoff edit
                                                made twohandoffs/Autonomous_Data_Collecting.md:
- Line 23 (Computer): removed "clear lid facing down". Iut throughthe lid. The Pi is still described as inside the sealed IP67 box.                                - Line 24 ra is notin any enclosure: it sits outside the Pi's box, in open air, with no window in front of the       lens.
- Line 95 (Heat): now says the Pi is in a sealed box in sun and the camera is in open air, also    in sun.

This changes two things from my earlier answer:
- Drop "calibrate through the lid". With no window in front of the lens, a normal lens calibration is enough.
- An open lens brings new image problems: dew,      rain drocts and sun flare. Dew matters most, because your capture window starts at sunrise − 60 min, exactly when   dew formty flag tothe dataset (e.g. clean / dew / droplets / flare), and wipe the lens at every visit and      reinstal

The design spec (docs/superpowers/specs/2026-11-04-crowncam-nly thePi's box, not the camera's position, so I left it unchanged. open-lensproblems added to the handoff's open items. ^AXIrwUV3

- How does weather covarieties help with vision model
training? How does pairing frames with weather and manual disease score help with model training? ^tkEpHDnF

%%
## Drawing
```compressed-json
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

uInkAFV3/I6s6AsmNqMkuOnMkzQpgsqFHCBpdAgCw118FIglws4CTmul7UFdEUn33B259srb7P3Bx66jWhbOPU0qWuysnWuz812u1UkqXR11qZclH+CSlFuukdW3qrAReuit4+u00lQW1lGWkuC3Wk4N08A1D1ZW8N3Co0FSHu8VGxu6VEOkWVFKAoi2KolN1kWzC3puiMn8GLN06o+i1vCnICFuywGsW/iRpkrJUVuy1FVum1HhW8227I+t1iwv

R0ckfaVuo0S2tu0IESWiIFSWrt1QI3t3NkxS3Iy2SWqWgy0aK1BYykLS3Cgqd2549NGGWv/HGWgD2usqEXuKyy1rumy09AqtEdgGtGbkoYHZu7gUTk1y3aAqYExk49CRWs91ncPkWXuodH2M7YG3B+90RWk90vk593q6193wgd937eH8lJW790pWoCltBgD17o8CmyU0kTge2CmFWgT3FWmD3c4mEEoUzBh8yjCmoet9HYUrEGYevClNWwkEtWta

WpSoSj/SsDHEe/ACkenq20UwBZUe9kFMUuj0jWhj0+Spj2TW6YPTW/Wk8yjj0vMdSniU/95dkXj1MC6jFrWv1FCera3JKhEBie3957WyT0HWvjHaUk628kPSnnWpT1r8FT3GU9T0W1WTFaepvU6el602U960qYAz2aY+5i/WxMGmegzHmeiKneU6z2Vg2z2Zg9zGZgwKmOe7sHw2lz2I2uzHI2jz3Tg5z0+ezMF+e3MEBexKkoOZKnLa9KmySwm3

xYnKnXg6L35U8m2FU9LHAqkqlJe26XlUr0km8xm11e2qmlY7L1PW9m3VY1qlc2qmqIQyO1NY9CG9U7CEi2zrGDU7rHVekalS2gbGCyqalO2malPYpW1tejb2fYtW2LYjW3rSHr07U9bHHY/r1UynfFyykb3wOlPV5kib1qQ/b2ze26nzex6mXh+W2l0122te920X69b1Fetbw+2wGl/Y/211gw71O8Y717BsO0wRiO0q2i70I04mkI4wmnyjBO2o

4+73o4x72Y41O1iCHHFvenKHERs3y52knFk0372CUf71Hk6mlA+umnyBsH3DenEg12tml72rqGf28fk243mmt24aGtIEXHjQyETE+m3E0+mXHY+6GBzMuWkE+3aHU0Yn1nanXHz2rSmU+5e3U+1e20+o2n0+xn3m0ln172rR1/Qng3H2517O04DF0a/n16xQX2MAYX11NIPF4kcX1h4hKkR4kOnv2mPFy+r+0R0rHVK+zD1au+OlBUROnAO9Lmp0

/pHX+iAX6+kvHL8WB1rUviWm+3ukoOr4VN0yWFV0230B6w+m4O/6CN07vEt0plyu+9ulkO3WEUO7302ZX31WwWh2FCeh1B+swMj0h2Fh+12ER+9fEz0rZ4jM3h2hw/h2J+4/FCO0/EiOtP2B+vemSO7P0xS2R1P4zimF+ofHKO0v2qO2qjqO10WWR6v2v0vR11+j+mcitrXGm5v2mmixg9ait7t+6x1swtAk8knv3ve/v3swhBnoFY10j+tBleO3

AA+OmglYMnBmgB4+Fz+whmhOxf23wiomROyhnPwgQm0M4Qk7+tzlpOkDAH+mQmcMldAQIywnwBi/1qE4p0uaj6OlOh/1+JJ/3GE1/34Iup0WE0/3thL5moB5xntO+gNOIrp1MB9mF9O3BkDOzhHDOyAOjOgREwBq9JwBzWDvg0hHuM5AMC8Jxn2E9ANuM2Z1YBwJXTnBLUGizKMFEogNBM0gPiwcgP/RnRV060nVuc+omkx5onkx1JkeI1gPPO43

y8KhGXvOvJlfOvgPG+MYkPQmJGtvAF36uoF0ma+YlguyQPLE6F2yB2F35IzYlKBpF0qB6cQ9MjQNJRrQMDMuJq6B7h1+Wm4njMwwMkuksWCal4lUu4ZE0usZGhMFZm/E2wMW+ewPKkEEnsu1ZH7M1wO9glXVWA/i38ui5k+Bk5E3M/wPE8e5lCu65FSu/Ekyu8IPEkqIOfImIP0peIOZgWkmAogy1240FFpB7IAZB4hhZBgJicko135B013wsooM

/LKqr5mtFmXsnGZ07UFZRWcACMwEEAf0bkA2QbgC+QaADGNdDZ14eYAMAaiSEnXjb1+MWZFACwgiAPRAai+mzV3Ec0jAXeOIkRaAHxjeNb/Cc23OU+P7xheAdAZDk9EW+PnxheDcgXEpkCSgjcgGDkq7ONzPxnIAHxr+MQeRj5gQYzSrwE+N8fO+OZAQBMIgYxQIzDkA6jYCUlWfRB/xqsqvxo/7rlFBMHxhE5rtHeMQJl+OZAZUamHXBN7x/BP6

AbFBikzBP3xm25SIShOZAbSBP3YhNnx/+NoJy+hFbXLYXMZYi0J/QB9gQrY5bMKT5bQGB8J8BMkJ5hOZANhPTIaGwaIYRNMJ1BOZALGUIACE4Kge5BRgQez4AB1TZgD0xYrSqCNzZyLl5aRCqJ5RbRERrg0IH0zwwbbTFDVeNGAKmIUqWGZD0KUWmjUUx3yclhcJhE7StTc36qTdokADDrm2LxODAeXAKWTxPEAfUH/QHhO0ZcsyBJlvA+EGdBgJ

iQB/8QkBKVHmCyKBVGJJwVjLfMoCcQL1xMgSoBxJ3AAOkQCxKA7wxCnCkipJypyuxCXTUgdGpwARULEgAJyRgDIANIaBPhzQmYuyS+NSJm9gXgTcAbIZ1BOqdCBwgGADYEI6CHQHpPvxgZOtJ0GDYssWKVJ6pNVizhN4JiBDmIaGaqjG1S4hTiDegGqjzxupOSEQJTnml65zpfxOtdSMDbpHx7twS8AYzA5P1gGuxMAOIJZAY5NlAS5OkAUJPbJi

GbOJuwAwUXIB1ASQhwAYJMIAR5NLcINQggZGiMAdGoogDZMUzMICvR6+7/wYHIGAR3Q8cSvLK3IJAGAQATOWfqIfMaCCAphADApy0whXMoAawWjJPgIYBoEN0D/J2tjpbdDCgzJnkFIDABbJv5OrxieAoEEgCmAj5OCCsgi/JmGA+WYzSYAZFPPrb5OVAbcKD3A/CsE5sDA+30BsQSpxeEZlaGXaeJpmTyBAAA==
```
%%