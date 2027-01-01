# 🔎 SQL Analizi

_Otomatik üretildi: 01.01.2027 22:37 UTC · sorgular: [`queries.sql`](../queries.sql)_

## 1. Her oyunun en kalabalık olduğu saat (UTC, ortalamaya göre)

| oyun | zirve_saat_utc | zirve_saat_tr | ort_oyuncu | olcum |
|---|---|---|---|---|
| Rainbow Six Siege | 20:00 | 23:00 | 76,464 | 12 |
| Watch Dogs 2 | 14:00 | 17:00 | 3,943 | 16 |
| Titanfall 2 | 13:00 | 16:00 | 2,159 | 8 |
| Star Wars Battlefront II | 17:00 | 20:00 | 1,692 | 15 |
| Watch Dogs | 15:00 | 18:00 | 1,296 | 8 |

## 2. Günlük ortalama ve günlük değişim (%) — LAG window function

| oyun | gun | gunluk_ort | degisim_yuzde |
|---|---|---|---|
| Rainbow Six Siege | 2027-01-01 | 76,198 | 15.3 |
| Rainbow Six Siege | 2026-12-31 | 66,081 | -15 |
| Rainbow Six Siege | 2026-12-30 | 77,734 | 12.4 |
| Rainbow Six Siege | 2026-12-29 | 69,145 | -6.2 |
| Rainbow Six Siege | 2026-12-28 | 73,704 | -0.4 |
| Rainbow Six Siege | 2026-12-27 | 73,998 | 4.4 |
| Rainbow Six Siege | 2026-12-26 | 70,889 | 7.9 |
| Rainbow Six Siege | 2026-12-25 | 65,692 | 1.9 |
| Rainbow Six Siege | 2026-12-24 | 64,482 | -4.9 |
| Rainbow Six Siege | 2026-12-23 | 67,822 | 11.3 |
| Rainbow Six Siege | 2026-12-22 | 60,928 | -3.6 |
| Rainbow Six Siege | 2026-12-21 | 63,178 | -8.8 |
| Rainbow Six Siege | 2026-12-20 | 69,261 | 3.9 |
| Rainbow Six Siege | 2026-12-19 | 66,649 | 12.8 |
| Rainbow Six Siege | 2026-12-18 | 59,102 | -1.4 |
| Rainbow Six Siege | 2026-12-17 | 59,922 | 22.2 |
| Rainbow Six Siege | 2026-12-16 | 49,027 | -2.6 |
| Rainbow Six Siege | 2026-12-15 | 50,326 | -25.9 |
| Rainbow Six Siege | 2026-12-14 | 67,916 | 33.8 |
| Rainbow Six Siege | 2026-12-13 | 50,750 | -23.6 |
| Rainbow Six Siege | 2026-12-12 | 66,466 | 32.8 |
| Rainbow Six Siege | 2026-12-11 | 50,045 | -6.7 |
| Rainbow Six Siege | 2026-12-10 | 53,630 | -14.3 |
| Rainbow Six Siege | 2026-12-09 | 62,552 | 7.1 |
| Rainbow Six Siege | 2026-12-08 | 58,426 | -6.6 |
| Rainbow Six Siege | 2026-12-07 | 62,578 | -19 |
| Rainbow Six Siege | 2026-12-06 | 77,285 | 11.1 |
| Rainbow Six Siege | 2026-12-05 | 69,549 | 17.9 |
| Rainbow Six Siege | 2026-12-04 | 59,004 | 87.1 |
| Rainbow Six Siege | 2026-12-03 | 31,539 | -19.7 |
| Rainbow Six Siege | 2026-12-02 | 39,274 | 61.6 |
| Rainbow Six Siege | 2026-12-01 | 24,300 | -43.6 |
| Rainbow Six Siege | 2026-11-30 | 43,116 | -22.9 |
| Rainbow Six Siege | 2026-11-29 | 55,944 | 12.2 |
| Rainbow Six Siege | 2026-11-28 | 49,854 | 12.4 |
| Rainbow Six Siege | 2026-11-27 | 44,345 | -4.7 |
| Rainbow Six Siege | 2026-11-26 | 46,508 | -1.1 |
| Rainbow Six Siege | 2026-11-25 | 47,010 | 14.6 |
| Rainbow Six Siege | 2026-11-24 | 41,036 | -11.6 |
| Rainbow Six Siege | 2026-11-23 | 46,443 | -12.9 |
| Rainbow Six Siege | 2026-11-22 | 53,345 | 3.1 |
| Rainbow Six Siege | 2026-11-21 | 51,758 | 15.9 |
| Rainbow Six Siege | 2026-11-20 | 44,647 | -2.6 |
| Rainbow Six Siege | 2026-11-19 | 45,828 | -7.9 |
| Rainbow Six Siege | 2026-11-18 | 49,750 | -2.7 |
| Rainbow Six Siege | 2026-11-17 | 51,141 | -0.8 |
| Rainbow Six Siege | 2026-11-16 | 51,545 | -17 |
| Rainbow Six Siege | 2026-11-15 | 62,105 | 5.1 |
| Rainbow Six Siege | 2026-11-14 | 59,102 | 18.9 |
| Rainbow Six Siege | 2026-11-13 | 49,726 | 9 |

## 3. Her ölçümde oyunların sıralaması (son 5 ölçüm) — DENSE_RANK

