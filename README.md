# EV Boards (KiCad)

Two boards for a Formula Student electric race car.

**My role: PCB layout only.** I did the PCB layout for both boards. I did not design the circuits; the schematics are the work of my teammates.

| Board | Folder | Main parts | PCB |
|---|---|---|---|
| Discharge control board (Rev. B) | [`discharge-board`](discharge-board) | 555 timers, CMOS logic (CD4011, CD4013), optocoupler, relay output | 2 layers |
| Telemetry transmitter board | [`telemetry-board`](telemetry-board) | ESP32, LoRa radio (Ra-02), CAN transceiver (SN65HVD231), buck converter (LMR14006) | 2 layers |

## Opening the files

The files were made with KiCad 10. Open the `.kicad_pro` file in each folder.
