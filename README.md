# IPP — Independent Plug Protocol

**IPP is the language and philosophy of Plug Key.**  
It is not the USB. It is not the software. It is the insertion language.

Owner: LowC (Carlos Rodrigues) / Toolaid  
Device that speaks it: [Plug Key](https://github.com/xxlowcxx/PlugKey)

---

## What IPP is (idiot-proof)

IPP is a way of talking to a machine by plugging and unplugging a USB stick in a counted, timed pattern.

- You do not type a password for the language itself.
- You do not send a special file.
- You simply insert, hold, remove, and pause in a sequence the machine has been taught to recognize.
- One ordinary USB stick can therefore act as more than one key, open a vault, generate temporary keys, or trigger a recovery action — because the *pattern of plugs* is the command.

That is the whole idea. The stick is ordinary. The language is the key.

## Primitives

| Primitive | What you do |
|-----------|-------------|
| **INSERT** | Seat the stick |
| **HOLD** | Leave it seated for a measured time |
| **REMOVE** | Pull the stick |
| **GAP** | The time between events |
| **DOUBLE** | Remove and immediately reseat as one flip command (this creates the second identity) |
| **CADENCE** | A counted sequence of the above |

A command is a cadence, not a USB payload. Payloads can come later. The language starts in the hands.

## Why it exists

A host that requires two separate USB keys can be satisfied by one stick that changes identity through physical handling.  
An offline or compromised system can still see USB attach/detach. The hands are not on the disk image.  
IPP is how presence is spoken when normal authentication is unavailable.

## Evolution

IPP can gain new commands without a new stick. Old cadences stay valid. New cadences add modes (revival, emergency, confirm, vault, tempo).

Exact operational timings are per-operator and live outside this repository.

## Relationship to Plug Key

- **IPP** = the language and philosophy (this repo).
- **Plug Key** = the USB device and the runnable tool that currently speaks the daily 1/2/3 cadences plus the recovery packet (separate repo).

They stay separate identities. One does not absorb the other.

## Status

This page is the clear, public definition of IPP. The working implementation of the daily services lives in the Plug Key repository. Recovery cadences are defined with the device project and remain operator-local for timings.
