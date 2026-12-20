# Hamyla — Proxmox VE -klusteri

**Hamyla** on kolmen noden **Proxmox VE** -klusteri, jota tukevat ulkoinen Qdevice-kvoorumi, yhtenäinen 2.5GbE-klusteriverkko ja 10GbE-yhteydellä verkossa oleva **prox-nfs**-NAS. Koko klusteri on kytketty **ASUS QG-U1080** unmanaged-kytkimen perään.

## Kokonaiskuva

* **Rakenne:** 3 PVE-nodea (`pve-hp`, `pve-dell-1`, `pve-dell-2`) + ulkoinen **Qdevice** (4 ääntä, kvoorumi 3) - käytössä last man standing - äänestely, joten minimissään setuppia voi ajaa yhdellä noodilla + ulkoisella äänestimellä (raspi).

* **Laskenta ja muisti:** Yhteensä 28 CPU-säiettä ja noin 78 GiB RAM.

* **Verkko:** Kaikissa aktiivinen **Realtek RTL8125 (2.5GbE)** `vmbr0`-bridgen takana (`r8169`, MTU 1500), kytkimenä **ASUS QG-U1080** (unmanaged).

* **Keskitetty tallennus:** `prox-nfs`-NAS (\~3 TiB) on kiinni verkossa **10GbE**-yhteydellä.

## Laitteisto nodeittain

| Node | IP | CPU | RAM | Paikallinen NVMe | Verkko (`vmbr0`) | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **pve-hp** | `10.120.1.136` | Intel Core i7-10700 (16 säiettä) | 31 GiB | 512 GB Samsung + 1 TB WD SN730 (`data1tera` vapaa) | 2.5GbE (`r8169`) | 
| **pve-dell-1** | `10.120.1.138` | Intel Core i7-7700 (8 säiettä) | 31 GiB | 250 GB WD Black | 2.5GbE (`r8169`) | 
| **pve-dell-2** | `10.120.1.137` | Intel Core i5-7500 (4 säiettä) | 15 GiB | 250 GB WD Black | 2.5GbE (`r8169`) | 

## Ohjelmisto ja tallennus

* **Klusteri ja kvoorumi:** Corosync (`knet`, suojattu todennus) + Qdevice-äänestys.

* **Tallennus:** Paikalliset `dir`- ja `lvmthin`-poolit (`local`, `local-lvm`, `pve-hp`:llä `data1tera`) sekä verkon yli jaettu **`prox-nfs`** (10GbE).

* **Verkkohallinta:** `vmbr0`-bridget ja SSH-avainyhteydet nodien välillä.

## Vahvuudet ja huomiot

* **Selkeä roolijako:** `pve-hp` kantaa pääkuorman ja tarjoaa NVMe-reserviä, kun taas Dell-nodet tuovat rinnakkaiskapasiteettia ja muistia.

* **Hyvä I/O-pohja:** 2.5GbE-nodet ja 10GbE-liitetty `prox-nfs` toimivat luontevana yhdistelmänä levykuville ja varmuuskopioille.

* **Kytkin ja epäsymmetriat:** Unmanaged-kytkin (**ASUS QG-U1080**) pitää verkon yksinkertaisena ilman hallintakerrosta (ei kytkinpuolen VLAN- tai porttikohtaisia säätöjä). `pve-dell-2` on muisti- ja ydinteholtaan kevyin.
