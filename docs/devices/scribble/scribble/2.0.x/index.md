# Scribble - Firmware 2.0.x

## Device Properties

Device properties define the capabilities of the hardware device for key hardware features and firmware according to this version.
An examples of hardware properties are the number of MIDI interfaces (made up of USB, standard MIDI IO, and Flexiports where applicable).
Most keys relate to firmware structure such as the maximum size of message stacks, the maximum size of names etc...

```json
{
    "family": "scribble",
    "model": "Scribble",
    "firmwareVersion": "2.0.0",
    "numPresets": 128,
    "numMidiInterfaces": 3,
    "midiInterfaces": [
        "midi1",
        "usbd",
        "ble"
    ],
    "features": {
        "usePsram": false,
        "useWifi": false,
        "useRtp": false,
        "useOta": false,
        "useLeds": false,
        "useToggleSwitches": false,
        "useLfo": false,
        "useUsbHost": false,
        "useAuxSwitch": false,
        "useAdcExp": false
    },
    "smartMessages": [
        0,
        1,
        2,
        3,
        4,
        5,
        6
    ],
    "globalSettings": {
        "numSwitches": 2,
        "numSwitchMessages": 8,
        "numCustomMessages": 8,
        "numBootMessages": 8,
        "numAuxSwitches": 0,
        "numAuxSwitchMessages": 0,
        "numExpMessages": 0,
        "numExpLadderMessages": 0
    },
    "presetSettings": {
        "numSwitches": 2,
        "numSwitchMessages": 8,
        "numPresetMessages": 8,
        "numCustomMessages": 8,
        "numLfoMessages": 0,
        "numAuxSwitches": 0,
        "numAuxSwitchMessages": 0,
        "numExpMessages": 0,
        "numExpLadderMessages": 0
    }
}
```

## Device Schema

The device schema defines the complete structure of `globalSettings` and `bankSettings` for this firmware version, including all available configuration keys, value types, constraints, and enumerated options.

