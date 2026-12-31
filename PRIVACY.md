# Waveline — Privacy Policy

**Last updated: December 31, 2026**

Waveline is an independent remote-control app for software-defined radio receivers, made by
Eric Rogers Technology LLC. This policy explains what the app does and does not do with your
information. The short version: **Waveline has no account, no ads and no analytics of its own.
The developer operates no servers that receive your data.**

---

## What we collect

**Nothing is collected by the developer.** Waveline has no user accounts, no sign-in, no
advertising, no third-party analytics or tracking SDKs, and no developer-operated backend.

Apple separately gives developers sales reports and, from people who agree to share it or who
use TestFlight, usage and crash information. Anything you email or send as TestFlight feedback
reaches the developer, because you sent it.

## Where your data lives

Your saved computers, memories (channels and banks), logbook, settings and recordings are
stored **on your device**. So are your favorite and recent **internet radio stations**, which are
included in your backups.

Passwords for your radios are kept in Apple's Keychain on your device. From version 2027.01.15, so are Waveline Bridge
pairing codes.

If you're signed in to iCloud and it's on for Waveline, some of these also sync through **your own
private iCloud** (iCloud Key-Value Storage), with Waveline Plus: your **memories** and your **Ham Clock
settings** on iPhone, iPad, Mac and Apple TV, and your **logbook** on iPhone, iPad and Mac. Ham Clock
settings include the callsign, home grid square and DX grid square you entered. A logbook entry can
include callsigns, grid squares and notes you typed. Your **appearance settings** (such as light, dark or Night,
and your colors) also sync on all of these devices unless you turn off Sync with iCloud in Appearance settings. Your
**Quick Tune sets** sync with Waveline Plus too.

These also use your own iCloud:

- **Sync My Radios** (from version 2027.01.15, on with Waveline Plus unless you turn it off; in earlier versions, off
  until you turn it on): your saved receivers, transceivers and hotspot address. Their
  passwords go in iCloud Keychain, which Apple encrypts end to end.
- **Emergency center** (off until you turn it on): your plan, contacts, places, messages and logs.
- **Internet radio**: your favorite stations and the station icons you chose, unless you turn it off.
- **Alerts and Settings** (from version 2027.01.15, on with Waveline Plus unless you turn it off): what you want to be
  alerted about, such as call signs, and your choices for Auto Log, PSK Reporter, units and how banks are sorted.
- **My Map** and **Radio Messenger**: your pins and your message conversations, with Waveline Plus.
- **Recordings and library files**, if you choose iCloud Drive as the place to save them.

