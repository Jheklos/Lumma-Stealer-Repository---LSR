<img width="499" height="1560" alt="image" src="https://github.com/user-attachments/assets/3f3bb4fd-6bbf-472d-b07d-5691e8da4b13" /># Lumma-Stealer-Repository---LSR


---

## Lumma Stealer (LummaC2)

Lumma Stealer é um malware de roubo de informações escrito em C e oferecido como MaaS desde pelo menos 2022.

Seus principais alvos incluem:

- Carteiras de criptomoedas  
- Extensões de navegador com autenticação de dois fatores (2FA)  
- Credenciais sensíveis  

A exfiltração ocorre por requisições HTTP POST usando o *User-Agent* `TeslaBrowser/5.5`, além de incluir um loader para cargas adicionais.

---

## Commercial Antivirus Limitation (Lumma-Stealer Family)

###### Table 2 Results of 78 commercial antiviruses:

# VirusTotal Ranking

| Antivirus | Detection | False Negative | Omission |
| --- | --- | --- | --- |
| Sophos | 99.49 | 0.22 | 0.29 |
| CTX | 99.14 | 0.26 | 0.61 |
| Fortinet | 98.95 | 0.64 | 0.41 |
| Lionic | 98.69 | 1.31 | 0 |
| AhnLab-V3 | 98.28 | 1.66 | 0.06 |
| Varist | 98.28 | 0.73 | 0.99 |
| Microsoft | 98.21 | 1.79 | 0 |
| MicroWorld-eScan | 97.96 | 2.04 | 0 |
| GData | 97.96 | 1.63 | 0.41 |
| Emsisoft | 97.61 | 1.98 | 0.41 |
| alibabacloud | 97.51 | 2.33 | 0.16 |
| Google | 97.45 | 0.29 | 2.27 |
| Arcabit | 97.26 | 2.01 | 0.73 |
| VIPRE | 96.81 | 2.39 | 0.8 |
| Paloalto | 96.81 | 3.16 | 0.03 |
| Cylance | 96.75 | 3.16 | 0.1 |
| ESET-NOD32 | 96.3 | 2.52 | 1.18 |
| Symantec | 96.3 | 0.41 | 3.29 |
| K7AntiVirus | 96.27 | 3.73 | 0 |
| Tencent | 96.14 | 3.13 | 0.73 |
| K7GW | 96.14 | 3.67 | 0.19 |
| CrowdStrike | 95.98 | 3.8 | 0.22 |
| Rising | 95.98 | 2.07 | 1.95 |
| BitDefender | 95.6 | 1.95 | 2.46 |
| Panda | 95.15 | 3.7 | 1.15 |
| Elastic | 95.05 | 1.4 | 3.54 |
| ALYac | 94.61 | 3.13 | 2.27 |
| Avira | 93.87 | 6.13 | 0 |
| F-Secure | 93.68 | 6.22 | 0.1 |
| McAfeeD | 93.36 | 0.29 | 6.35 |
| Kaspersky | 92.63 | 4.47 | 2.9 |
| Avast | 91.48 | 1.15 | 7.37 |
| AVG | 91.48 | 1.15 | 7.37 |
| Alibaba | 91.42 | 8.58 | 0 |
| VirIT | 90.94 | 5.3 | 3.77 |
| VBA32 | 89.6 | 8.01 | 2.39 |
| Malwarebytes | 89.41 | 9.44 | 1.15 |
| Sangfor | 89.09 | 8.9 | 2.01 |
| DeepInstinct | 88.58 | 1.85 | 9.57 |
| Bkav | 88.51 | 9.09 | 2.39 |
| Kingsoft | 88.29 | 10.98 | 0.73 |
| DrWeb | 87.4 | 11.3 | 1.31 |
| Antiy-AVL | 85.55 | 14.42 | 0.03 |
| Skyhigh | 84.46 | 6.6 | 8.93 |
| TrendMicro-HouseCall | 82.55 | 16.15 | 1.31 |
| MaxSecure | 81.49 | 16.21 | 2.3 |
| APEX | 81.14 | 18.86 | 0 |
| Cynet | 81.01 | 17.65 | 1.34 |
| huorong | 80.82 | 19.18 | 0 |
| SentinelOne | 80.28 | 19.05 | 0.67 |
| Ikarus | 76.71 | 1.5 | 21.79 |
| Trapmine | 74.76 | 23.87 | 1.37 |
| NANO-Antivirus | 72.65 | 25.49 | 1.85 |
| Xcitium | 71.83 | 27.63 | 0.54 |
| Zillya | 71.25 | 23.23 | 5.52 |
| TrellixENS | 68.12 | 3.38 | 28.49 |
| Gridinsoft | 61.74 | 36.85 | 1.4 |
| CAT-QuickHeal | 55.97 | 42.34 | 1.69 |
| Zoner | 47.86 | 51.95 | 0.19 |
| tehtris | 38.8 | 61.04 | 0.16 |
| Yandex | 32 | 67.29 | 0.7 |
| TrendMicro | 30.73 | 65.19 | 4.08 |
| McAfee | 23.48 | 0.57 | 75.94 |
| ViRobot | 20.96 | 79 | 0.03 |
| ZoneAlarm | 19.88 | 73.29 | 6.83 |
| Webroot | 17.74 | 82.23 | 0.03 |
| FireEye | 15.83 | 0.06 | 84.11 |
| ClamAV | 15.16 | 82.29 | 2.55 |
| Jiangmin | 5.68 | 93.3 | 1.02 |
| SUPERAntiSpyware | 3.67 | 96.33 | 0 |
| TACHYON | 2.17 | 97.8 | 0.03 |
| Acronis | 0.61 | 99.23 | 0.16 |
| Baidu | 0.1 | 70.93 | 28.97 |
| WebrootD | 0.03 | 0.06 | 99.9 |
| CMC | 0 | 99.71 | 0.29 |
| Cybereason | 0 | 0.1 | 99.9 |
| MAX | 0 | 0.1 | 99.9 |
