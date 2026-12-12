<img src="docs/images/icon.png" alt="" width="96" align="left">

# SDR Workbench

**One front panel for many radios. Use your ANAN, Hermes Lite 2, FlexRadio,
Kenwood TS-890S or TS-990S, ELAD FDM-DUO, or a USB receiver from your
Windows PC, Mac or Linux PC, with the same keys, meters and bandscope for
each.**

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
out to fit your screen, from a laptop to a wide monitor, and you can move
any group of controls with Ctrl+E.

Everything runs on your own computer. There is no account to make and
nothing to sign in to.

## What's new

**1.4.0** brings NR5, a noise reduction trained on voice, beside NR3 and
NR4 on every radio, with a lighter STANDARD and a more careful PREMIUM.
Rotator talks Yaesu GS-232B straight to a controller on your network, such
as a Metropwr RT2. With CTUN off a drag on the bandscope tunes the
receiver, and PLAY LIVE and the voice keyer are heard on your speakers with
MON on or off. The Hermes Lite 2 holds transmit, text CW on the TS-890S and
TS-990S runs past 24 characters, and an over started with MOX stays on when
the radio's PTT input lets go.

**1.3.9** fixes a FLEX-5000A that showed no bandscope or waterfall after
the EQ RACK had used the radio's own ASIO driver, and opens the radio's
stream again by itself if it stops. Switched off, the EQ RACK now lets its
input and output devices go, so other programs can use them.

**1.3.8** runs on Linux too, as an AppImage for Ubuntu 22.04 and later. On
the TS-890S, TS-990S and Icoms the bandscope asks the radio for a narrower
span as you zoom in, so the trace stays sharp, and Settings, Screen
averages their sweeps. MULTIBAND has ten bands, each a split, a bell or a
shelf. VST HOST and EQ RACK profiles keep their devices, holding either key
lists your profiles, and closing with changes not saved asks what to do
with them. RX1's filter width sets the transmit width too, a WWV key steps
through the time stations, and the noise blanker has a DEFAULT key.

From 1.2.1 on, SDR Workbench offers each new version to you itself. **If
you have 1.1.0 or 1.2.0, please install the latest by hand.** Their update
window downloads a new version but never starts its installer.

## The EQ RACK

![The EQ RACK](docs/images/eq-rack.png)

*The EQ RACK is SDR Workbench's own set of transmit audio units, from an EQ
and compressors to a limiter, with your own VST 3 plugins among them, on
every radio that transmits. It works like the VST HOST. Draw a line from one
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

- **Apache Labs:** the ANAN G2, 7000DLE and 8000DLE, and the ANAN 100D,
  200D, 10 and 100 on Protocol 2 or Protocol 1, with PureSignal, and
  diversity on those with two ADCs.
- **Hermes Lite 2** and the openHPSDR Metis boards.
- **FlexRadio:** the FLEX-5000A and 5000C on FireWire (Windows only), with
  the 5000A's ATU from the panel, its transmit carrier null, diversity and
  RX3 with its RX2 board and a second receiver in RX1's span without it,
  and the FLEX-6000 and 8000
  series over your network, with the radio's own settings and the
  FLEX-8000's APD.
- **Kenwood:** the TS-890S and TS-990S, over USB or over your network.
- **ELAD:** the FDM-DUO, with its bandscope, and the receive-only
  FDM-DUOr, over USB.
- **Expert Electronics:** the SunSDR2 DX and SunSDR2 PRO over your network,
  both receivers as IQ.
- **Icom:** the IC-7300, IC-7300MK2, IC-7610 and IC-7760 over USB, and the
  IC-7300MK2, IC-7610 and IC-7760 over your network, with their own scope.
- **USB receivers:** RTL-SDR dongles, the Airspy R2, Mini, HF+ and HF+
  Discovery, the SDRplay RSP family, and the RX888 MkII (Windows only).
- **The simulator,** so you can learn the panel before you connect anything.

The **ELAD TMate2** works with any of them. Open **Settings**,
**Connections**, **TMate2**, press **ON** and plug it in. The big knob
tunes, E1 and E2 set the volume and the filter width, and the F keys mute,
change the band and the mode, and work SPLIT.

The ELAD FDM-DUOr and the EU1SW Brick 2 follow their makers' published
information but have not yet been tried on a real radio, and neither has
the ELAD TMate2. The FDM-DUO is now in use on a user's radio, and 1.2.2 has
the fixes that came from it.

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

## A closer look

![The VST HOST](docs/images/vst-host.png)

*The VST HOST runs your audio interface through your VST 3 plugins and out
to your radios, in a row or side by side, with every delay lined up. Here a
microphone goes through five plugins, one after another, at 96 kHz. EXPORT
saves a chain with every plugin's settings, to IMPORT on another computer.*

![The Audio Analyser](docs/images/audio-analyser.png)

*The Audio Analyser shows what you receive, or your own transmit audio, with
four holds to compare before and after, and levels, loudness and distortion.*

![Settings](docs/images/settings.png)

*All the settings are in one window. Type a word in Find a setting and it
takes you straight there.*

![A picture behind the bandscope](docs/images/picture-behind-bandscope.png)