```json
{
    "$schema": "http://json-schema.org/draft-07/schema#",
    "$id": "piratemidi:scribble:scribble:v2.0.x",
    "title": "Pirate MIDI Scribble Device API (v2.0.x)",
    "type": "object",
    "properties": {
        "deviceSettings": {
            "type": "object",
            "properties": {
                "deviceModel": {
                    "type": "string",
                    "description": "Model name, e.g. `Scribble`. Together with `hardwareVersion` it identifies which firmware belongs on the device."
                },
                "hardwareVersion": {
                    "type": "string",
                    "description": "Hardware version, `hw<major>.<revision>.<variant>`, e.g. `hw1.x.0`. `x` stands for any revision that needs no firmware change."
                },
                "firmwareVersion": {
                    "type": "string",
                    "description": "Running firmware version, semver without a leading `v`, e.g. `2.0.0`."
                },
                "uId": {
                    "type": "integer",
                    "description": "Unique device ID, derived from the chip's factory MAC address. Stable for the life of the device."
                },
                "deviceName": {
                    "type": "string",
                    "maxLength": 31,
                    "description": "User-set device name (same value as `globalSettings.deviceName`)."
                },
                "profileId": {
                    "type": "integer",
                    "description": "Editor profile ID stored on the device. The editor sets it by writing `globalSettings.profileId`; the firmware stores it and does not act on it."
                },
                "deviceTimestampUs": {
                    "type": "integer",
                    "minimum": 0,
                    "description": "Device uptime in microseconds when the reply was built. Lets a host measure latency against the device clock."
                }
            },
            "required": [
                "deviceModel",
                "hardwareVersion",
                "firmwareVersion",
                "uId",
                "deviceName",
                "profileId",
                "deviceTimestampUs"
            ],
            "additionalProperties": false,
            "description": "Device identity, returned by the `CHCK` command. Read-only."
        },
        "globalSettings": {
            "type": "object",
            "properties": {
                "deviceName": {
                    "type": "string",
                    "maxLength": 31,
                    "description": "Device name shown by the editor and returned in `CHCK`. `\"\"` (empty) means the default name."
                },
                "profileId": {
                    "type": "integer",
                    "description": "Write-only: sets the editor profile ID returned as `deviceSettings.profileId` in `CHCK`. Not included in `DREQ globalSettings`. The firmware stores it and does not act on it."
                },
                "currentBank": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 127,
                    "description": "Index (0-based) of the preset active when the settings were read. Read-only: ignored on write. The device always boots into `defaultPreset`."
                },
                "lightMode": {
                    "type": "string",
                    "enum": [
                        "light",
                        "dark"
                    ],
                    "description": "Display theme: `light` or `dark`."
                },
                "mainColour": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 16777215,
                    "description": "Main UI accent colour, as a plain integer: red × 65536 + green × 256 + blue (e.g. `16711680` = red). A preset can override it with `colourOverride`/`colour`."
                },
                "textColour": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 16777215,
                    "description": "Colour of the preset name and secondary text, as a plain integer: red × 65536 + green × 256 + blue (e.g. `16711680` = red). A preset can override it with `textColourOverride`/`textColour`."
                },
                "displayBrightness": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 100,
                    "description": "Display backlight brightness, in percent (0–100)."
                },
                "bootDelay": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 65535,
                    "description": "Milliseconds after power-on before the device sends its first MIDI, so slow-booting connected gear is ready. Time already spent booting counts toward it; a longer remaining delay shows a progress screen."
                },
                "midiChannel": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 17,
                    "description": "MIDI channel the device listens on for CC and PC: `0` = all channels (omni), `1`–`16` = that channel, `17` = off (ignore channel messages). Clock, SysEx and the Device API work regardless."
                },
                "globalBpm": {
                    "type": "number",
                    "minimum": 1,
                    "maximum": 300,
                    "description": "Tempo in BPM (1–300) used when `clockMode` is `global`."
                },
                "midiOutPortMode": {
                    "type": "string",
                    "enum": [
                        "typeA",
                        "typeB"
                    ],
                    "description": "Wiring of the TRS MIDI output: `typeA` or `typeB`, to match the connected device's TRS standard."
                },
                "clockMode": {
                    "type": "string",
                    "enum": [
                        "preset",
                        "external",
                        "global",
                        "off"
                    ],
                    "description": "MIDI clock source. `preset`: the active preset's `bpm`. `global`: `globalBpm`. `external`: follow incoming MIDI clock. `off`: no clock."
                },
                "clockDisplayType": {
                    "type": "string",
                    "enum": [
                        "bpm",
                        "ms",
                        "indicator"
                    ],
                    "description": "How tempo is shown on screen: `bpm`, `ms` (beat length in milliseconds) or `indicator`. `indicator` currently only hides the tempo readout; the beat indicator itself is not implemented yet."
                },
                "pcBankOutputs": {
                    "$ref": "#/$defs/interfaceValues",
                    "description": "Per interface: the MIDI channel (`1`–`16`) on which a Program Change with the preset number is sent whenever the preset changes. `0` = don't send on that interface."
                },
                "midi1ThruHandles": {
                    "$ref": "#/$defs/interfaceFlags",
                    "description": "MIDI thru from the TRS MIDI input: `true` for each interface that receives a copy of incoming TRS MIDI."
                },
                "usbdThruHandles": {
                    "$ref": "#/$defs/interfaceFlags",
                    "description": "MIDI thru from USB (device port): `true` for each interface that receives a copy of MIDI arriving from the USB host."
                },
                "bleThruHandles": {
                    "$ref": "#/$defs/interfaceFlags",
                    "description": "MIDI thru from Bluetooth MIDI: `true` for each interface that receives a copy of incoming BLE MIDI."
                },
                "midiClockOutHandles": {
                    "$ref": "#/$defs/interfaceFlags",
                    "description": "`true` for each interface that MIDI clock is sent out on. Clock is only generated when `clockMode` is `preset` or `global`."
                },
                "switches": {
                    "type": "array",
                    "items": {
                        "type": "object",
                        "properties": {
                            "mode": {
                                "type": "string",
                                "enum": [
                                    "presetUp",
                                    "presetDown",
                                    "momentary",
                                    "toggle",
                                    "tapTempo"
                                ],
                                "description": "What the switch does. `presetUp`/`presetDown`: change preset. `momentary`: on while held. `toggle`: flips on/off on each short click (released before the 1.5 s hold time); there is no LED feedback of the toggle state on Scribble. `tapTempo`: tap to set the tempo (only when `clockMode` is `global` or `preset`). On and off messages are sent in every mode except `tapTempo`; hold messages are sent in every mode."
                            },
                            "onMessages": {
                                "type": "object",
                                "properties": {
                                    "numMessages": {
                                        "type": "integer",
                                        "minimum": 0,
                                        "maximum": 8,
                                        "description": "Count of messages in use in `messages`."
                                    },
                                    "messages": {
                                        "type": "array",
                                        "items": {
                                            "$ref": "#/$defs/messageItem"
                                        },
                                        "maxItems": 8,
                                        "description": "The messages, sent in order. Only the first `numMessages` are used."
                                    }
                                },
                                "required": [
                                    "numMessages",
                                    "messages"
                                ],
                                "additionalProperties": false,
                                "description": "Sent when the switch turns on: on press (momentary, presetUp, presetDown), or on the click that turns a toggle on. If the preset's `defaultState` is `true`, momentary/presetUp/presetDown are inverted: these are sent on release."
                            },
                            "offMessages": {
                                "type": "object",
                                "properties": {
                                    "numMessages": {
                                        "type": "integer",
                                        "minimum": 0,
                                        "maximum": 8,
                                        "description": "Count of messages in use in `messages`."
                                    },
                                    "messages": {
                                        "type": "array",
                                        "items": {
                                            "$ref": "#/$defs/messageItem"
                                        },
                                        "maxItems": 8,
                                        "description": "The messages, sent in order. Only the first `numMessages` are used."
                                    }
                                },
                                "required": [
                                    "numMessages",
                                    "messages"
                                ],
                                "additionalProperties": false,
                                "description": "Sent when the switch turns off: on release (momentary, presetUp, presetDown), or on the click that turns a toggle off. If the preset's `defaultState` is `true`, momentary/presetUp/presetDown are inverted: these are sent on press."
                            },
                            "holdMessages": {
                                "type": "object",
                                "properties": {
                                    "numMessages": {
                                        "type": "integer",
                                        "minimum": 0,
                                        "maximum": 8,
                                        "description": "Count of messages in use in `messages`."
                                    },
                                    "messages": {
                                        "type": "array",
                                        "items": {
                                            "$ref": "#/$defs/messageItem"
                                        },
                                        "maxItems": 8,
                                        "description": "The messages, sent in order. Only the first `numMessages` are used."
                                    }
                                },
                                "required": [
                                    "numMessages",
                                    "messages"
                                ],
                                "additionalProperties": false,
                                "description": "Sent once when the switch is held for 1.5 s (long press)."
                            }
                        },
                        "required": [
                            "mode",
                            "onMessages",
                            "offMessages",
                            "holdMessages"
                        ],
                        "additionalProperties": false
                    },
                    "maxItems": 2,
                    "description": "One entry per footswitch, in order. Sets the switch mode and the global message stacks. A switch's global messages are sent before the active preset's messages for the same action."
                },
                "customMessages": {
                    "type": "object",
                    "properties": {
                        "numMessages": {
                            "type": "integer",
                            "minimum": 0,
                            "maximum": 8,
                            "description": "Count of messages in use in `messages`."
                        },
                        "messages": {
                            "type": "array",
                            "items": {
                                "$ref": "#/$defs/messageItem"
                            },
                            "maxItems": 8,
                            "description": "The messages, sent in order. Only the first `numMessages` are used."
                        }
                    },
                    "required": [
                        "numMessages",
                        "messages"
                    ],
                    "additionalProperties": false,
                    "description": "Global custom message stack, sent when the device receives a CC numbered `globalCustomMessagesCC` on its listen channel."
                },
                "bootMessages": {
                    "type": "object",
                    "properties": {
                        "numMessages": {
                            "type": "integer",
                            "minimum": 0,
                            "maximum": 8,
                            "description": "Count of messages in use in `messages`."
                        },
                        "messages": {
                            "type": "array",
                            "items": {
                                "$ref": "#/$defs/messageItem"
                            },
                            "maxItems": 8,
                            "description": "The messages, sent in order. Only the first `numMessages` are used."
                        }
                    },
                    "required": [
                        "numMessages",
                        "messages"
                    ],
                    "additionalProperties": false,
                    "description": "Sent once at power-on, after `bootDelay` and the boot preset have been applied."
                },
                "presetUpCC": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 127,
                    "description": "Incoming CC number (any value) that selects the next preset."
                },
                "presetDownCC": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 127,
                    "description": "Incoming CC number (any value) that selects the previous preset."
                },
                "goToPresetCC": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 127,
                    "description": "Incoming CC number whose value (0–127) selects that preset."
                },
                "globalCustomMessagesCC": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 127,
                    "description": "Incoming CC number (any value) that sends the global `customMessages` stack."
                },
                "presetCustomMessagesCC": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 127,
                    "description": "Incoming CC number (any value) that sends the active preset's `customMessages` stack."
                },
                "bleEnabled": {
                    "type": "boolean",
                    "description": "Turns Bluetooth MIDI on or off."
                },
                "usbDeviceName": {
                    "type": "string",
                    "maxLength": 32,
                    "description": "Name the device reports over USB MIDI, up to 32 characters. `\"\"` (empty) means the default name."
                },
                "bleAdvName": {
                    "type": "string",
                    "maxLength": 11,
                    "description": "Short name sent in Bluetooth advertising packets (what a scan shows first), up to 11 characters. `\"\"` (empty) means the default name."
                },
                "bleDeviceName": {
                    "type": "string",
                    "maxLength": 23,
                    "description": "Full Bluetooth device name, read by a host after it connects, up to 23 characters. `\"\"` (empty) means the default name."
                },
                "bleRole": {
                    "type": "string",
                    "enum": [
                        "peripheral",
                        "central"
                    ],
                    "description": "Bluetooth MIDI role. `peripheral`: a computer, phone or tablet connects to the device. `central`: the device connects to Bluetooth MIDI devices itself (see `bleCentral`)."
                },
                "petalSongControl": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 127,
                    "description": "CC number reserved for Petal song control. On the device's MIDI channel it goes only to Petal and is not passed thru; on other channels it is an ordinary CC."
                },
                "petalSongNavigation": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 127,
                    "description": "CC number reserved for Petal song navigation. On the device's MIDI channel it goes only to Petal and is not passed thru; on other channels it is an ordinary CC."
                },
                "bleCentral": {
                    "type": "object",
                    "properties": {
                        "exclusive": {
                            "type": "boolean",
                            "description": "`true`: connect only to devices whose advertised name matches an entry in `names`. `false`: also connect to any device advertising the Bluetooth MIDI service. Devices that don't advertise that service are only reached through `names`."
                        },
                        "names": {
                            "type": "array",
                            "items": {
                                "type": "string",
                                "maxLength": 29
                            },
                            "maxItems": 12,
                            "description": "Advertised Bluetooth device names to connect to in central mode: up to 12 names of up to 29 characters each."
                        }
                    },
                    "required": [
                        "exclusive",
                        "names"
                    ],
                    "additionalProperties": false,
                    "description": "Bluetooth central-mode options. Used only when `bleRole` is `central`."
                },
                "ledBrightness": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 100,
                    "description": "Switch LED brightness, in percent. Stored on every model; has no effect on models without LEDs."
                },
                "rotateDisplay": {
                    "type": "boolean",
                    "description": "`true` rotates the display 180° and swaps the two switches to match."
                },
                "sendDefaultSwitchMessages": {
                    "type": "boolean",
                    "description": "`true`: on every preset change, switches in `momentary` or `toggle` mode send their on or off messages to match the preset's `defaultState`."
                },
                "defaultPreset": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 127,
                    "description": "Index (0-based) of the preset the device boots into."
                },
                "minPresetNav": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 127,
                    "description": "Lowest preset index (0-based) reached by preset up/down. Navigation wraps between `minPresetNav` and `maxPresetNav`."
                },
                "maxPresetNav": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 127,
                    "description": "Highest preset index (0-based) reached by preset up/down. Navigation wraps between `minPresetNav` and `maxPresetNav`."
                },
                "usbMode": {
                    "type": "string",
                    "enum": [
                        "device",
                        "host"
                    ],
                    "description": "USB port role: `device` (connects to a computer) or `host` (connects to a USB MIDI device). Applies only to models with USB host support. A computer detected on the port at power-on always forces `device`."
                },
                "zeroIndexBanks": {
                    "type": "boolean",
                    "description": "`true`: preset numbers on screen start at 0. `false`: they start at 1. Display only; the API always uses 0-based indexes."
                },
                "midiValueDisplay": {
                    "type": "string",
                    "enum": [
                        "none",
                        "bar",
                        "barPercent",
                        "barValue",
                        "percentOnly",
                        "valueOnly"
                    ],
                    "description": "Default on-screen display of the value of incoming CC `midiValueDisplayCC`: `none`, `bar`, `barPercent`, `barValue`, `percentOnly` or `valueOnly`. A preset can override it."
                },
                "midiValueDisplayCC": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 127,
                    "description": "CC number whose incoming value is shown on screen by `midiValueDisplay`."
                },
                "uiMode": {
                    "type": "string",
                    "enum": [
                        "standard",
                        "presetScroll",
                        "kemperPlayer"
                    ],
                    "description": "Main screen layout. `standard`: current preset. `presetScroll`: current preset with the previous and next ones. `kemperPlayer`: Kemper Profiler Player view."
                },
                "tapTempoQuant": {
                    "type": "string",
                    "enum": [
                        "none",
                        "0.2",
                        "0.5",
                        "1",
                        "5"
                    ],
                    "description": "Rounds a tapped tempo to a step, in BPM: `none`, `0.2`, `0.5`, `1` or `5`. `0.2` rounds up to the next step; the others round to the nearest step."
                }
            },
            "required": [
                "deviceName",
                "currentBank",
                "lightMode",
                "mainColour",
                "textColour",
                "displayBrightness",
                "bootDelay",
                "midiChannel",
                "globalBpm",
                "midiOutPortMode",
                "clockMode",
                "clockDisplayType",
                "pcBankOutputs",
                "midi1ThruHandles",
                "usbdThruHandles",
                "bleThruHandles",
                "midiClockOutHandles",
                "switches",
                "customMessages",
                "bootMessages",
                "presetUpCC",
                "presetDownCC",
                "goToPresetCC",
                "globalCustomMessagesCC",
                "presetCustomMessagesCC",
                "bleEnabled",
                "usbDeviceName",
                "bleAdvName",
                "bleDeviceName",
                "bleRole",
                "petalSongControl",
                "petalSongNavigation",
                "bleCentral",
                "ledBrightness",
                "rotateDisplay",
                "sendDefaultSwitchMessages",
                "defaultPreset",
                "minPresetNav",
                "maxPresetNav",
                "usbMode",
                "zeroIndexBanks",
                "midiValueDisplay",
                "midiValueDisplayCC",
                "uiMode",
                "tapTempoQuant"
            ],
            "additionalProperties": false,
            "description": "Settings shared by every preset. Read with `DREQ globalSettings`, write with `DTXR globalSettings`. Only keys present and valid are written. Changes are saved immediately and take effect after the device restarts."
        },
        "bankSettings": {
            "type": "array",
            "maxItems": 128,
            "items": {
                "type": "object",
                "properties": {
                    "bankId": {
                        "type": "integer",
                        "description": "Preset ID for the editor's own tracking. The firmware stores it and does not act on it."
                    },
                    "bankName": {
                        "type": "string",
                        "maxLength": 16,
                        "description": "Preset name (primary text on screen)."
                    },
                    "secondaryText": {
                        "type": "string",
                        "maxLength": 16,
                        "description": "Second line of text shown under the preset name."
                    },
                    "colourOverride": {
                        "type": "boolean",
                        "description": "`true`: this preset uses `colour` instead of the global `mainColour`."
                    },
                    "colour": {
                        "type": "integer",
                        "minimum": 0,
                        "maximum": 16777215,
                        "description": "This preset's UI accent colour, as a plain integer: red × 65536 + green × 256 + blue (e.g. `16711680` = red). Used when `colourOverride` is `true`."
                    },
                    "textColourOverride": {
                        "type": "boolean",
                        "description": "`true`: this preset uses `textColour` instead of the global `textColour`."
                    },
                    "textColour": {
                        "type": "integer",
                        "minimum": 0,
                        "maximum": 16777215,
                        "description": "This preset's text colour, as a plain integer: red × 65536 + green × 256 + blue (e.g. `16711680` = red). Used when `textColourOverride` is `true`."
                    },
                    "bpm": {
                        "type": "number",
                        "minimum": 1,
                        "maximum": 300,
                        "description": "This preset's tempo in BPM (1–300), used when the global `clockMode` is `preset`."
                    },
                    "switches": {
                        "type": "array",
                        "items": {
                            "type": "object",
                            "properties": {
                                "onMessages": {
                                    "type": "object",
                                    "properties": {
                                        "numMessages": {
                                            "type": "integer",
                                            "minimum": 0,
                                            "maximum": 8,
                                            "description": "Count of messages in use in `messages`."
                                        },
                                        "messages": {
                                            "type": "array",
                                            "items": {
                                                "$ref": "#/$defs/messageItem"
                                            },
                                            "maxItems": 8,
                                            "description": "The messages, sent in order. Only the first `numMessages` are used."
                                        }
                                    },
                                    "required": [
                                        "numMessages",
                                        "messages"
                                    ],
                                    "additionalProperties": false,
                                    "description": "Sent when the switch turns on in this preset (after the global `onMessages`)."
                                },
                                "offMessages": {
                                    "type": "object",
                                    "properties": {
                                        "numMessages": {
                                            "type": "integer",
                                            "minimum": 0,
                                            "maximum": 8,
                                            "description": "Count of messages in use in `messages`."
                                        },
                                        "messages": {
                                            "type": "array",
                                            "items": {
                                                "$ref": "#/$defs/messageItem"
                                            },
                                            "maxItems": 8,
                                            "description": "The messages, sent in order. Only the first `numMessages` are used."
                                        }
                                    },
                                    "required": [
                                        "numMessages",
                                        "messages"
                                    ],
                                    "additionalProperties": false,
                                    "description": "Sent when the switch turns off in this preset (after the global `offMessages`)."
                                },
                                "holdMessages": {
                                    "type": "object",
                                    "properties": {
                                        "numMessages": {
                                            "type": "integer",
                                            "minimum": 0,
                                            "maximum": 8,
                                            "description": "Count of messages in use in `messages`."
                                        },
                                        "messages": {
                                            "type": "array",
                                            "items": {
                                                "$ref": "#/$defs/messageItem"
                                            },
                                            "maxItems": 8,
                                            "description": "The messages, sent in order. Only the first `numMessages` are used."
                                        }
                                    },
                                    "required": [
                                        "numMessages",
                                        "messages"
                                    ],
                                    "additionalProperties": false,
                                    "description": "Sent when the switch is held for 1.5 s in this preset (after the global `holdMessages`)."
                                },
                                "defaultState": {
                                    "type": "boolean",
                                    "description": "State the switch takes when this preset loads: `true` = on. For `toggle` this is the starting state. For `momentary`, `presetUp` and `presetDown`, `true` inverts the switch: press sends the off messages and release sends the on messages. See `globalSettings.sendDefaultSwitchMessages`."
                                }
                            },
                            "required": [
                                "onMessages",
                                "offMessages",
                                "holdMessages",
                                "defaultState"
                            ],
                            "additionalProperties": false
                        },
                        "maxItems": 2,
                        "description": "One entry per footswitch, in order. This preset's message stacks for each switch, sent after the switch's global messages."
                    },
                    "customMessages": {
                        "type": "object",
                        "properties": {
                            "numMessages": {
                                "type": "integer",
                                "minimum": 0,
                                "maximum": 8,
                                "description": "Count of messages in use in `messages`."
                            },
                            "messages": {
                                "type": "array",
                                "items": {
                                    "$ref": "#/$defs/messageItem"
                                },
                                "maxItems": 8,
                                "description": "The messages, sent in order. Only the first `numMessages` are used."
                            }
                        },
                        "required": [
                            "numMessages",
                            "messages"
                        ],
                        "additionalProperties": false,
                        "description": "This preset's custom message stack, sent when the device receives a CC numbered `presetCustomMessagesCC` while the preset is active."
                    },
                    "presetMessages": {
                        "type": "object",
                        "properties": {
                            "numMessages": {
                                "type": "integer",
                                "minimum": 0,
                                "maximum": 8,
                                "description": "Count of messages in use in `messages`."
                            },
                            "messages": {
                                "type": "array",
                                "items": {
                                    "$ref": "#/$defs/messageItem"
                                },
                                "maxItems": 8,
                                "description": "The messages, sent in order. Only the first `numMessages` are used."
                            }
                        },
                        "required": [
                            "numMessages",
                            "messages"
                        ],
                        "additionalProperties": false,
                        "description": "Sent every time this preset is selected, after any `pcBankOutputs` Program Changes."
                    },
                    "midiValueDisplayOverride": {
                        "type": "boolean",
                        "description": "`true`: this preset uses its own `midiValueDisplay` and `midiValueDisplayCC` instead of the global ones. Use a CC different from the global `midiValueDisplayCC`: if they match, the value is not shown at all."
                    },
                    "midiValueDisplay": {
                        "type": "string",
                        "enum": [
                            "none",
                            "bar",
                            "barPercent",
                            "barValue",
                            "percentOnly",
                            "valueOnly"
                        ],
                        "description": "This preset's on-screen CC value display (same options as the global setting). Used when `midiValueDisplayOverride` is `true`."
                    },
                    "midiValueDisplayCC": {
                        "type": "integer",
                        "minimum": 0,
                        "maximum": 127,
                        "description": "CC number shown by this preset's `midiValueDisplay`. Used when `midiValueDisplayOverride` is `true`."
                    }
                },
                "required": [
                    "bankId",
                    "bankName",
                    "secondaryText",
                    "colourOverride",
                    "colour",
                    "textColourOverride",
                    "textColour",
                    "bpm",
                    "switches",
                    "customMessages",
                    "presetMessages",
                    "midiValueDisplayOverride",
                    "midiValueDisplay",
                    "midiValueDisplayCC"
                ],
                "additionalProperties": false
            },
            "description": "One preset. Read with `DREQ bankSettings,<index>`, write with `DTXR bankSettings,<index>` (index 0-based). Only keys present and valid are written. A write takes effect immediately but is not saved: send CTRL `savePreset` (or `savePresets`) afterwards, or the change is lost at the next restart."
        }
    },
    "required": [
        "deviceSettings",
        "globalSettings",
        "bankSettings"
    ],
    "additionalProperties": false,
    "$defs": {
        "interfaceFlags": {
            "type": "object",
            "properties": {
                "midi1": {
                    "type": "boolean",
                    "description": "TRS MIDI port."
                },
                "usbd": {
                    "type": "boolean",
                    "description": "USB MIDI, device port (connected to a computer)."
                },
                "ble": {
                    "type": "boolean",
                    "description": "Bluetooth MIDI."
                }
            },
            "required": [
                "midi1",
                "usbd",
                "ble"
            ],
            "additionalProperties": false,
            "description": "One boolean per MIDI interface of this model."
        },
        "interfaceValues": {
            "type": "object",
            "properties": {
                "midi1": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 16,
                    "description": "TRS MIDI port."
                },
                "usbd": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 16,
                    "description": "USB MIDI, device port."
                },
                "ble": {
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 16,
                    "description": "Bluetooth MIDI."
                }
            },
            "required": [
                "midi1",
                "usbd",
                "ble"
            ],
            "additionalProperties": false,
            "description": "One MIDI channel per interface of this model: `1`–`16`, or `0` for none."
        },
        "messageItem": {
            "oneOf": [
                {
                    "type": "object",
                    "properties": {
                        "statusByte": {
                            "type": "integer",
                            "minimum": 128,
                            "maximum": 255,
                            "description": "MIDI status byte as a plain integer, with the channel in its low 4 bits (e.g. `176` = CC on channel 1, `192` = Program Change on channel 1)."
                        },
                        "dataByte1": {
                            "type": "integer",
                            "minimum": 0,
                            "maximum": 127,
                            "description": "First MIDI data byte (e.g. CC number or program)."
                        },
                        "dataByte2": {
                            "type": "integer",
                            "minimum": 0,
                            "maximum": 127,
                            "description": "Second MIDI data byte (e.g. CC value). Ignored by two-byte messages such as Program Change."
                        },
                        "outputs": {
                            "$ref": "#/$defs/interfaceFlags",
                            "description": "Interfaces the message is sent on."
                        },
                        "id": {
                            "type": "integer",
                            "description": "Editor handle for keeping this message in sync. The firmware stores it and does not act on it."
                        }
                    },
                    "required": [
                        "statusByte",
                        "dataByte1",
                        "dataByte2",
                        "outputs",
                        "id"
                    ],
                    "additionalProperties": false,
                    "description": "Standard MIDI message."
                },
                {
                    "type": "object",
                    "properties": {
                        "statusByte": {
                            "type": "integer",
                            "minimum": 0,
                            "maximum": 127,
                            "enum": [
                                0,
                                1,
                                2,
                                3,
                                4,
                                5,
                                6
                            ],
                            "description": "Smart Message type. Values: 0 = Block Delay; 1 = Send Current Preset; 2 = Set Tempo; 3 = Change Tempo; 4 = Preset Down; 5 = Preset Up; 6 = Go To Preset."
                        },
                        "dataByte1": {
                            "type": "integer",
                            "minimum": 0,
                            "maximum": 255,
                            "description": "First parameter; meaning depends on the Smart Message type."
                        },
                        "dataByte2": {
                            "type": "integer",
                            "minimum": 0,
                            "maximum": 255,
                            "description": "Second parameter; meaning depends on the Smart Message type."
                        },
                        "outputs": {
                            "$ref": "#/$defs/interfaceFlags",
                            "description": "Interfaces used by Smart Messages that send MIDI. Optional."
                        },
                        "id": {
                            "type": "integer",
                            "description": "Editor handle for keeping this message in sync. The firmware stores it and does not act on it."
                        }
                    },
                    "required": [
                        "statusByte",
                        "dataByte1",
                        "dataByte2",
                        "id"
                    ],
                    "additionalProperties": false,
                    "description": "Smart Message: a device action rather than MIDI. Field meanings per type are in the Smart Messages catalogue."
                }
            ],
            "description": "One stored message: either a standard MIDI message or a Smart Message (a device action). `statusByte` tells them apart: 128–255 is MIDI, 0–127 is a Smart Message type."
        }
    }
}
```

## Smart Messages

A message item whose `statusByte` is 0–127 is a Smart Message: a device action instead of MIDI. `statusByte` selects the action; the list under each says what `outputs`, `dataByte1` and `dataByte2` mean for it. Fields not listed are ignored.

### 0: Block Delay

Inserts a blocking delay before the next message in the stack.

- `dataByte1` (0–255): Delay time 0–2550 ms in 10 ms increments (8-bit value, ×10 internally).

### 1: Send Current Preset

Sends a Program Change message for the currently active preset.

- `outputs`: MIDI outputs to send on.
- `dataByte1` (1–16): MIDI channel to send on.

### 2: Set Tempo

Sets the current tempo (global or preset, per `clockMode`). Ignored when `clockMode` is not `global` or `preset`.

- `dataByte1` (0–255): Low byte of the tempo ×10 (`dataByte2` × 256 + `dataByte1` = BPM × 10). The tempo is truncated to whole BPM, e.g. `1205` sets 120 BPM.
- `dataByte2` (0–255): High byte of the tempo ×10.

### 3: Change Tempo

Changes the current tempo by a signed amount.

- `dataByte1` (0–255): Low byte of a 16-bit signed adjustment; combined with data2 and applied ×10 (0.1 BPM resolution).
- `dataByte2` (0–255): High byte of the 16-bit signed adjustment.

### 4: Preset Down

Selects the previous preset.


### 5: Preset Up

Selects the next preset.


### 6: Go To Preset

Jumps to a specific preset.

- `dataByte1` (0–127): Preset index to go to.

## Templates

Starter templates for this device and firmware version. Load into the editor or transfer manually to your device using the `DTXR` command as described in the [Protocol Overview](../../../../Device-API/index.md).

{{ render_templates() }}