| zaman_utc | oyun | oyuncu | sira |
|---|---|---|---|
| 2027-01-01T22:37:07+00:00 | Rainbow Six Siege | 107,200 | 1 |
| 2027-01-01T22:37:07+00:00 | Star Wars Battlefront II | 3,095 | 2 |
| 2027-01-01T22:37:07+00:00 | Titanfall 2 | 1,913 | 3 |
| 2027-01-01T22:37:07+00:00 | Watch Dogs 2 | 1,037 | 4 |
| 2027-01-01T22:37:07+00:00 | Watch Dogs | 583 | 5 |
| 2027-01-01T16:32:57+00:00 | Rainbow Six Siege | 67,138 | 1 |
| 2027-01-01T16:32:57+00:00 | Star Wars Battlefront II | 2,567 | 2 |
| 2027-01-01T16:32:57+00:00 | Titanfall 2 | 2,352 | 3 |
| 2027-01-01T16:32:57+00:00 | Watch Dogs 2 | 1,764 | 4 |
| 2027-01-01T16:32:57+00:00 | Watch Dogs | 724 | 5 |
| 2027-01-01T07:58:00+00:00 | Rainbow Six Siege | 56,377 | 1 |
| 2027-01-01T07:58:00+00:00 | Titanfall 2 | 2,586 | 2 |
| 2027-01-01T07:58:00+00:00 | Watch Dogs 2 | 1,492 | 3 |
| 2027-01-01T07:58:00+00:00 | Star Wars Battlefront II | 1,125 | 4 |
| 2027-01-01T07:58:00+00:00 | Watch Dogs | 478 | 5 |
| 2027-01-01T00:08:29+00:00 | Rainbow Six Siege | 74,078 | 1 |
| 2027-01-01T00:08:29+00:00 | Star Wars Battlefront II | 2,177 | 2 |
| 2027-01-01T00:08:29+00:00 | Titanfall 2 | 1,553 | 3 |
| 2027-01-01T00:08:29+00:00 | Watch Dogs 2 | 711 | 4 |
| 2027-01-01T00:08:29+00:00 | Watch Dogs | 409 | 5 |
| 2026-12-31T18:31:46+00:00 | Rainbow Six Siege | 66,694 | 1 |
| 2026-12-31T18:31:46+00:00 | Star Wars Battlefront II | 2,292 | 2 |
| 2026-12-31T18:31:46+00:00 | Titanfall 2 | 2,066 | 3 |
| 2026-12-31T18:31:46+00:00 | Watch Dogs 2 | 1,309 | 4 |
| 2026-12-31T18:31:46+00:00 | Watch Dogs | 578 | 5 |

## 4. Oynaklık: hangi oyunun oyuncu sayısı en çok dalgalanıyor? (max-min / ortalama)

| oyun | min | max | ort | dalga_yuzde |
|---|---|---|---|---|
| Watch Dogs 2 | 682 | 8,619 | 2,011 | 394.7 |
| Watch Dogs | 0 | 2,131 | 747 | 285.2 |
| Star Wars Battlefront II | 398 | 3,176 | 1,196 | 232.4 |
| Titanfall 2 | 628 | 3,082 | 1,366 | 179.7 |
| Rainbow Six Siege | 23,921 | 107,200 | 58,196 | 143.1 |

## 5. Hafta içi vs hafta sonu ortalaması

| oyun | hafta_sonu | hafta_ici |
|---|---|---|
| Rainbow Six Siege | 64,763 | 55,049 |
| Star Wars Battlefront II | 1,392 | 1,101 |
| Titanfall 2 | 1,657 | 1,226 |
| Watch Dogs | 884 | 682 |
| Watch Dogs 2 | 2,418 | 1,816 |

## 6. Mağaza verisi: fiyat, indirim, yorum puanı + anlık oyuncu (JOIN)

| oyun | anlik_oyuncu | fiyat | para_birimi | indirim_yuzde | toplam_yorum | olumlu_yuzde | steam_puani |
|---|---|---|---|---|---|---|---|
| Rainbow Six Siege | 107,200 | 0 | FREE | 0 | – | – | – |
| Star Wars Battlefront II | 3,095 | 3.99 | USD | 90 | – | – | – |
| Titanfall 2 | 1,913 | 4.49 | USD | 85 | – | – | – |
| Watch Dogs 2 | 1,037 | 5.99 | USD | 85 | – | – | – |
| Watch Dogs | 583 | 3.99 | USD | 75 | – | – | – |

## 7. İndirim etkisi: indirimli günlerde oyuncu sayısı artıyor mu? (JOIN + koşullu AVG)

| oyun | indirimli_gun | normal_gun | max_indirim_yuzde | ort_indirimli | ort_normal | fark_yuzde |
|---|---|---|---|---|---|---|
| Titanfall 2 | 33 | 56 | 85 | 1,761 | 1,156 | 52.3 |
| Star Wars Battlefront II | 33 | 56 | 90 | 1,420 | 1,022 | 39 |
| Watch Dogs 2 | 33 | 56 | 95 | 2,149 | 1,815 | 18.4 |
| Watch Dogs | 33 | 56 | 90 | 744 | 688 | 8.2 |
| Rainbow Six Siege | 0 | 89 | 0 | – | 56,594 | – |

## 8. İndirim × oyuncu sayısı korelasyonu (Pearson r, Python)

| oyun | gun_sayisi | pearson_r | yorum |
|---|---|---|---|
| Rainbow Six Siege | 89 | – | hesaplanamadı (indirim hiç değişmedi) |
| Star Wars Battlefront II | 89 | +0.553 | orta pozitif |
| Titanfall 2 | 89 | +0.681 | güçlü pozitif |
| Watch Dogs | 89 | +0.135 | çok zayıf pozitif |
| Watch Dogs 2 | 89 | +0.191 | çok zayıf pozitif |

> r ≈ +1: indirim arttıkça oyuncu artıyor · r ≈ 0: ilişki yok · r ≈ −1: ters ilişki. Korelasyon nedensellik değildir; birkaç günlük veriyle sonuç güvenilir olmaz.