*Put any picture you like behind the bandscope.*

There is much more: a receive AGC, ANF and noise reduction of its own on every SDR, set for each receiver, bandscope looks and waterfall palettes of your own, a rotator on the map, EXTENDED TX outside the amateur bands where your licence allows it, BANDWIDTH presets you set yourself, the transmit filter on the bandscope, a Zoom in each receiver's own window, power calibration for your own radio, a Diversity window with a scope of the second antenna's gain and phase, a voice keyer, a big clock, an S meter on each receiver's frequency, the TelePost LP-100A wattmeter on the panel, a logbook, a DX cluster with alerts, CW, RTTY and PSK
decoding, FreeDV, recording and playback, KiwiSDR and UberSDR receivers
tuned along with your radio, CAT and TCI for your other programs, and
operating from away from home through a Raspberry Pi.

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
- **A USB receiver on Windows:** if Windows has it on the wrong driver,
  SDR Workbench offers to fix it for you the first time.
- **A USB receiver on a Mac:** install its library with
  [Homebrew](https://brew.sh): `brew install librtlsdr airspy airspyhf`. An
  SDRplay RSP needs SDRplay's own API from sdrplay.com.
- **A USB receiver on Linux:** install its library from your distribution,
  `sudo apt install rtl-sdr airspy airspyhf`, then plug the receiver in
  again. An SDRplay RSP needs SDRplay's own API for Linux from sdrplay.com.
- **A USB serial radio on Linux** (a Kenwood, an Icom, the FDM-DUO's CAT):
  add yourself to the dialout group once, `sudo usermod -aG dialout $USER`,
  then log out and back in.
- **A FLEX-5000A:** SDR Workbench brings FlexRadio's own driver and offers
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
  null can be done again in Settings, Radio, Calibration.
- **ANAN G2:** starts from power and frequency figures measured on a real
  G2, so it is close straight away. Measure your own to make it exact.
- **Other ANANs:** start with a cautious power curve, so the PWR slider gives
  less than it says until you measure yours.
- **Hermes Lite 2:** its power works in its own fixed steps, so there is no
  power curve to measure.

**Measuring your power** takes about a minute a band. You need a dummy load
and a wattmeter; never do it into an antenna.

1. With the radio running, open **Settings**, then **Transmitting**, then
   **PA gain**, and press **CALIBRATE**.
2. Pick the band, set **Most** to the highest power you are happy with, and
   light **DUMMY LOAD**. Nothing transmits until you do. Set Most to your
   radio's full power, 100 W on a G2, and full PWR gives exactly that.
3. Press **KEY**. A steady carrier goes out for four seconds. Read your
   wattmeter, type the reading in and press **ADD**.
4. Repeat for the next step. The last steps aim at Most itself, and the
   band is done when your wattmeter shows it, after five or six carriers.
   Press **SAVE**, and the PWR and TUNE sliders use the new figures at once.

The first carrier is always low, and no step that would go over your Most
is keyed. The S meter, the frequency and the watt meter are set on the
**Calibration** and **Watt meter** pages in Settings.

## SPE Expert amplifiers

SDR Workbench can show an SPE Expert 1.3K-FA, 1.5K-FA, 1.5K-FA Taurus or
2K-FA on its panel and work its keys, through the amplifier's USB port, or
its RS-232 port with the cable SPE's manual shows: operate and standby,
tune, the power level, antenna and input, its output, SWR, temperature and
band, and its warnings and alarms. It can stop transmitting the moment the
amplifier raises an alarm, and keep the amplifier on your band. Set it up in
**Settings**, then **Connections**, then **Amplifier**.

The AMP group shows the amplifier's own screen, just as the amplifier
shows it, in SPE's colours, with its lamps under it, menus and all. Click
the screen and the amplifier's front panel opens in a window of its own,
laid out like the model that is answering, so you can work it as you would
at the amplifier. SDR Workbench knows the model from its answers, so there
is nothing to choose.

<img src="docs/images/amp-panel.png" alt="The AMP group with the amplifier's own screen" height="170"> <img src="docs/images/amp-settings.png" alt="Settings, Connections, Amplifier" height="170">

The AMP group and its settings, with the screen recorded from a real
Expert 1.3K-FA in standby on 40 m.

![The amplifier's front panel in its own window](docs/images/amp-front-panel.png)

The front panel in its own window, with the amplifier's keys and lamps
either side of its screen.

A user's 1.5K-FA Taurus has worked with it on its USB port, its output, SWR,
volts, current and temperature read while transmitting at over 1000 W. If
yours doesn't answer as it should, the Amplifier page says why, and the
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
JVCKENWOOD or ELAD. ANAN is a trademark of Apache Labs. TS-890S, TS-990S and
KENWOOD are trademarks of JVCKENWOOD.

## Problems and suggestions

Please use [Issues](https://github.com/lmacc/SDR-Workbench-Releases/issues).
Say which version you have (**HELP**, then **About SDR Workbench**, shows
it) and which radio, and what you did just before the problem. If SDR
Workbench closed unexpectedly, the Message Centre says what happened the
next time it starts: please include that line.

73, Leslie EI5GJB