This uses your Apple Account and Apple's infrastructure, and is governed by
[Apple's Privacy Policy](https://www.apple.com/legal/privacy/). The developer has no access
to it.

Recordings are saved in the app's folder in the Files app. If you share them or save them
somewhere else, that happens through Apple's services or the app you choose.

## Network connections the app makes

- **The SDRconnect computer you choose**, at the address you enter or pick, to control your
  receiver and play its audio. This connection is not encrypted, so use it on your own
  network or over a private VPN.
- **Find on This Network** (only when you tap it) checks the addresses on your local network
  for SDRconnect, and lists radio receivers that announce themselves with Bonjour. Nothing
  leaves your local network.
- **Waveline Bridge, a transceiver, an RTL-SDR or a hotspot you set up**, at the address you enter or pick, to
  control it and play its audio. From version 2027.01.15, the connection to Waveline Bridge is encrypted. The others,
  and the Bridge in earlier versions, aren't, so use them on your own network or over a private VPN.
- **Live Decoding on My Devices** (from version 2027.01.15, on with Waveline Plus unless you turn it off): while one of
  your devices decodes, your others on the same network can show that device's name, the frequency, the
  decoded messages and the Decoding Report. With Take Over, one device can ask another to let go of the receiver. The
  connection is encrypted with a key kept in your own iCloud, so only your devices can connect, and it stays on your
  local network.
- **Low-Data Relay** on the Mac (from version 2027.01.15, off until you turn it on) passes SDRconnect's sound and controls on to Waveline on your
  other devices. This connection isn't encrypted, so use it on your own network or over a private VPN.
- **Bluetooth radios you choose** (a TNC or a Meshtastic node), to send and receive messages.
- **Apple iCloud**, if turned on, to sync the items described above.
- **Apple's App Store**, to show and handle purchases and to check whether you have Waveline Plus.
  Apple processes payments. The developer never sees your payment details.
- **Radio Messenger** over APRS-IS, if you turn it on: your call sign and the messages you send go to the public
  APRS network. **APRS messages are not private.** Anyone can read them, and websites keep and show them.
- **PSK Reporter** (off until you turn it on): your call sign, grid square and the stations you decode are sent to
  pskreporter.info, which shows them on a public map.
- **Digital voice reflectors** you connect to receive the call sign or listener ID you entered, and your IP address.
- **Call sign lookup**: the call sign you look up is sent to callook.info.
- **Weather** from the National Weather Service (weather.gov): the forecast and alerts for your home area, or for a
  station you log. The location is rounded to about a kilometer before it's sent.
- **Open Shelters** in the Emergency center, when you open or refresh it: the home location you saved there is sent to
  FEMA to find shelters near you. From version 2027.01.15 it's rounded to about a
  kilometer first; earlier versions can send it precisely. If you haven't saved one, the center of your home grid square is
  sent instead.
- **Internet Radio ▸ Nearby**, only when you tap it: your area, to about 10 km, is sent to the Radio Browser
  directory to find stations near you.
- **Maps**: map pictures come from Apple, the US Geological Survey and OpenFreeMap. Those services can tell which
  area you're viewing or saving for offline use.
- **Weather layers on My Map** (from version 2027.01.15), when you turn them on: radar, clouds and weather alerts come
  from NOAA, Environment and Climate Change Canada, EUMETNET, MeteoAlarm and the Japan Meteorological Agency. Some of
  them can tell which area of the map you're viewing.
- **News**: feeds and articles load from the sites you follow.
- **Public information**, when a feature that uses it is on screen or needs refreshing. These
  are plain downloads. Nothing about you is sent except what any web request carries (such as
  your device's IP address):
  - **Space weather** from the NOAA Space Weather Prediction Center (swpc.noaa.gov), for band
    conditions, glances, HamClock, widgets, the Mac app and new logbook entries. Some of these
    refresh automatically.
  - **The shortwave schedule** from eibispace.de, for What's On, HamClock, new logbook entries
    and the station name shown when you tune below 30 MHz. That site's secure (HTTPS) certificate
    isn't kept current, so this one public file is fetched over plain HTTP.
  - The **US call sign list** from the FCC, if you download it.
  - **Repeaters** (from version 2027.01.15) from hearham.com. The whole list is downloaded, so your location isn't sent.
  - **Satellite orbits** from celestrak.org, for Satellites and HamClock.
  - **Parks on the Air spots** from pota.app, for Spots.
  - **How-To Videos** loads its list and preview pictures from YouTube (youtube.com and
    img.youtube.com), and opens YouTube when you choose a video.
  - **Public Receivers** downloads the list of shared receivers from this website, and checks
    whether each one is online by briefly opening a connection to it, which shows that receiver
    your IP address.
  - **Internet Radio** searches the Radio Browser station directory (radio-browser.info, a free
    list kept by its community) when you browse or search. When you play a station from the
    directory, Waveline tells Radio Browser which station it was, as its guidelines ask, for its
    popularity ranking. No account or information about you is sent with it.
- **Internet radio stations** you play are streamed straight from the broadcaster's server, or
  from a stream address you entered (if that address is a playlist file, Waveline first downloads
  it to find the stream). That server sees your IP address like any website. Station logos load
  from the address the directory lists. Some stations stream over plain HTTP.
- **Links you tap** open the website or app they point to, under its own privacy policy.

Apart from these and Apple's own services described below (speech recognition and Siri), the
app makes no other network connections. Nothing is sent to the developer, to an advertiser
or to any analytics service.

## Location

Waveline uses your location only if you allow it: to work out satellite passes, to find your grid square, to
notice when you've travelled so it can offer local channels, and for Nearby in Internet Radio. You can type a
grid square instead. Your location is never sent to the developer. An approximate area is sent for
**Weather** and **Nearby**, and your saved home location is sent for **Open Shelters**, as described above. If you turn on PSK Reporter, your grid square is published there. If you
choose to send a position by APRS, it is public. A home grid you save in HamClock is kept
with your settings, so it syncs through your iCloud as described above, it's in backups that include
HamClock, and it can appear in logbook files you export.

## Logbook, backups and decoded pictures

Scheduled recordings and decoded pictures stay on your device unless you share or save them
elsewhere. A backup file can contain your memories, saved computers, logbook, study progress,
recording schedules and settings. Radio passwords are never in a backup. From version
2027.01.15, neither are Waveline Bridge pairing codes; a full backup made with an earlier version can include them. A full
backup does hold personal details and the connection settings for your radios and Waveline Bridge, so to give one to
someone else, make it with **For Sharing**. Backups and exported files go only where you choose to put them.

## Live Transcript and speech recognition

Live Transcript is off until you turn it on, and asks for Speech Recognition permission
first. It uses **Apple's speech recognition** to turn the radio audio you're listening to into
text. Where your device supports it, recognition happens entirely on your device. On devices
without on-device support, the audio is processed by Apple's speech service under
[Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

## Microphone

Waveline uses the microphone only when you choose one of these and allow it:

- The **CW Decoder**, set to Microphone, and Radio Messenger's **Audio Modem** listen for Morse or packet tones from
  a radio near you. The sound is processed on your device and isn't recorded or sent anywhere.
- **Rig Control** sends your voice to your own transceiver through your Waveline Bridge while you hold to talk. What
  you transmit on the air is public.
- **Waveline Bridge** on the Mac takes your transceiver's audio from its sound card and sends it to the devices
  you've paired. It isn't recorded.

## Apple Watch

The Apple Watch app talks only to Waveline on your paired iPhone, to show what's playing and
send your controls. It doesn't connect to anything else.

## Siri, Shortcuts and controls

Siri, Shortcuts and Control Center controls run Waveline's actions on your device. Apple
handles your voice requests under its own privacy policy. Waveline receives only the
resulting action, such as "start listening".

## Channel list import

Imported channel lists are files you choose. They're read on your device and never uploaded.

## Children's privacy

Waveline collects no personal information from anyone, including children under 13.

## Changes to this policy

If this policy changes, the updated version will be posted here with a new "Last updated"
date.

## Contact

Questions about privacy? Contact: **Eric@EricRogersTechnology.com**
