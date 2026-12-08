---
aside: false
---

# Scenario 2.1.1. Send Customer Preferences

## 2.1.1.F3. Send preferences fails when the finance budget fields are empty.

- `GIVEN` user already logged in
- `AND` user visit page home
- `WHEN` user click button "Mulai Konsultasi Gratis"

![alt text](https://property-matchmaking-docs.r2.lab.biz.id/web/matchmaking/send-customer-preferences/scenarios/s1/1.home.png){.shadow-img}

- `THEN` user redirected to page "Pilih Lokasi"
- `WHEN` user click input location
- `AND` user type "Soetomo" into input location
- `THEN` user see location "Dr. Soetomo" with "Tegalsari, Kota Surabaya" and label "Kelurahan"

![alt text](../s1/2.location-kelurahan.png){.shadow-img}

- `WHEN` user click location "Dr. Soetomo"
- `THEN` user see "Dr. Soetomo, Tegalsari, Kota Surabaya" under "Lokasi pilihan Anda"

![alt text](../s1/2.location-kelurahan-selected.png){.shadow-img}

- `WHEN` user type "Rungkut" into input location
- `THEN` user see location "Rungkut" with "Kota Surabaya" and label "Kecamatan"

![alt text](../s1/2.location-kecamatan.png){.shadow-img}

- `WHEN` user click location "Rungkut" with label "Kecamatan"
- `THEN` user see "Rungkut, Kota Surabaya" under "Lokasi pilihan Anda"

![alt text](../s1/2.location-kecamatan-selected.png){.shadow-img}

- `WHEN` user type "Malang" into input location
- `THEN` user see location "Kota Malang" with label "Kota/Kabupaten"

![alt text](../s1/2.location-kota.png){.shadow-img}

- `WHEN` user click location "Kota Malang"
- `THEN` user see "Dr. Soetomo, Tegalsari, Kota Surabaya" under "Lokasi pilihan Anda"
- `AND` user see "Rungkut, Kota Surabaya" under "Lokasi pilihan Anda"
- `AND` user see "Kota Malang" under "Lokasi pilihan Anda"

![alt text](../s1/2.choosen-location.png){.shadow-img}

- `WHEN` user click button "Continue"

![alt text](../s1/2.continue.png){.shadow-img}

- `THEN` user redirected to page "Informasi Budget"
- `WHEN` user type "100,000,000" into input minimal anggaran
- `AND` user type "300,000,000" into input maksimal anggaran

![alt text](https://property-matchmaking-docs.r2.lab.biz.id/web/matchmaking/send-customer-preferences/scenarios/f3/fill-budget.png){.shadow-img}

- `THEN` user see continue button is disabled

![alt text](https://property-matchmaking-docs.r2.lab.biz.id/web/matchmaking/send-customer-preferences/scenarios/f3/continue-disabled.png){.shadow-img}
