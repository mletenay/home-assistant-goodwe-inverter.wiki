Welcome to the home-assistant-goodwe-inverter wiki!

Simple list collecting environment data in attempt to analyze SEMS portal update problems.  
https://github.com/mletenay/home-assistant-goodwe-inverter/issues/207  
https://github.com/home-assistant/core/issues/101817  
https://github.com/marcelblijleven/goodwe/issues/49  


| OK/NO | Poll interval | Model name | Firmware                    | Dongle Type | Wifi Dongle fw  | Network | Nick/Name |
| ----- | ------------- | ---------- | --------------------------- | ----------- |---------------- | --------| --------- |
| OK    | 5 sec         | ET-10K     | 10.10.23 or 12.12.28 | Wi-Fi Box / HF-GDW-0004 P/N: 151-30045-01 | V1.1.1.2        | UniFi   | mletenay  |
| OK    | 5 sec         | ET-10K     | 10.10.23 | Wi-Fi Kit / HF-GDW-0002 P/N: 151-30045-02  | V1.1.2.1        | UniFi   | mletenay |
| NOTOK | 1 sec         | DT-10K     | 20.20.38                    | GA10081-44-00P - UDP |  4.13.32               | AVM   | smileyman|
| Partialy OK | 131 sec | DT-10K     | 20.20.38                    | GA10081-44-00P - UDP |  4.13.32               | AVM   | smileyman|
| OK | 180 sec          | DT-10K     | 20.20.38                    | GA10081-44-00P - UDP |  4.13.32               | AVM   | smileyman|
| OK | 1 sec            | 3648EM     | 1314J                       | GA10081-22-00P - UDP |  4.13.32               | AVM   | smileyman|
| NO | < 150 sec        | GW15K-ET     | DSP 07.7068 ARM 08.401      | Wi-Fi Kit (GA10081-44-00P?) - TCP or UDP | V1.1.3.14 | TP-Link | sergioafeo |
| OK | >= 150 sec       | GW15K-ET     | DSP 07.7068 ARM 08.401      | Wi-Fi Kit (GA10081-44-00P?) - TCP or UDP | V1.1.3.14 | TP-Link | sergioafeo |
| OK | 180 sec          | GW15K-ET     | DSP 07.7068 ARM 08.401      | Wi-Fi Kit | V1.1.3.14       | AVM Fritzbox | RalfWinter |
| OK | 5 sec            | GW20K-ET     | DSP 07.7068 ARM 08.401      | Wi-Fi/LAN Kit 2.0 | V1.3.53       | AVM Fritzbox | jhedemann24 |
| NOTOK | 600 sec       | GW20K-ET     | DSP 07.7068 ARM 08.401      | Wi-Fi Kit | V1.1.3.14       | AVM Fritzbox | jhedemann24 |
| NOTOK | default HA.   | GW5K-DT      | 9.9.11 / None               | LAN kit   | V1.0.14         | KPN Router/UNIFY but wired)| reppatso |
| NOTOK | default HA.   | GW6K-ES-20   | DSP 07.7202 ARM 8.401       | Wi-Fi kit | V1.33.14        | Zyxel DX3301 | ZzedRaspberryItaly
| NO | 2 sec   | GW6000-MS-30   | DSP 00.7017.00.13 ARM 3.26       | Wi-Fi kit | unsure        | Asus RT-AX56U | gitboi-99 |
| OK | 180 sec   | GW6000-MS-30   | DSP 00.7017.00.13 ARM 3.26       | Wi-Fi kit | unsure        | Asus RT-AX56U | gitboi-99 |
| OK | 151 sec   | GW8000-SDT-20    |  20.20.14 / None                 | Wi-Fi kit | V1.1.3.14 | OpSense UniFi-AP | oddife |
| OK | 5 sec UDP  | GW5048D-ES    | 1262522, DSP 23, ARM 14 | Wi-Fi kit | V1.0.3.8 | Ruckus unleashed | nzkiwi68 |
| NOTOK | <5 sec UDP  | GW5048D-ES    | 1262522, DSP 23, ARM 14 | Wi-Fi kit | V1.0.3.8 | Ruckus unleashed | nzkiwi68 |
| OK | 5 sec UDP  | GW5000-ES-20    | 1262522, DSP 10.10101, ARM 11.434 | Wi-Fi kit | V1.3.53 | Ruckus unleashed | nzkiwi68 |
| OK | 5 sec UDP  | BPS5000    | 6082022, DSP 23, ARM 14 | Wi-Fi kit | V1.0.3.8 | Ubiquity | saltydog |