---
title: "Part 5: Camera-Free Occupancy — Into Grafana and BACnet, Then Back Up the Pole"
date: 2026-12-31T10:00:00+10:00
draft: false
slug: camera-free-occupancy-part-5-into-the-building-and-back-up-the-pole
cover:
  image: /img/camera-free-occupancy-part-5-gateway.jpg
  alt: "The BACnet gateway: a NUCLEO-F446 with a W5500 Ethernet module and an SHT3x sensor on a proto shield, its small OLED reading COWORKOS_GW, 10.10.10.200, Occ: PRESENT 100%, updated 0s ago"
  caption: "The building end: the F446 BACnet gateway, showing the occupancy it was just sent. Updated 0 s ago."
tags:
  [
    "Edge AI",
    "Embedded Rust",
    "Embassy",
    "STM32U585",
    "BACnet",
    "Modbus",
    "MQTT",
    "Grafana",
    "VL53L5CX",
    "AMG8833",
  ]
categories: ["Edge AI", "Tech"]
---

## Where Part 4 Left Off

[Part 4](/posts/2026/december/camera-free-occupancy-part-4-one-bump-and-a-redo/) ended with a pass. After one bump, a re-recorded dataset and a retrained model, the sensor on the pole called my desk `empty`, `seated` or `present` correctly through a scripted run of walking in, sitting, leaning, standing and walking past. The decision lived on a small screen facing the door.

A screen is not where a building looks. Gate 5 was about getting the decision off the screen and into the places that use it: a time-series database, a dashboard, and BACnet, the protocol building management systems actually speak.

This post covers two things. The first is that integration, which went mostly to plan in a day. The second is what happened when I came back to the rig after three weeks away, which did not.

Most project posts only show the parts that worked. No project goes to plan, and the parts that didn't are usually where the useful lessons are, so this one has both.

### The Short Version

**What worked:**

- **Gate 5 passed the day it started**, 18 days ahead of the estimate. The occupancy decision now reaches Grafana and a BACnet device on the network.
- **4 hours 39 minutes with no gaps.** 16,942 data points, BACnet data never older than 1 second.
- **An unplug test caught a dashboard that lied** before anyone else could see it.
- **The validation run (Gate 7) started on 31 December**, with the sensor back within a degree of its reference pose.

**What didn't:**

- **The sensor head had moved** while I was away, enough to fail the empty-room check by a factor of two.
- **An hour fighting a camera ball head** to get two angles back.
- **The thermal sensor dropped off the bus**, and came back on its own, which means it isn't fixed.
- **A USB hub kept disconnecting the board** in the middle of all this.

---

## Keeping Gate 5 Thin

I wrote the rule down before starting: occupancy shows up in Grafana with sensible timestamps and no gaps, and something on the network serves it over Modbus TCP and BACnet/IP. Nothing more.

The first decision was where BACnet lives. The STM32U585 board has no Ethernet. It has Wi-Fi, through a module that needs ST's C driver, and I didn't want a Wi-Fi stack and a BACnet stack inside the firmware I'm about to rewrite in C on FreeRTOS for comparison. The smaller that firmware stays, the fairer that comparison is.

