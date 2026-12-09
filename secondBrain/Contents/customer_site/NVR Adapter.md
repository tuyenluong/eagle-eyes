---
Creation_date: 2026-12-10 00:34
Modification_date: 2026-12-10
Indexes:
  - "[[nvr_adapter]]"
  - "[[architecture_decisions]]"
---

----

## Purpose

Let the VMS run at a site that already owns a Dahua or Hikvision NVR, without throwing the NVR away.
The NVR Adapter is the one layer inside [[VMS Service]] that talks to an NVR. It is switched on only
when a camera's Recording Mode is NVR or Hybrid (D4, revised 2026-12-10; D20). The source of truth
for this design is the Miro architecture board, frame "Hỗ trợ 2 chế độ: có NVR / không NVR".

## Responsibilities

- Discover an NVR and import its channel list
- Map each NVR channel to a camera in our database (D7), and give MediaMTX the RTSP URI of each
  channel as that camera's source
- Search recordings by time and fetch a time window for playback and for clips
- Report NVR health: disks, channels online, and the clock offset between the NVR and the VMS PC
  (D16)
- Say when a channel is beyond the NVR's stream limit, so that camera is pulled straight from the
  camera instead

## Inputs / outputs

- In: NVR address and credentials (from environment variables or `dotnet user-secrets`, never from
  a committed file), the camera list from our database
- Out: channel → camera mapping, live RTSP URIs for [[Media Server]], recording search results and
  fetched fMP4 windows for the playback router (D12, amended) and for [[Clip Store]], health metrics
  for [[Observability]]

## Interfaces / tech choices

- One interface in `Core`, for example `INvrAdapter`: `DiscoverAsync`, `ListChannelsAsync`,
  `GetLiveUriAsync(channel)`, `FindRecordingsAsync(channel, from, to)`,
  `FetchWindowAsync(channel, from, to)` → a local fMP4 file, `GetHealthAsync()`
- **Default implementation: ONVIF.** Profile S for live (`GetProfiles`, `GetStreamUri`), Profile G for
  recording search and replay over RTSP. Works across vendors, but how much of Profile G an NVR
  really supports depends on model and firmware, so every model is tested before it is promised.
- **Optional plugins: vendor SDKs.** Dahua NetSDK; Hikvision HCNetSDK (native DLL, P/Invoke) or ISAPI
  (HTTP/XML). They do more than ONVIF: playback by time, disk state, channel state, NVR config. A
  plugin is enabled only where the customer has that vendor's NVR.
- Fetching a window uses `-c copy` like the Recorder, so the playback router serves it over the same
  HTTP range endpoint as our own segments.

## Key design decisions

- ONVIF first, SDK as a plugin. The SDKs carry their own licence terms, and whether we may
  redistribute them inside our installer is not checked yet (D20)
- The client never talks to the NVR. All NVR footage reaches the client through VMS Service (D12)
- Changing a camera's Recording Mode never touches the client, the AI side, or MQTT (D4)
- MediaMTX still pulls each NVR channel once and fans it out (D3). Channels beyond the NVR's stream
  limit are pulled from the camera directly, set per camera
- In Hybrid, pre-event clips come from our short ring of segments first and from the NVR only when
  the ring cannot be kept (D5h), because Profile G support is the least predictable part of an NVR

## Open questions

- Which NVR models answer Profile G search and replay well enough, measured on the hardware
- Whether the Dahua and Hikvision SDKs may be redistributed in the installer
- How much of the third stream an NVR re-serves; most NVRs re-serve main and sub only, so the AI's
  third stream likely comes straight from the camera at an NVR site
- How the NVR and our clocks are kept within the overlay's tolerance when the NVR has its own NTP
  setting

## Links

- Related: [[Architecture Decisions]], [[Recorder]], [[Clip Store]], [[Media Server]],
  [[VMS Service]], [[CCTV Cameras]]
