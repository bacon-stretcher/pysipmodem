# SIP Modem Project Plan

## Overview
This project aims to create a software-based SIP modem in Python. It will present a virtual serial interface that accepts standard AT commands, translates these into SIP signaling to establish calls over an IP network, and processes data using either standard ITU audio modulation (for legacy compatibility) or a custom "no-analog" codec bypass for direct digital communication between two instances of this modem.

## Phase 1: Architecture & Technology Selection
*   **Virtual Serial Port (VSP):** Implement a pseudo-terminal (pty) interface on Linux so that standard terminal emulators (like Minicom or PuTTY) can connect to the modem as if it were a physical `/dev/tty` device.
*   **SIP / RTP Stack:** Select a Python SIP/RTP library. Options include wrapping a robust C library like `pjsip` (using Python bindings) or using asynchronous pure-Python libraries (e.g., `aiosip` combined with an RTP handling library).
*   **DSP / Modulation Engine:** Since implementing complex ITU standards (V.34, V.90, etc.) in pure Python is likely too computationally intensive and latency-sensitive, this project will plan to wrap an existing C DSP library such as `spandsp` using `ctypes` or `cffi`.
*   **Bypass Protocol Design:** Design the "no-analog" bypass mechanism. This will involve defining custom SDP (Session Description Protocol) attributes to negotiate a direct data channel (e.g., over a custom RTP payload or a separate TCP/UDP stream) when both endpoints support it.

## Phase 2: Core Infrastructure & AT Command Set
*   **VSP Implementation:** Set up the virtual serial port and basic character echoing.
*   **AT Command Parser:**
    *   Implement state machine for Command Mode and Data Mode.
    *   Support standard Hayes commands (e.g., `ATZ` for reset, `ATD` for dial, `ATA` for answer, `ATH` for hangup).
    *   Support escape sequence (`+++`) to switch from Data back to Command mode.
    *   Implement S-registers for configuration (e.g., auto-answer rings, escape character).
*   **SIP Signaling Integration:**
    *   Map `ATD<number>` to a SIP `INVITE`.
    *   Map `ATA` to answering an incoming SIP call (sending `200 OK`).
    *   Map `ATH` to SIP `BYE`.
    *   Handle incoming SIP `INVITE` by sending `RING` to the terminal.

## Phase 3: "No-Analog" Codec Bypass
*   **SDP Negotiation:** Modify the SIP `INVITE` to include a custom media format in the SDP (e.g., `a=rtpmap:110 MODEM-BYPASS/8000`).
*   **Data Transport:** If the called party accepts the bypass format, route the raw serial data directly into network packets (e.g., RTP with the custom payload type) without any DSP processing.
*   **Fallback Mechanism:** If the remote party rejects the bypass format (e.g., it's a standard VoIP gateway), gracefully fall back to G.711 audio and standard analog modulation.

## Phase 4: Analog Emulation (ITU Standards)
*   **DSP Integration:** Integrate the `spandsp` (or equivalent) library to handle audio encoding/decoding.
*   **Audio Routing:** Route G.711 audio from the RTP stream into the DSP engine, and take the DSP engine's audio output and send it over RTP.
*   **Handshake & Modulation:** Implement support for negotiating ITU standards:
    *   Low speed: Bell 103, V.21
    *   Medium speed: V.22bis
    *   High speed: V.32bis, V.34 (and potentially V.90/V.92 if supported by the underlying DSP library).

## Phase 5: Testing & Refinement
*   **Unit Tests:** Automate testing of the AT command parser and state machine.
*   **Bypass Testing:** Test communication between two local instances of the modem to verify the "no-analog" data transfer is lossless and handles latency properly.
*   **Analog Interoperability:** Connect the modem via a local SIP PBX (like Asterisk or FreeSWITCH) to a physical ATA (Analog Telephone Adapter) connected to a real hardware modem. Verify handshake and data transfer at various baud rates.
*   **Tuning:** Optimize latency and buffer sizes, which are critical for standard modem handshakes over VoIP.

## Phase 6: Documentation & Release
*   **User Manual:** Document the supported AT commands, SIP configuration, and deployment steps.
*   **Containerization:** Provide a Dockerfile or deployment script for easy setup of dependencies (especially the DSP C libraries).
