BlueSCSI can support the Ultra SCSI Fast20 SCSI timings with an overclock. 

> [!WARNING]
> While overclocking a Pi Pico is generally safe - you do so at your own risk.

## Prerequisites

You will need an SCSI card that supports Ultra SCSI (Fast20) with a 50 pin connector or an HD68 to 50 pin adapter. 

Flash the Alpha uf2 file here: <https://github.com/BlueSCSI/BlueSCSI-v2/actions/runs/12614338879/artifacts/2386416061>

### Working cards

* Adaptec 2940W PCI (Mac) 
  - 16MB/sec Read, 10MB/Sec write
* Symbios 22801 PCI (WinXP)

### Unstable
* Adaptec 2940U2B PCI (WinXP)

### Not working


## Enable

```ini
[SCSI]
SpeedGrade="TurboA"
MaxSyncSpeed=20
```