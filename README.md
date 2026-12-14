# mei-manifest

MOOS-IvP manifest set for the MOOS External Interface (MEI) suite, for the
moos-ivp.org software pages. The format follows *Overview of Manifests*
(M. Benjamin, MIT, 2018), online at https://oceanai.mit.edu/moos-ivp/pmwiki/pmwiki.php?n=Memo.Manifests.

## Layout

```
manifests/
├── mei.gfs                 organization group: MOOS External Interface
├── mei_<package>.gfs       one group manifest per MEI package (6)
├── <module>.mfs            one manifest per app or library (18)
└── mei.loc                 lines-of-code stats (sloccount)
```

| Group (`.gfs`) | Modules (`.mfs`) |
|---|---|
| `mei_gateway.gfs` | iMOOSGateway, iMOOSClient, lib_gateway_protobuf, gateway_clients, lib_gateway_tcp |
| `mei_mavlink.gfs` | iMavlinkBridge |
| `mei_api.gfs` | iC2Gateway, lib_c2_protobuf, lib_c2_framing, c2_web, lib_posix_comms |
| `mei_tak.gfs` | iTAKBridge, lib_tak_protobuf, UMVTool, lib_posix_comms |
| `mei_dds.gfs` | pDDSBridge |
| `mei_agent.gfs` | pAgent, c2agent, agent_core |

## Validate

From a MOOS-IvP install, including the MOOS-IvP manifests so its libraries
(`lib_MOOS`, `lib_mbutil`, ...) count as known:

```bash
cd manifests
manifest_test *.mfs *.gfs *.loc ~/moos-ivp/manifests/*.mfs --all \
  --ignore_libs=MOOSGeodesy:fastdds:fastcdr:pymoos2:PyYAML:ATAK-CIV-SDK
```

## Updating

- `borndate` (YYMMDD) is the date of the module's first commit.
- `depends` follows each module's CMake link line.
- `tlo_ref` names the MIT TLO case for the module's package: Gateway 27027,
  MAVLink 27655, Team Awareness Kit 27656, API 27657, AI Agent 27703.
  MEI: DDS, lib_posix_comms and lib_gateway_tcp have none yet. Needs a
  MOOS-IvP `manifest_test` from 2026-12-13 or later, which accepts the key.
- `mei.loc` totals every language with `sloccount`, plus `.proto` lines,
  which sloccount skips. The web C2's browser JavaScript is not counted.
  Rerun it after large changes.

## Contact

Michael DeFilippo (mikedef@mit.edu). Licensing: MIT Technology Licensing
Office (tlo@mit.edu).
