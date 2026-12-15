# JBL SDP-75

A Home Assistant custom integration for the JBL SDP-75 surround processor (Trinnov-based). Communicates over TCP on port 44100.

## Installation

### HACS (Custom Repository)

1. In HACS, go to **Integrations** > **Custom Repositories**
2. Add this repository URL and select **Integration** as the category
3. Install **JBL SDP-75**
4. Restart Home Assistant

### Manual

Copy `custom_components/jbl_sdp75/` into your Home Assistant `custom_components/` directory and restart.

## Setup

1. Go to **Settings** > **Devices & Services** > **Add Integration** > **JBL SDP-75**
2. Enter the hostname or IP address of your SDP-75

## Features

- Volume and mute control. The 0–100 % volume maps linearly onto −80 dB … +20 dB,
  the processor's own maximum, so 1 % = 1 dB and 100 % really is full volume (1.2.0;
  before that the top was 0 dB). `VOLUME_MIN_DB` / `VOLUME_MAX_DB` in `media_player.py`.
- **Power = the amplifiers, not the processor.** The SDP-75 stays on. Set
  **Amplifier power entity** in the integration options (Configure) to the
  media_player that powers the amps (the Villa Great Room's Crestron "AV
  Control"); turn_on/turn_off on the SDP-75 are then forwarded to it and the
  SDP-75's on/off state mirrors it. With no power entity set, power control is
  not offered at all (it used to be advertised and silently did nothing).
- Source/profile selection with live discovery
- Hide unwanted sources via integration options (Configure)
