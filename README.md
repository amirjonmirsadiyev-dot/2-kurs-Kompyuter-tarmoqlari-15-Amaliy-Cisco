# 2-kurs Kompyuter tarmoqlari — 15-Amaliy (Cisco Packet Tracer)

**Mavzu:** Statik va dinamik NAT

## Fayllar
| Fayl | Tavsif |
|---|---|
| `2-kurs Kompyuter tarmoqlari 15-Amaliy Cisco.pkt` | Packet Tracer 9.0.1 loyihasi |
| `A15_NAT_qadamlar_va_buyruqlar.txt` | Bosqichma-bosqich qadamlar va barcha buyruqlar |
| `A15_natijalar_hisoboti.txt` | Tekshiruv natijalari va mustaqil ish javoblari |
| `skrinshotlar/` | 7 ta talab qilingan skrinshot |

## Topologiya
```
PC0 .11 ┐
PC1 .12 ├─ SW1 ── G0/0 [CHEGARA-R1] G0/1 ══ G0/0 [ISP] G0/1 ── SW-INT ┬─ Tashqi-PC 198.51.100.10
PC2 .13 ┤  192.168.10.0/24   203.0.113.0/30 (cross-over)   198.51.100.0/24 └─ Internet-Server .100
Server0 .100 ┘
```
Ommaviy blok: `209.165.200.224/27`

## Asosiy sozlamalar (CHEGARA-R1)
```
interface g0/0
 ip nat inside
interface g0/1
 ip nat outside
ip nat inside source static 192.168.10.100 209.165.200.225
access-list 1 permit 192.168.10.0 0.0.0.255
ip nat pool OFIS 209.165.200.226 209.165.200.227 netmask 255.255.255.224
ip nat inside source list 1 pool OFIS
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

## Natijalar
1. NAT'siz: ping 100% yo'qotish (ISP xususiy tarmoqni bilmaydi).
2. Statik NAT: Tashqi-PC brauzeri `http://209.165.200.225` orqali ichki serverni ochdi.
3. Dinamik NAT: PC0 → .226, PC1 → .227.
4. Pul tugashi: PC2 ping 100% yo'qotish, `allocated 2 (100%), misses 6`.
5. `clear ip nat translation *` dan keyin PC2 ping 0% yo'qotish.
6. Simulation: manba IP `192.168.10.11` → `209.165.200.227`.

Bajardi: SATT 0125 jamoasi
