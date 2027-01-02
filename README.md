<img src="docs/images/icon.png" alt="" width="96" align="left">

# SDR Workbench

**One front panel for many radios. Use your ANAN, Hermes Lite 2, FlexRadio,
Kenwood, Icom, Yaesu, SunSDR2, ELAD or a USB receiver from your Windows PC,
Mac or Linux PC, with the same keys, meters and bandscope for each.**

[![Download](https://img.shields.io/github/v/release/lmacc/SDR-Workbench-Releases?label=Download)](https://github.com/lmacc/SDR-Workbench-Releases/releases/latest)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows)
![macOS 13 and later](https://img.shields.io/badge/macOS-13%2B%20%C2%B7%20Apple%20silicon%20%26%20Intel-555555?logo=apple)
![Linux AppImage](https://img.shields.io/badge/Linux-AppImage%20%C2%B7%20Ubuntu%2022.04%2B-E95420?logo=linux&logoColor=white)
[![Licence key](https://img.shields.io/badge/Licence%20key-PayPal-00457C?logo=paypal)](https://www.paypal.com/donate/?business=9XVP453VRC5GC&amount=20&no_recurring=1&item_name=SDR+Workbench.+For+a+licence+key+%28EUR+20+or+more%29%2C+put+your+PC+code+in+the+note.+73%2C+Leslie+EI5GJB&currency_code=EUR)

<br clear="left">

![SDR Workbench on an ANAN G2 with three receivers](docs/images/anan-g2-three-receivers.jpg)

*An ANAN G2 listening on three bands at once: 40 m, 20 m and 17 m, each with
its own bandscope and waterfall. Along the top are the menus and the tools.
On the left are the meter and the transmit, receive and noise keys. On the
right you choose the band, the mode and the filter width, and the sliders
for volume, filter, power and CW run along the bottom. The controls follow
the receiver you click, and its outline shows which one that is.*

You learn one panel and use it with every radio you own. SDR Workbench shows
only what the radio in front of it can do, so a receiver shows no transmit
keys and a Kenwood shows the Kenwood's own filters. The panel lays itself
out to fit your screen, from a laptop to a wide monitor, Size makes all of
it larger on a big screen, and you can move any group of controls with
Ctrl+E.

SDR Workbench runs on your own computer, and Network Chat reaches the other
stations through the server at [radioworkbench.com](https://radioworkbench.com).
There is no account to make and nothing to sign in to.

## What's new

**2.1** brings VOX to the FLEX 6000 and 8000, with your computer's microphone
or the radio's own inputs. NORA V2 and PACE V1 are two more digital voice modes
in the FREEDV window, and a QSL card can go by email from your own account. You
choose how long DX spots stay on the bandscope. The S meter on an ANAN reads
the same whatever ATT is set to, and ANT1 and ANT2 on the SunSDR2 choose the
transmit antenna too. Clicking a station always tunes a FLEX 6000 or 8000, and
the TS-890S's bandscope lines up with the dial over the network.

**2.0** adds a window made for listening. Press **LISTEN** and any receiver you
have names the stations it hears, reads ships, aircraft, weather and amateur
signals beside the bandscope, and puts them on a map. It plays DAB+ and DRM,
keeps the last minutes so you can go back to what you missed, and records by
itself. A new BAND key shows the whole band in one click, and you can tune by
dragging a receiver's line. The HackRF, receivers shared on your network and
the RTL-SDR Blog V4 on shortwave join in, and there is a round of fixes for
the FLEX, Kenwood, SunSDR2, ELAD and Brick 2.

**1.9.9** makes the notches you draw work on a FLEX 6000 or 8000, in the radio
itself. OPEN MIC on Network Chat lets you just talk, with no MOX, and more
than one of you can talk at once. Each of your radios comes back as you left
it, with a setup of its own for a second one of the same model. SPLIT can open
RX2 on your transmit frequency for you. An amplifier on a Hermes Lite 2's IO
board follows your band, a controller can zoom the bandscope, and an LP-100A
can be read over UDP. The Xiegu G7250 and the FLEX-6300 join the list, and
transmit always ends when you let go, even on a busy computer.

**1.9.8** makes receive audio easier on the ear, and a click on the bandscope
lands on the station. AUTO AGC-T follows the band noise and holds it down
between words on every band. It comes on the first time you start 1.9.8, and
stays off if you turn it off. GAIN is remembered for each band when you set it
yourself, and turning AF up no longer clips the sound. An ANAN or a Hermes
Lite 2 shows ADC OVERLOAD while signals are too strong for it. Click a voice
and you land on the station's own frequency, or click a CW signal and you land
right on it. PureSignal now corrects on the Hermes Lite 2, on its own or with
an external amplifier and a coupler.

From 1.2.1 on, SDR Workbench offers each new version to you itself. **If
you have 1.1.0 or 1.2.0, please install the latest by hand.** Their update
window downloads a new version but never starts its installer.

## The listener's window

Press **LISTEN** in the top row and the main window is laid out for listening,
on any receiver or radio in your list. SDR Workbench doesn't transmit while it
is lit. Press it again and your front panel is back as you left it.

- **Six layouts:** broadcast, utility, medium wave, amateur, traffic and the
  whole range. Each receiver opens in the one you left it in.
- **Who is on the air:** the station you hear by name, the other frequencies
  it is on, and what you should hear best at this hour.
- **Decoders, several at once:** ships, aircraft, weather, amateur modes, time
  stations and more, on every channel in the span wherever your dial is.
- **A map** of the ships, aircraft and weather balloons that give their places.
- **IDENTIFY** measures a signal and tells you what it could be.
- **DAB+ and DRM** stations, with their names, text and pictures.
- **The last minutes** are kept, so you can go back to what you just missed.
- **Recording:** a file for each transmission, the top of each hour, or by a
  schedule. **WATCHING** tells you when something you want comes on.

You don't need an expensive receiver. An **RTL-SDR Blog V4** USB dongle covers
500 kHz to 1.766 GHz, so one small receiver takes you from medium wave and
shortwave to aircraft, ships and digital radio.

## Network Chat

![Network Chat with other stations on](docs/images/network-chat.png)

*Network Chat, with the list of who is on beside it. The callsigns and voices
here are made up.*

Network Chat is a band that runs over the internet, between SDR Workbench
stations. It looks and works like the radio, so there is nothing new to
learn, and no antenna or band conditions to think about.

1. Press **NET CHAT** in the top row. Your radio is let go while you are on,
   so nothing you do transmits on the air.
2. Click a callsign on the bandscope to tune to that station, or press
   **WHO'S ON** and double-click it in the list.
3. Press **MOX** and call, or light **OPEN MIC** and just talk. USB, LSB, CW,
   AM and FM all work, with your filters, RX2 to RX4 and SPLIT.
4. Press **NET CHAT** again and your radio comes back as you left it.

**What it's good for**

- **Setting up your audio.** Your voice goes through the same EQ RACK, VST
  HOST and TX profile as it does on your radio, and arrives exactly as wide
  as your transmit filter sends it. Get it right with a friend listening,
  then take it on the air.
- **Hearing yourself.** Tune to **ECHO** on 14.340 and talk for up to ten
  seconds. When you stop, you hear what the others would hear. Nobody else
  hears it, and it is not kept.
- **A chat among friends.** Choose stations in WHO'S ON and press
  **PRIVATE**. Only the stations in the channel hear each other. With
  **OPEN MIC** lit, you can all talk as you would in a room.
- **CW with your own key.** Plug a straight key or paddles into your
  computer's microphone socket, with no interface, and press **CW KEY** in
  WHO'S ON to set it up. A serial key adapter, the Ctrl keys and typed text
  work too.
- **When the bands are dead,** or you are away from your antenna.

You are on with the callsign your SDR Workbench is registered to. A contact
you log there is marked as an internet one, and stays out of your DXCC count.
Everyone needs 1.9.7 or later, on Windows, Mac or Linux.

## PureSignal on the FLEX-5000A

PureSignal measures the signal you are really sending and takes the
distortion out before it goes. It needs a sample of that signal. On a
FLEX-5000A you choose where the sample comes from in **Settings**, then
**Transmitting**, then **PureSignal**, under **Feedback**.

| Feedback | What it corrects | What to connect |
|---|---|---|
| **INTERNAL** | The 5000A's own PA, barefoot | Nothing. The radio's own transmit monitor samples its PA |
| **COUPLER ON RX1 IN** | An amplifier after the 5000A | A coupler on the amplifier's output, through attenuator pads, into **RX1 IN** on the back of the radio |

Transmit through ANT1, ANT2 or ANT3 as usual. RX1 IN only receives, and
SDR Workbench switches the first receiver to it only while PureSignal is
transmitting, then puts it back on your antenna. The FLEX-3000 has no
PureSignal.

**Without an amplifier,** choose **INTERNAL** and connect nothing. The
radio samples its own PA inside.

### With an amplifier: what you need

**Never connect a coupler's sample port straight to RX1 IN.** Between the
amplifier and RX1 IN you need all three of these:

1. **A coupler on the amplifier's output.** Fit it in the coax between the
   amplifier and your antenna, so it samples what the amplifier sends. It
   must be rated for the amplifier's full power, and you need to know its
   coupling, such as −30, −40 or −50 dB. If it has a forward and a
   reflected sample port, use the forward one.
2. **Attenuator pads after the coupler,** as many dB as the table below
   gives for your amplifier and coupler.
3. **Coax from the last pad to RX1 IN** on the back of the 5000A. Not RX2
   IN, and not ANT1, ANT2 or ANT3.

```
5000A ANT1, 2 or 3 ---> amplifier ---> coupler ---> antenna
                                          |
                                     sample port
                                          |
                                   attenuator pads
                                          |
                               5000A RX1 IN (back panel)
```

Then choose **COUPLER ON RX1 IN** under **Feedback**.

### How much attenuation

RX1 IN reaches full scale at about 0 dBm. A −50 dB coupler on its own gives
0 dBm at 100 W, so even then it overloads RX1 IN, and PureSignal can't
correct a sample that is clipped. That is why the pads are needed.

**The rule:** aim for about −25 dBm at RX1 IN at the amplifier's full PEP.
So the coupler and the pads together must take off **the amplifier's PEP
in dBm, plus 25 dB**. Anything within 10 dB either way works.

| Amplifier PEP | Its power | Coupler and pads together | Pads after a −40 dB coupler | Pads after a −50 dB coupler |
|---|---|---|---|---|
| 100 W | +50 dBm | 75 dB | 35 dB | 25 dB |
| 200 W | +53 dBm | 78 dB | 38 dB | 28 dB |
| 400 W | +56 dBm | 81 dB | 41 dB | 31 dB |
| 500 W | +57 dBm | 82 dB | 42 dB | 32 dB |
| 1 kW | +60 dBm | 85 dB | 45 dB | 35 dB |
| 1.5 kW | +62 dBm | 87 dB | 47 dB | 37 dB |

For a coupler not in the table, the pads are the total less the coupler's
figure. A −30 dB coupler at 400 W needs 81 − 30 = 51 dB of pads.

### Checking the level

After every over with PureSignal on, the **Message Centre**, under
**VIEW**, gives the first receiver's peak in dBFS.

1. Connect everything with all the pads in, and set the amplifier to low
   power.
2. Turn on **PURE SIGNAL** and **2 TONE** for a short over, then read the
   peak.
3. Add or take out pads until it reads right in the table below.
4. Only then go up to full power, and read it again.
5. A coupler's figure can change from band to band, so check the lowest
   and the highest band you use.

| Receiver 1's peak | What it means |
|---|---|
| Above −6 dBFS | Too strong. The message asks for more attenuation, so add a pad before going on |
| −6 to −15 dBFS | Works, but another 10 dB of pad gives it room |
| −15 to −40 dBFS | Right |
| Below −40 dBFS | Weak. Take a pad out |

### Making the pads

A pad is three resistors. Two go from the signal to ground, one at each
end, and the third is in series between them.

```
 IN  ●───┬───[ SERIES ]───┬───●  OUT
         │                │
      [SHUNT]          [SHUNT]
         │                │
 GND ●───┴────────────────┴───●  GND
```

| Pad | Each shunt resistor | Series resistor | What it gives |
|---|---|---|---|
| 3 dB | 300 Ω | 18 Ω | 3.0 dB |
| 6 dB | 150 Ω | 36 Ω | 5.9 dB |
| 10 dB | 100 Ω | 68 Ω | 9.6 dB |
| 20 dB | 62 Ω | 240 Ω | 19.7 dB |

These are ordinary E24 values, and each pad stays a good 50 Ω load both
ways. For more, put pads one after another: 30 dB is a 20 and a 10, and 35
dB is a 20, a 10 and a 6. Don't make one pad of 30 dB or more, because the
signal leaks around it.

- Use carbon film or metal film resistors, never wirewound, with the leads
  as short as you can make them.
- With a −40 or −50 dB coupler, ¼ W resistors are plenty up to 1.5 kW.
  With a −30 dB coupler, use 2 W resistors in the first pad.
- Build them on a scrap of copper clad board as the ground, in a small
  metal box with a socket at each end, its case joined to both sockets.
- Join the coupler, the pads and RX1 IN with coax.
- Ready made inline attenuators, 10, 20 or 30 dB in BNC or SMA, do the same
  job.

## The EQ RACK

![The EQ RACK](docs/images/eq-rack.png)

*The EQ RACK is SDR Workbench's own set of audio units, from an EQ and
compressors to a limiter, with your own VST 3 plugins among them, for your
transmit audio on every radio that transmits and, on its RECEIVE side, for
what you hear. It works like the VST HOST. Draw a line from one
unit to the next, run units side by side and they are lined up in time, and
set each unit's level with its own GAIN and meter. ARRANGE lays the board out
for you. Here a Volt 476 audio interface's LINE IN 3/4 goes through eleven
units and out of its LINE 3/4 to the radio, with a LEVEL for each.*

![A unit in its own window](docs/images/eq-rack-unit.png)

*Click a unit and it opens in a window of its own, with your voice live on
its picture. Point at a style and the picture shows what it would do before
you click it, and TRY plays your own voice through the whole rack without
transmitting.*

## The radios it works with

| Radio | Link | State |
|---|---|---|
| **Apache Labs** | | |
| ANAN G2 (Saturn) | LAN, openHPSDR Protocol 2 | Works: four receivers, transmit, PureSignal, diversity |
| ANAN-8000DLE | LAN, Protocol 2 | Works: 200 W, PureSignal from its own coupler |
| ANAN-7000DLE | LAN, Protocol 2 | Works: 100 W, PureSignal from its own coupler |
| ANAN-100, ANAN-10 | LAN, Protocol 2 or Protocol 1 | Works: 100 W and 10 W, PureSignal |
| ANAN-100D, ANAN-200D | LAN, Protocol 2 or Protocol 1 | Works: two ADCs, PureSignal, diversity |
| **openHPSDR** | | |
| Hermes Lite 2 | LAN, Protocol 1 | Works: four receivers, 5 W |
| EU1SW Brick 2 | LAN, Protocol 2 or Protocol 1 | Works: the second receiver, and PureSignal on Protocol 2 |
| Metis, Mercury and Penelope boards | LAN, Protocol 1 | Works |
| **FlexRadio** | | |
| FLEX-5000A | FireWire, Windows only | Works: RX2, diversity, PureSignal, the ATU |
| FLEX-5000C | FireWire, Windows only | Works: as the 5000A |
| FLEX-3000 | FireWire, Windows only | Works, with its own ATU |
| FLEX-6300, 6400, 6600, 8400 and 8600, and the M models | LAN, or the internet through SmartLink | Works: slices, the radio's own DSP, APD on the 8000s |
| **Kenwood** | | |
| TS-890S | USB or LAN | Works: CAT, its own scope, audio |
| TS-990S | USB or LAN | Works: main and sub, its own scope, audio |
| **Icom** | | |
| IC-7300 | USB | Works: CI-V, its own scope, audio |
| IC-7300MK2, IC-7610, IC-7760 | USB or LAN | Works: the same over either link |
| **Xiegu** | | |
| G7250 | USB or LAN | Works: CI-V, audio, and its own scope over the LAN. Firmware 1.0.1 or later |
| **Yaesu** | | |
| FTDX10, FTDX101D, FTDX101MP, FTDX3000 | USB | Works: CAT and audio, with an SDR receiver as the panadapter |
| **Expert Electronics** | | |
| SunSDR2 DX | LAN | Works: both receivers, HF, 6 m and 2 m. Firmware up to 88.8 |
| SunSDR2 PRO | LAN | Works: both receivers, 20 W. Firmware up to 88.8 |
| **ELAD** | | |
| FDM-DUO | USB | Works: CAT, its bandscope, audio |
| FDM-DUOr | USB | Works, receive only |
| **Receivers** | | |
| RTL-SDR dongles, the Blog V4 and V4L among them | USB | Works: 500 kHz to 1.766 GHz |
| Airspy R2, Mini | USB | Works |
| Airspy HF+, HF+ Discovery | USB | Works |
| SDRplay RSP1, 1A, 1B, 2, duo, dx | USB, SDRplay's API | Works |
| RX888 MkII | USB 3, Windows only | Works: 10 kHz to 30 MHz |
| HackRF One, HackRF Pro | USB | New in 2.0: receive only, up to 6 GHz, from 1 MHz on the One and 100 kHz on the Pro |
| A receiver shared by rtl_tcp or SpyServer | LAN | New in 2.0 |
| A sound card with an aerial on its input | the PC's own | New in 2.0: 0 to 24 kHz, some cards to 96 kHz |
| **Simulator** | none | Works: a band of made-up stations for trying the panel |

**Not supported yet:** the SunSDR2 on firmware 97 or later, which comes with
ExpertSDR3 2.0, so stay on 88.8, and the EU1SW Brick 3.

Some of them do more:

- **FLEX-5000A:** its MIC, LINE IN and BAL LINE IN to transmit from, the ATU
  from the panel, and its transmit carrier null. With its RX2 board it has
  diversity and RX3, and without it a second receiver in RX1's span.
- **FLEX-6000 and 8000:** the radio's own settings and receive-only inputs,
  slices on any panadapter, notches in the radio, TX FOLLOWS RX to transmit
  on the receiver you select, and REMOTE ON and REBOOT.
- **Hermes Lite 2:** an amplifier on its IO board follows your band.
- **Kenwood and Yaesu:** one of your SDR receivers can be the panadapter, on
  the antenna, or on the IF OUT of an FTDX101 or FTDX3000.
- **Any radio:** tune with an ELAD TMate2 or an Icom RC-28. Set them up in
  **Settings**, **Connections**, **Keyboard and controllers**.

## The same panel on every radio

![A FLEX-5000A with two receivers](docs/images/flex-5000a-two-receivers.jpg)

*A FLEX-5000A with its second receiver on 20 m. The panel is the same, and
the radio's own keys, for image rejection and swapping the IQ, are in the
DEVICE group on the right.*

![A Kenwood TS-990S with both receivers](docs/images/ts-990s-two-receivers.jpg)

*A Kenwood TS-990S. RX2 is the radio's sub band, with its own antenna, mode
and filter, and the bandscope comes from the radio itself.*

![A Kenwood TS-890S](docs/images/ts-890s.jpg)

*A Kenwood TS-890S. The radio does its own processing, so the panel works
the radio's own filters, its scope and its keys.*

![An SDR receiver as the panadapter for a Kenwood or Yaesu](docs/images/sdr-panadapter.png)

*Any of your SDR receivers can be the panadapter for a Kenwood TS-890S or
TS-990S, or a Yaesu FTDX101, FTDX10 or FTDX3000. Connect the SDR to the
radio's ANT OUT or IF OUT, and to the computer by USB. SDR Workbench shows
the SDR's wider view as the bandscope, tuned along with the radio over CAT.
Choose the SDR in Settings, Radio, Your radio. The user guide says which
jack to use on each radio.*

## A closer look

![The VST HOST](docs/images/vst-host.png)

*The VST HOST runs your audio interface through your VST 3 plugins and out
to your radios, in a row or side by side, with every delay lined up. Here a
microphone goes through five plugins, one after another, at 96 kHz. EXPORT
saves a chain with every plugin's settings, to IMPORT on another computer,
and a VAC takes the sound through another program and back. Its Transmitter
output sends the plugins straight to your radio, and Receiver and Listen
take what you hear through them too.*

![The Audio Analyser](docs/images/audio-analyser.png)

*The Audio Analyser shows what you receive, or your own transmit audio, with
four holds to compare before and after, and levels, loudness and distortion.*

![SSTV](docs/images/sstv.png)

*SSTV sends and receives pictures on every radio. A picture starts by itself,
fills in line by line and is saved, and CQ, REPLY and 73 put the words on the
one you send.*

![Settings](docs/images/settings.png)

*All the settings are in one window, twenty pages with what belongs together
on each. Type a word in Find a setting and it takes you straight there.*

![A picture behind the bandscope](docs/images/picture-behind-bandscope.png)

*Put any picture you like behind the bandscope.*

There is much more:

- **Receiving:** an AGC, ANF and noise reduction of its own on every SDR, set
  for each receiver, NR3, NR4 and NR5 on every radio, a volume bar for each
  receiver, BANDWIDTH presets you set yourself, filters of your own on RX VAR
  and TX VAR, PRE kept for each band on a FLEX-5000A or 3000, a Diversity
  window with a scope of the second antenna's gain and phase, a WWV key for
  the time stations, and KiwiSDR and UberSDR receivers tuned along with your
  radio.
- **Transmitting:** a voice keyer with its messages on the panel, paddles in a
  FLEX-5000A's or FLEX-3000's KEY jack, power calibration for your own radio,
  PWR LIMIT, PureSignal on a G2 you work from afar, with RX BYPASS ON TX to
  choose its sample, and EXTENDED TX outside the amateur bands where your
  licence allows it.
- **Modes:** SSTV, CW, RTTY and PSK decoding and sending, your callsign on the
  waterfall, FreeDV with RADEV1 and RADEV2, and NORA V2 and PACE V1 beside
  them, from MOX, your radio's own PTT or a footswitch, a FreeDV Reporter
  window that filters, asks stations to QSY and keeps your messages, and an
  Interpreter that translates your voice and the stations you hear.
- **The bandscope:** drawn by your graphics card, with looks and waterfall
  palettes of your own, AUTO LEVEL to keep the noise floor in view as you
  change band, the transmit filter shown on it, a drag that tunes with CTUN
  off and moves only the view with it on, a Zoom in each receiver's own
  window, and a view that stays sharp as you zoom in on the Kenwoods and
  Icoms.
- **Sound:** EXTERNAL SPEAKER and PC SPEAKERS on every radio, PHONES with a
  volume of its own, what you hear on up to four more devices, one Interface
  choice for your ASIO driver, Settings, Sound showing where your audio goes,
  a GRAPHIC EQ and a ten band MULTIBAND in the EQ RACK, and VST HOST and EQ
  RACK profiles that keep their devices.
- **The panel:** Light Mode for every window, Size for big screens, Ctrl+Z to
  take back a change while you arrange it, windows that open where you left
  them, a meter that pops out to any size with two cross-needle faces, an S meter on each
  receiver's frequency, a big clock, and tooltips that wait as long as you
  like.
- **Your station:** a logbook, QSL cards by email, a DX cluster with alerts, a
  rotator on the map, with a GS-232B controller straight on your network, the
  TelePost LP-100A, LP-500 and LP-700 wattmeters, and 4O3A's Power Genius XL
  and Tuner Genius XL.
- **And:** recording and playback, a screen recorder for SDR Workbench's
  windows, CAT and TCI for your other programs, which can start with SDR
  Workbench, and operating from away from home through a Raspberry Pi.

## Download

From the [latest release](https://github.com/lmacc/SDR-Workbench-Releases/releases/latest):

- **SDR-Workbench-&lt;version&gt;-setup.exe**: the installer for Windows 10
  and 11 (64-bit).
- **SDR-Workbench-&lt;version&gt;-macos.dmg**: for macOS 13 and later, on
  Apple silicon and Intel Macs.
- **SDR-Workbench-&lt;version&gt;-x86_64.AppImage**: for Linux on a 64-bit
  PC, Ubuntu 22.04 and later and other distributions of that age or newer.
  Make it executable (`chmod +x`) and run it.
- **libspecbleach** and **codec2 source zips**: the source of two libraries
  SDR Workbench uses, offered as their licence asks. You don't need them to
  run it.
- **SHA256SUMS.txt**: a checksum for each file.

> **"Windows protected your PC"?** The installer isn't signed. Click
> **More info**, then **Run anyway**. On a Mac, the README in the disk image
> says how to open it the first time.

From 1.2.1 on, SDR Workbench offers each new version itself and installs
it for you, so you only download it here the first time. If you have
1.1.0 or 1.2.0, download the latest here once.

## Before you start

- **A network radio** (an ANAN, Hermes Lite 2 or FLEX-6000): connect it to
  the same network as your computer. Add Radio finds it for you.
- **A Kenwood:** for USB, install Kenwood's virtual COM port driver so the
  radio's ports appear. For the network, set up the radio's LAN screen with
  its address and login.
- **A Yaesu:** install Yaesu's Virtual COM Port driver, and choose the
  radio's Enhanced COM Port in Add Radio. The Standard COM Port keys the
  transmitter, so SDR Workbench never opens it.
- **A USB receiver on Windows:** if Windows has it on the wrong driver,
  SDR Workbench offers to fix it for you the first time.
- **A USB receiver on a Mac:** install its library with
  [Homebrew](https://brew.sh): `brew install librtlsdr airspy airspyhf`. An
  SDRplay RSP needs SDRplay's own API from sdrplay.com.
- **A USB receiver on Linux:** install its library from your distribution,
  `sudo apt install rtl-sdr airspy airspyhf`, then plug the receiver in
  again. An SDRplay RSP needs SDRplay's own API for Linux from sdrplay.com.
- **A USB serial radio on Linux** (a Kenwood, an Icom, a Yaesu, the
  FDM-DUO's CAT):
  add yourself to the dialout group once, `sudo usermod -aG dialout $USER`,
  then log out and back in.
- **A FLEX-5000A or FLEX-3000:** SDR Workbench brings FlexRadio's own driver and offers
  to install it.
- **An ELAD FDM-DUO:** connect its CAT USB socket for control and its
  receiver USB socket for the bandscope. Install the radio's USB driver
  from ELAD's FDM-SW2, and close FDM-SW2 while SDR Workbench runs. On a
  Mac, install libusb with Homebrew: `brew install libusb`. The FDM-DUO
  gives a computer none of its own microphone's audio, so the Audio
  Analyser shows your transmit audio when it comes from this computer, with
  PC lit, and not when you talk into the radio's microphone.

The user guide is inside the application, under **HELP**, then
**User guide**. It covers every control and how to set everything up, with
pictures.

## Calibrating your radio

Some radios need no calibrating at all, and the others start from sensible
figures. The guide's chapter 26 explains each one step by step.

- **Kenwood TS-890S and TS-990S, FLEX-6000 and 8000:** the radio calibrates
  itself. There is nothing to do.
- **FLEX-5000A:** SDR Workbench reads the radio's own calibration from its
  memory every time it starts. Only its frequency is kept outside the
  radio, so set it once with CALIBRATE ON CARRIER. Its transmit carrier
  null can be done again in Settings, Radio, Your radio.
- **ANAN G2:** starts from power and frequency figures measured on a real
  G2, so it is close straight away. Measure your own to make it exact.
- **Other ANANs:** start from the usual drive for their model, so the PWR
  slider gives close to what it says. Measure yours to make it exact.
- **SunSDR2:** starts with a cautious power curve, so the PWR slider gives
  less than it says until you measure yours.
- **Hermes Lite 2:** its power works in its own fixed steps, so there is no
  power curve to measure.

**Measuring your power** takes about a minute a band. You need a dummy load
and a wattmeter; never do it into an antenna.

1. With the radio running, open **Settings**, then **Transmitting**, then
   **Power and protection**, and press **CALIBRATE**.
2. Pick the band, set **Most** to the highest power you are happy with, and
   light **DUMMY LOAD**. Nothing transmits until you do. Set Most to your
   radio's full power, 100 W on a G2, and full PWR gives exactly that.
3. Press **KEY**. A steady carrier goes out for four seconds. Read your
   wattmeter, type the reading in and press **ADD**. If it shows the same as
   SDR Workbench, press **USE** instead.
4. Repeat for the next step. The last steps aim at Most itself, and the
   band is done when your wattmeter shows it, after five or six carriers.
   Press **SAVE**, and the PWR and TUNE sliders use the new figures at once.

The first carrier is always low, and no step that would go over your Most
is keyed. The S meter and the frequency are set in **Settings**, **Radio**,
**Your radio**, and the watt meter is on the same page as **CALIBRATE**.

## SPE Expert amplifiers

SDR Workbench can show an SPE Expert 1.3K-FA, 1.5K-FA, 1.5K-FA Taurus or
2K-FA on its panel and work its keys, through the amplifier's USB port, or
its RS-232 port with the cable SPE's manual shows: operate and standby,
tune, the power level, antenna and input, its output, SWR, temperature and
band, and its warnings and alarms. It can stop transmitting the moment the
amplifier raises an alarm, and keep the amplifier on your band. Set it up in
**Settings**, then **Connections**, then **Amplifiers and meters**.

The AMP group shows the amplifier's own screen, just as the amplifier
shows it, in SPE's colours, with its lamps under it, menus and all. Click
the screen and the amplifier's front panel opens in a window of its own,
laid out like the model that is answering, so you can work it as you would
at the amplifier. SDR Workbench knows the model from its answers, so there
is nothing to choose.

<img src="docs/images/amp-panel.png" alt="The AMP group with the amplifier's own screen" height="170"> <img src="docs/images/amp-settings.png" alt="The amplifier in Settings" height="170">

The AMP group and its settings, with the screen recorded from a real
Expert 1.3K-FA in standby on 40 m.

![The amplifier's front panel in its own window](docs/images/amp-front-panel.png)

The front panel in its own window, with the amplifier's keys and lamps
either side of its screen.

A user's 1.5K-FA Taurus has worked with it on its USB port, its output, SWR,
volts, current and temperature read while transmitting at over 1000 W. If
yours doesn't answer as it should, the Amplifiers and meters page says why, and the
guide's chapter 27 explains how to save a log for an Issue. The 1K-FA isn't
supported yet.

## Licence keys

SDR Workbench works fully for 14 days from the first time you start it.
After that it needs a licence key for your computer. A key costs EUR 20 or
more and is yours for good, with free updates.

1. Open **HELP**, then **Licence key**, and press **COPY** to copy your
   computer's code.
2. Press **GET A KEY**. PayPal opens in your browser. Paste your code in the
   note with your payment.
3. Your key comes back by email. Enter that email address, paste the key
   and press **ACTIVATE**.

A key works on one computer. For another computer, get a key with that
computer's code. Keys for the TS-890S Desktop and TS-990S Desktop apps don't
work in SDR Workbench.

## Use at your own risk

SDR Workbench is provided "as is", without warranty of any kind. It controls
a radio transmitter, and you use it entirely at your own risk. To the
fullest extent the law allows, I accept no responsibility or liability for
any damage, loss or harm arising from its use or from being unable to use
it. That includes damage to your radio, amplifier, antenna or other
equipment, loss of data, and interference caused to others. You are
responsible for your station: for how it is set up, and for operating it
within your licence and the regulations that apply to you.

SDR Workbench is not made by or endorsed by Apache Labs, FlexRadio,
JVCKENWOOD, ELAD, Icom, Expert Electronics, Xiegu or Yaesu. ANAN is a trademark of Apache Labs. TS-890S, TS-990S and
KENWOOD are trademarks of JVCKENWOOD.

## Problems and suggestions

Please use [Issues](https://github.com/lmacc/SDR-Workbench-Releases/issues).
Say which version you have (**HELP**, then **About SDR Workbench**, shows
it) and which radio, and what you did just before the problem. If SDR
Workbench closed unexpectedly, the Message Centre says what happened the
next time it starts: please include that line.

73, Leslie EI5GJB
