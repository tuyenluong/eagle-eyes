---
Creation_date: 2026-12-07 00:00
Modification_date: 2026-12-07
Indexes:
  - "[[security_and_network]]"
---

----

## Purpose

Define the network boundaries, credentials and access rules that cover the whole site: two machines, cameras, the message bus and the outbound notification path.

## Responsibilities

- Keep cameras on an isolated network with no route to the internet
- Authenticate every MQTT client with TLS and a separate account per service
- Enforce user login and role-based access in the [[VMS Client]]
- Enforce authorisation in [[VMS Service]], not in the client
- Keep recording disk access inside [[VMS Service]] only
- Allow outbound WAN traffic from one component only: [[Notification Service]]
- Store ONVIF credentials encrypted
- Handle faces and plates as personal data under Vietnamese law

## Inputs / outputs

- In: camera network traffic on the isolated VLAN, MQTT traffic from the rule engine and consumers, user logins from the VMS Client
- Out: RTSP pulls from cameras by [[Media Server]] only, MQTT events to consumers, HTTP range requests for playback, outbound messages to Zalo OA, FCM and SMTP

## Interfaces / tech choices

- Camera VLAN: no default gateway to the internet, no inbound ports from the WAN
- MQTT (Mosquitto): TLS on, one account per service, for example one for [[Rules Engine]] and another for [[VMS Service]]
- VMS Client to VMS Service: gRPC, authenticated with the logged-in user's identity
- Playback: HTTP range requests from VMS Service, no direct file access from the client
- ONVIF: a dedicated operator-level account on each camera, not the admin account; credentials encrypted at rest
- Clock: NTP for cameras, the VMS PC and the AI edge server (see [[Event Bus]] for why)

## Key design decisions

- Cameras sit on an isolated VLAN with no internet access, unchanged from the earlier design
- The notification service is the only component with outbound WAN access (Zalo OA, FCM, SMTP)
- The VMS PC and the AI edge server expose no inbound ports to the internet
- MQTT uses TLS with a separate account per service, so a compromised connector cannot publish as the rule engine
- The VMS Client has user login and role-based access control; authorisation is checked in VMS Service on every request
- The VMS Client never reads the recording volume directly. Disk permissions stay in one place (see [[Recorder]])
- ONVIF uses a dedicated operator-level camera account, so a leaked service credential does not grant admin rights on the camera
- Personal data (faces, plates) falls under Vietnam's Decree 13/2023/NĐ-CP. Measures:
  - Keep data on site
  - Post notices where cameras operate
  - Limit access to named roles
  - Agree a retention period per data type
  - Legal counsel to confirm the approach before go-live
- Not in v1: [[Edge Agent]] and its outbound-only mTLS link to a future multi-tenant control plane

## Open questions

- Exact retention period for event snapshots, clips and recordings under Decree 13/2023, and who signs off on it
- Whether notices and consent flows are required for each site type, or only for areas open to the public
- Role catalogue for the VMS Client: which roles exist and which actions each can perform
- How ONVIF credentials are rotated, and whether the key used for encryption is stored on the VMS PC or in an OS-protected store
- Whether the isolated camera VLAN needs a jump host for maintenance, and how that host is reached

## Links

- Upstream: [[CCTV Cameras]], [[Customer Site Overview]]
- Downstream: [[Media Server]], [[VMS Service]], [[VMS Client]], [[Notification Service]]
- Related: [[Event Bus]], [[Recorder]], [[Clip Store]], [[Local Config]], [[Edge Agent]]
