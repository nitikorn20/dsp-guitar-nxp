# Firmware — NXP i.MX RT685 (HiFi 4 DSP)

MCUXpresso project ที่ port มาจาก SigmaStudio (ADAU1452 reverb signal-flow)
จะถูก commit ที่นี่เมื่อเริ่ม implement

## โครงสร้างเป้าหมาย
- `source/` — main app (Cortex-M33) + DSP firmware (HiFi 4)
- `dsp/` — coefficients ที่ extract จาก SigmaStudio (.params)
- `board/` — board init / pinmux / clock config
- `CMakeLists.txt` หรือ `.project` ของ MCUXpresso

## Status
ยังไม่เริ่ม implement — ใช้ folder นี้เป็น scaffold
