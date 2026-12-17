 <div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:CC0000,100:892CA0&height=220&section=header&text=Podman&fontSize=65&fontColor=FFFFFF&desc=Container%20Storage%20%26%20Reliability&descAlignY=75" width="100%"/>

<img src="https://raw.githubusercontent.com/containers/container-libs/main/common/logos/podman-logo-full-vert.png" width="170"/>

# Open Source Contribution

### Invar Gervi | Red Hat Ecosystem

![Red Hat](https://img.shields.io/badge/Red_Hat-Ecosystem-CC0000?style=for-the-badge&logo=redhat)
![Podman](https://img.shields.io/badge/Podman-Containers-892CA0?style=for-the-badge&logo=podman)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![DevOps](https://img.shields.io/badge/DevOps-0078D4?style=for-the-badge)

![Tests](https://img.shields.io/badge/Local_Tests-1%2F1_Passed-success?style=flat-square)
![DCO](https://img.shields.io/badge/DCO-Signed-success?style=flat-square)
![Status](https://img.shields.io/badge/Upstream-Pending-orange?style=flat-square)

</div>

---

## Contribution Overview

A regression test for bind volume data persistence
in the Podman container engine.

The test verifies that existing host data remains
accessible after removing and recreating a bind-backed
named volume.

## Engineering Workflow

```mermaid
flowchart LR
    A[Issue Analysis] --> B[Coverage Analysis]
    B --> C[Manual Validation]
    C --> D[Regression Test]
    D --> E[Local Validation]
    E --> F[Upstream Review Pending]

    style A fill:#CC0000,color:#fff
    style B fill:#892CA0,color:#fff
    style C fill:#892CA0,color:#fff
    style D fill:#892CA0,color:#fff
    style E fill:#238636,color:#fff
```

## Regression Test

```mermaid
flowchart TD
    A[Host Directory] --> B[Create Bind Volume]
    B --> C[Verify Original Data]
    C --> D[Remove Volume]
    D --> E[Recreate Volume]
    E --> F[Verify Data Persistence]

    style A fill:#892CA0,color:#fff
    style D fill:#CC0000,color:#fff
    style F fill:#238636,color:#fff
```

## Technical Details

| Component | Details |
|---|---|
| Project | Podman |
| Platform | Linux / CachyOS |
| Podman Version | 6.2.1 |
| Execution Mode | Rootless |
| Test Framework | BATS |
| Test Result | 1/1 Passed |
| Lines Added | 23 |
| Domain | Storage Reliability |
| Upstream Status | Pending |

## Technology Stack

<img src="https://skillicons.dev/icons?i=linux,bash,go,git,github" />

## References

- [Original Podman Project](https://github.com/podman-container-tools/podman)
- [Issue #18075](https://github.com/podman-container-tools/podman/issues/18075)
- [My Commit](https://github.com/InvarGervi123/podman/commit/19d603350bc3f5295bed4714a0f733c425dcee15)
- [Contribution Branch](https://github.com/InvarGervi123/podman/tree/test/bind-volume-persistence)

---

<div align="center">

Independent open-source contribution showcase.
Not an official Red Hat repository.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:892CA0,100:CC0000&height=100&section=footer" width="100%"/>

</div>