I already had a BACnet gateway: an STM32F446RE with a W5500 Ethernet chip from my [BACnet gateway project](https://github.com/mapfumo/bacnet-gateway) ([the post](/posts/2026/february/building-a-multi-protocol-industrial-iot-gateway-lorawan-modbus-tcp-and-bacnet-ip/)), serving Modbus TCP and BACnet/IP on the lab's OT subnet. So the U585 stays a sensor, and the F446 becomes the building-facing end:

```
U585 (sensors + model) ──USB serial──► PC: serial → MQTT
                                          │
                              RAK gateway's MQTT broker
                                          │
                                 PC: bridge (container)
                                   ├─► InfluxDB → Grafana
                                   └─► Modbus TCP writes → F446 + W5500
                                                           ├─ Modbus TCP :502
                                                           └─ BACnet/IP :47808
```

Every hop reuses something that already worked.

### Hop 1: One JSON Line on the USB Cable

The U585 already prints a lot of debug output. I added one more thing: on every debounced state change, and once a second as a heartbeat, a JSON line on the ST-LINK's virtual serial port.

```json
{"frame":1234,"uptime_ms":248110,"state":"seated","state_id":1,"occupied":true,"confidence":0.973,"changed":false}
```

The heartbeat is cheap over USB, and it shows confidence dropping before the debouncer catches up, which is worth seeing on a graph. A small Python script reads the serial port and publishes each line to MQTT. It runs as a systemd user service, so it starts at boot. It publishes the same topic and payload the board would send itself over Wi-Fi, so moving hop 1 to Wi-Fi later changes nothing downstream.

### Hop 2: The Broker and the Bridge

The MQTT broker is the one built into my RAK LoRaWAN gateway, which was already on the network and takes anonymous publish and subscribe. That's fine for a lab, and worth one line in a write-up rather than a pretence that it's secure.

A second script, in a container, subscribes and writes every message to InfluxDB. This project gets its own InfluxDB and Grafana rather than sharing my other monitoring stack, on ports 8087 and 3002 because 3000 and 3001 were already taken. One small trap: the broker keeps a retained copy of the last message, and on restart the bridge would happily write that stale reading as if it had just arrived. It skips the retained copy now.

### Hop 3: The BACnet Gateway

The F446 firmware is a copy of the BACnet gateway with writable Modbus registers added for occupancy: occupied, state, and confidence ×1000. The bridge writes them, and the F446 exposes them as BACnet objects on device 1200, "CoworkOS-Occupancy-01". Binary Input 0 is occupied, Analog Input 0 is the state, Analog Value 0 is the confidence. The room temperature and humidity sensor stays on it too, because a hot room is this model's known weak spot.

The gateway has a small OLED, so the result is visible at the building end too, not just on the sensor:

![The gateway OLED reading Occ: EMPTY 51%, updated 0s ago](/img/camera-free-occupancy-part-5-gateway-empty.jpg)

![The same OLED a few seconds later reading Occ: PRESENT 48%, updated 0s ago](/img/camera-free-occupancy-part-5-gateway-present.jpg)

These two were taken seconds apart while I walked around the room with a phone. The low confidence numbers are honest: the heartbeat reports the model's confidence in the state currently shown, and that number falls just before the debouncer switches to the next state. Both photos caught that in-between moment. At the moments the state actually changed, the bridge log shows 89% to 100%.

Two things cost time:

- **The F446 wouldn't flash.** It took a full chip erase with the probe connecting under reset before it would take new firmware. I'd hit the same thing on this board months ago and written it down, which is the only reason it took minutes rather than an evening.
- **It has exactly one Modbus TCP socket**, and it only starts listening again on its next 100 ms pass. A bridge that connects for every write would fail every other write. The bridge keeps one connection open.

The bridge also reads the gateway back every 10 seconds: temperature, humidity, and a register holding the seconds since the last occupancy write. That last one matters. It means the dashboard shows what a BACnet client would actually see, not what the bridge thinks it sent.

---

## The Dashboard Lied

With everything green, I did the test I should always do: I unplugged the U585.

The dashboard kept showing **PRESENT** and **ONLINE**. Forever.

Two bugs, both mine. The "online" status described the serial script, not the board. The script was still running happily, connected to a port with nothing on it. And the "now" tile showed the last state it had ever received, however old.

The fix: the status goes offline when the serial port disappears or goes silent for 5 seconds. The "now" tile shows a state only while the source is online and the reading is under 30 seconds old, and says **NO DATA** otherwise. The state timeline leaves gaps blank instead of stretching the last colour across them. Re-tested: unplugged, it said NO DATA and OFFLINE. Plugged back in, it went to SEATED by itself.

If I hadn't pulled the cable, I'd have shipped a dashboard that reports a desk as occupied after the sensor has died. That's exactly the failure a facilities manager would never forgive.

## The Checkpoint

Then I left it alone. 12:43 to 17:22, 4 hours 39 minutes with no intervention: **16,942 occupancy points, no gap between points longer than 1 second, BACnet data never older than 1 second, no offline events, 196 real state changes.** Gate 5 passed the day it started, 18 days ahead of the estimate.

I also darkened the colour bands on the LCD, because the state word washed out in phone photos. Not engineering, but every photo in this series goes through a phone.

---

## Three Weeks Later

Then I stepped away from the project for three weeks. When I came back, the plan was simple: check the pose, start Gate 7, which is a multi-day validation run in a real room, and get on with writing.

It took most of a morning.

### The Head Had Moved

Part 4's lesson was that the model learns the viewpoint, not just the room, and that a few degrees breaks it. So the first thing I checked was the pose. The accelerometer on the board read **43.4° tilt and 164.6° roll**, against a reference of 44.5° and 167.3°. One degree in tilt, nearly three in roll.

The empty-room check settles whether that matters. It compares a minute of empty room against the six reference recordings, zone by zone. The references differ from each other in at most 16 of the 64 distance zones. Mine differed from every one of them in **33 to 39**.

Nobody had walked into it this time. It had drifted, or been nudged, sometime in three weeks. The model was still calling the empty room `empty`. But running a validation in a moved pose would have measured the mount, not the system.

### Fighting the Ball Head

The tool for this is `tilt_check`: tilt and roll in big numbers on the LCD, green within a degree of the target. Turn the head until both are green. In theory, a two-minute job.

It took nearly an hour, and the log is a list of my mistakes:

- **Every fix broke the other axis.** Roll came right, and tilt fell to 24°. Tilt came right, and roll swung to 132°, then 116°. The ball head doesn't have a tilt axis and a roll axis. It has a ball, and turning it about anything other than exactly the right line changes both angles at once.
- **"Down" was backwards.** The board hangs nearly upside down on the boom. Tipping the head the way that *felt* like down sent tilt from 43° to 16°: the sensors were looking almost straight across the room. What finally worked was ignoring the numbers for a moment and aiming the sensor face at the chair seat.
- **Then one axis at a time.** Tilt first, with roll ignored. Then roll, as a twist about the line the sensors look along, like turning a screwdriver aimed at the seat.

I got it to 46.2° / 168.8°, locked it, and called it the best I could do.

### Then the Rig Fell Apart

Flashing the occupancy firmware back, it stopped at start-up:

```
no AMG8833 at 0x68 or 0x69
```

The thermal sensor had dropped off the bus. Its power LED was on, bright. The distance sensor next to it, on the same two wires, answered fine. I disconnected the distance sensor to rule out a shared bus fault: the bus was empty. Reseated the wires: still nothing.

I'd seen exactly this in November: power LED on, no response, and the cause was the shield's 3.3 V connection through a standoff, which I replaced with a soldered wire. So the obvious move was to solder the rest of it.

Meanwhile the U585 kept vanishing from USB. Twice the debug probe disappeared mid-session. Once the LCD stopped drawing and needed a restart. The kernel log eventually explained the USB part: `can't set config #1, error -32`, on a hub port, and the board's device number had climbed past a hundred over the day. Every disconnect and reconnect bumps it. Plugged straight into the PC instead of the hub, it has been stable since.

### Why I Didn't Want to Solder It

The obvious fix was to solder the AMG8833 straight onto the shield and be done with loose contacts. I wasn't keen, for two reasons:

- **It's an expensive sensor.** Soldering is close to permanent. Once a breakout is soldered to a shield, getting it off again without damaging either is a job in itself, and I'd rather not risk the part on a fix I wasn't sure was the right one.
- **It meant taking the head down.** Soldering on the pole wasn't an option. Taking it down meant photographing every wire, remembering where each one goes, putting it back up, and doing the hour of alignment I'd just finished all over again.

I brought it down anyway, and photographed everything first.

### It Came Back on Its Own

On the desk, I checked continuity with a multimeter: SDA, SCL, power, ground. Then I scanned the bus, and the AMG8833 answered at 0x69. Nothing resoldered. It kept answering after the LCD went back on, and after the head went back up the pole.

That isn't a fix. Something moved and then moved back: an intermittent contact somewhere in the riser. It will probably happen again, and I've made sure that when it does, it will be visible. With the thermal sensor gone, every frame pair is skipped, no lines go out, and the dashboard goes OFFLINE within 5 seconds. The Gate 5 work earns its keep.

### Good Enough

The second alignment went better, because I'd learned the ball head's habits an hour earlier. Tilt first, then the screwdriver twist: **45.2° / 167.5°**, both green, held after locking.

The empty-room check came back at **18 zones** changed against the closest reference, with a bar of 16. Formally, "view has changed". In practice it's two zones over a bar the references reach among themselves, and the changed zones are scattered rather than a sideways shift, with a cluster about where the chair sits. The model called the empty room `empty` throughout.

I accepted it. The boom is a camera mount on a desk stand. It was always a stand-in, to let me collect data at a desk. Where this kind of sensor really belongs is on the ceiling, looking straight down. That's a different viewpoint, so a ceiling mount would mean new training data whatever happens to this pose. This is a proof of concept, and chasing the last two zones on a ball head would be perfecting the wrong thing.

---

## What Went Right, and What I'm Taking From This

Before the lessons, the scorecard. The whole pipeline works: a sensor on a pole, with no camera, decides whether my desk is empty, sat at or just visited, and a BACnet device on the network serves that decision less than a second later. It ran for hours without a gap. And when the rig fought back, the work from earlier gates paid off: the empty-room check told me exactly how far the view had moved, `tilt_check` got it back, and the dashboard's offline detection means the flaky sensor can't fail silently.

The lessons:

- **Integration is mostly reuse, then one test that finds the lie.** Every hop in Gate 5 was something I'd already built. The interesting part was the unplug test, which found a dashboard that would have reported a dead sensor as an occupied desk.
- **Measure the far end, not what you sent.** Reading the BACnet gateway back every 10 s is why I can say the data is never older than a second, rather than assume it.
- **A mount that holds a pose is part of the sensor.** I said in Part 4 that if I deployed this for real, the mount would be the first thing I designed. Three weeks of drift and an hour of fighting a ball head made that a lot less theoretical.
- **Intermittent faults don't go away because a scan passes.** The thermal sensor's contact is still bad. The right response is to make the failure visible, write it down, and carry on.
- **USB hubs are part of the system.** I'd never have guessed one was dropping the board if the kernel log hadn't said so.

## What's Next

Gate 7 started at 07:43 on New Year's Eve. The board runs on its own, with no debugger attached, until 15 January. I keep a presence diary (when I'm at the desk, when I'm not), record one full day on video, and run a list of deliberate edge cases. Sitting very still for half an hour. A warm seat after I leave. A hot afternoon, its known weak spot. Standing at the edge of the view. A bag on the chair. Every wrong report goes in a failure log with its cause, and the log becomes the limitations section. That's more useful than a claim that it works.

While the board is locked, I write the FreeRTOS version of the same firmware in C, ready to compare against the Rust one once the run is over.

The code, the dashboard and the full lab notes are on GitHub: [mapfumo/camera-free-occupancy](https://github.com/mapfumo/camera-free-occupancy).
