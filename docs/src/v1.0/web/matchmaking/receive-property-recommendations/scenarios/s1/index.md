---
aside: false
---

# Scenario 2.1.2. Receive Property Recommendations

## 2.1.2.S1. User can view property recommendations.

- `GIVEN` user already sent preferences with location "Dr. Soetomo, Tegalsari, Kota Surabaya", "Rungkut, Kota Surabaya", and "Kota Malang"
- `AND` user receive property recommendations link via email
- `AND` user open the link from the email

![alt text](https://property-matchmaking-docs.r2.lab.biz.id/web/matchmaking/receive-property-recommendations/scenarios/s1/email.png){.shadow-img}

- `THEN` user redirected to page property recommendations
- `AND` user see "Dr. Soetomo, Tegalsari, Kota Surabaya" in card "Location"
- `AND` user see "Rungkut, Kota Surabaya" in card "Location"
- `AND` user see "Kota Malang" in card "Location"

![alt text](./recommendations-location-card.png){.shadow-img}

- `AND` user see location "Dr. Soetomo, Tegalsari, Kota Surabaya" on property "AB0001" marked as "Matches your criteria"
- `AND` user see location "Kalirungkut, Rungkut, Kota Surabaya" on property "AC0002" marked as "Matches your criteria"
- `AND` user see location "Pucang, Sidoarjo, Kabupaten Sidoarjo" on property "AD0003" marked as "Doesn't match your criteria"

![alt text](./recommendations-location-table.png){.shadow-img}
