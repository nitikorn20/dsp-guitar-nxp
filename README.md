# dsp-guitar-nxp

Port โปรเจกต์ Silence Guitar reverb DSP จาก **SigmaStudio (ADAU1452)** ไปยัง
**NXP i.MX RT685** (Cortex-M33 + Cadence HiFi 4 DSP)

## โครงสร้าง
```
docs/                 GitHub Pages source — checklist สำหรับ musician
sigma/                SigmaStudio source ของเดิม (reference)
firmware/nxp-rt685/   MCUXpresso project (Cortex-M33 + HiFi 4)
tools/                สคริปต์ช่วย (params extract, flash, etc.)
```

## เว็บ
หน้า musician check: <https://nitikorn20.github.io/dsp-guitar-nxp/>

## Status
- [x] หน้า musician check (HTML)
- [ ] Extract parameters จาก SigmaStudio
- [ ] Bring-up RT685 board (Cortex-M33)
- [ ] Bring-up HiFi 4 DSP
- [ ] Port reverb signal-flow ไป HiFi 4
- [ ] Audio I/O (codec, ADC/DAC routing)
