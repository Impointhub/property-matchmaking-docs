---
aside: false
---

# Scenario 2.1.1. Send Customer Preferences

## 2.1.1.S1. User can send their preferences with financing successfully.

- `GIVEN` user already logged in
- `AND` user visit page home
- `WHEN` user click button "Mulai Konsultasi Gratis"

![alt text](https://property-matchmaking-docs.r2.lab.biz.id/web/matchmaking/send-customer-preferences/scenarios/s1/1.home.png){.shadow-img}

- `THEN` user redirected to page "Pilih Lokasi"
- `WHEN` user click input location
- `THEN` user see filter "Semua", "Kota", "Kecamatan", and "Kelurahan"

![alt text](./2.location-open.png){.shadow-img}

- `WHEN` user click filter "Kota"
- `AND` user type "Malang" into input location
- `AND` user check kota "Kota Malang"
- `THEN` user see "1 area dipilih"

![alt text](./2.location-kota.png){.shadow-img}

- `WHEN` user click filter "Kecamatan"
- `AND` user type "Rungkut" into input location
- `AND` user check kecamatan "Rungkut, Kota Surabaya"
- `THEN` user see "2 area dipilih"

![alt text](./2.location-kecamatan.png){.shadow-img}

- `WHEN` user click filter "Kelurahan"
- `AND` user type "Soetomo" into input location
- `AND` user check kelurahan "Dr. Soetomo, Tegalsari, Kota Surabaya"
- `THEN` user see "3 area dipilih"

![alt text](./2.location-kelurahan.png){.shadow-img}

- `WHEN` user click button "Terapkan"

![alt text](./2.location-apply.png){.shadow-img}

- `THEN` user see choosen badge "Kota Malang"
- `AND` user see choosen badge "Rungkut, Kota Surabaya"
- `AND` user see choosen badge "Dr. Soetomo, Tegalsari, Kota Surabaya"
- `AND` user see the selected areas saved in "Terakhir dipilih"

![alt text](./2.choosen-location.png){.shadow-img}

- `WHEN` user click "Lihat semua"

![alt text](./2.location-see-all.png){.shadow-img}

- `THEN` user redirected to page "Terakhir dipilih"
- `AND` user see history "3 area" with "1 kota/kab., 1 kecamatan, 1 kelurahan"
- `WHEN` user click "Kembali ke Pilih Lokasi"

![alt text](./2.location-history.png){.shadow-img}

- `THEN` user redirected to page "Pilih Lokasi" with the selected areas
- `WHEN` user click button "Continue"

![alt text](./2.continue.png){.shadow-img}

- `THEN` user redirected to page "Informasi Budget"
- `WHEN` user type "200,000,000" into input minimal anggaran
- `AND` user type "300,000,000" into input maksimal anggaran
- `AND` user type "0" into input minimal uang muka (dp)
- `AND` user type "20,000,000" into input maksimal uang muka (dp)
- `AND` user type "1,000,000" into input minimal cicilan bulanan
- `AND` user type "3,000,000" into input maksimal cicilan bulanan
- `AND` user type "35" into input usia
- `AND` user choose "Menikah" into checkbox status pernikahan
- `AND` user type "2" into input jumlah tanggungan

![alt text](https://property-matchmaking-docs.r2.lab.biz.id/web/matchmaking/send-customer-preferences/scenarios/s1/3.form.png){.shadow-img}

- `WHEN` user click continue button

![alt text](https://property-matchmaking-docs.r2.lab.biz.id/web/matchmaking/send-customer-preferences/scenarios/s1/3.filled-continue.png){.shadow-img}

- `THEN` user redirected to page "Kendala anda saat ini"
- `WHEN` user checks the "Penghasilan terbatas" checkbox

![alt text](https://property-matchmaking-docs.r2.lab.biz.id/web/matchmaking/send-customer-preferences/scenarios/s1/4.buying-problem.png){.shadow-img}

- `WHEN` user click continue button

![alt text](https://property-matchmaking-docs.r2.lab.biz.id/web/matchmaking/send-customer-preferences/scenarios/s1/4.continue.png){.shadow-img}


- `THEN` user redirected to page "Kebutuhan Promo"
- `WHEN` user checks the "Sewa dulu, beli kemudian" checkbox

![alt text](https://property-matchmaking-docs.r2.lab.biz.id/web/matchmaking/send-customer-preferences/scenarios/s1/5.promo-needed.png){.shadow-img}

- `WHEN` user click continue button

![alt text](https://property-matchmaking-docs.r2.lab.biz.id/web/matchmaking/send-customer-preferences/scenarios/s1/5.continue.png){.shadow-img}

- `THEN` user redirected to page "Informasi Kontak Anda"
- `WHEN` user type "John" into input name
- `WHEN` user type "0812345678" into input nomer WhatsApp

![alt text](https://property-matchmaking-docs.r2.lab.biz.id/web/matchmaking/send-customer-preferences/scenarios/s1/form-contact.jpg){.shadow-img}

- `WHEN` user click "Dapatkan hasil rekomendasi" button

![alt text](https://property-matchmaking-docs.r2.lab.biz.id/web/matchmaking/send-customer-preferences/scenarios/s1/dapatkan-hasil-rekomendasi-button.jpg){.shadow-img}

- `THEN` user redirected to https://web.whatsapp.com/ website to send message to Kawan Hunian WhatsApp number
- `AND` system will send email to Kawan Hunian email about property recommendations link that match user preferences

![alt text](https://property-matchmaking-docs.r2.lab.biz.id/web/matchmaking/send-customer-preferences/scenarios/s1/email-finance-payment.png){.shadow-img}