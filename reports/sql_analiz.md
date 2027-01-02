# 🔎 SQL Analizi

_Otomatik üretildi: 02.01.2027 11:12 UTC · sorgular: [`queries.sql`](../queries.sql)_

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
| Rainbow Six Siege | 2027-01-02 | 71,792 | -5.8 |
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

## 3. Her ölçümde oyunların sıralaması (son 5 ölçüm) — DENSE_RANK

| zaman_utc | oyun | oyuncu | sira |
|---|---|---|---|
| 2027-01-02T11:12:55+00:00 | Rainbow Six Siege | 42,356 | 1 |
| 2027-01-02T11:12:55+00:00 | Titanfall 2 | 2,460 | 2 |
| 2027-01-02T11:12:55+00:00 | Watch Dogs 2 | 1,659 | 3 |
| 2027-01-02T11:12:55+00:00 | Star Wars Battlefront II | 1,448 | 4 |
| 2027-01-02T11:12:55+00:00 | Watch Dogs | 542 | 5 |
| 2027-01-02T03:12:48+00:00 | Rainbow Six Siege | 101,227 | 1 |
| 2027-01-02T03:12:48+00:00 | Star Wars Battlefront II | 2,232 | 2 |
| 2027-01-02T03:12:48+00:00 | Titanfall 2 | 2,133 | 3 |
| 2027-01-02T03:12:48+00:00 | Watch Dogs 2 | 1,099 | 4 |
| 2027-01-02T03:12:48+00:00 | Watch Dogs | 507 | 5 |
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

## 4. Oynaklık: hangi oyunun oyuncu sayısı en çok dalgalanıyor? (max-min / ortalama)

| oyun | min | max | ort | dalga_yuzde |
|---|---|---|---|---|
| Watch Dogs 2 | 682 | 8,619 | 2,007 | 395.4 |
| Watch Dogs | 0 | 2,131 | 746 | 285.7 |
| Star Wars Battlefront II | 398 | 3,176 | 1,200 | 231.6 |
| Titanfall 2 | 628 | 3,082 | 1,372 | 178.9 |
| Rainbow Six Siege | 23,921 | 107,200 | 58,280 | 142.9 |

## 5. Hafta içi vs hafta sonu ortalaması

| oyun | hafta_sonu | hafta_ici |
|---|---|---|
| Rainbow Six Siege | 64,895 | 55,049 |
| Star Wars Battlefront II | 1,400 | 1,101 |
| Titanfall 2 | 1,669 | 1,226 |
| Watch Dogs | 877 | 682 |
| Watch Dogs 2 | 2,398 | 1,816 |

## 6. Mağaza verisi: fiyat, indirim, yorum puanı + anlık oyuncu (JOIN)

| oyun | anlik_oyuncu | fiyat | para_birimi | indirim_yuzde | toplam_yorum | olumlu_yuzde | steam_puani |
|---|---|---|---|---|---|---|---|
| Rainbow Six Siege | 42,356 | 0 | FREE | 0 | – | – | – |
| Titanfall 2 | 2,460 | 4.49 | USD | 85 | – | – | – |
| Watch Dogs 2 | 1,659 | 5.99 | USD | 85 | – | – | – |
| Star Wars Battlefront II | 1,448 | 3.99 | USD | 90 | – | – | – |
| Watch Dogs | 542 | 3.99 | USD | 75 | – | – | – |

## 7. İndirim etkisi: indirimli günlerde oyuncu sayısı artıyor mu? (JOIN + koşullu AVG)

| oyun | indirimli_gun | normal_gun | max_indirim_yuzde | ort_indirimli | ort_normal | fark_yuzde |
|---|---|---|---|---|---|---|
| Titanfall 2 | 34 | 56 | 85 | 1,776 | 1,156 | 53.6 |
| Star Wars Battlefront II | 34 | 56 | 90 | 1,432 | 1,022 | 40.2 |
| Watch Dogs 2 | 34 | 56 | 95 | 2,127 | 1,815 | 17.2 |
| Watch Dogs | 34 | 56 | 90 | 738 | 688 | 7.2 |
| Rainbow Six Siege | 0 | 90 | 0 | – | 56,763 | – |

## 8. İndirim × oyuncu sayısı korelasyonu (Pearson r, Python)

| oyun | gun_sayisi | pearson_r | yorum |
|---|---|---|---|
| Rainbow Six Siege | 90 | – | hesaplanamadı (indirim hiç değişmedi) |
| Star Wars Battlefront II | 90 | +0.565 | orta pozitif |
| Titanfall 2 | 90 | +0.688 | güçlü pozitif |
| Watch Dogs | 90 | +0.126 | çok zayıf pozitif |
| Watch Dogs 2 | 90 | +0.182 | çok zayıf pozitif |

> r ≈ +1: indirim arttıkça oyuncu artıyor · r ≈ 0: ilişki yok · r ≈ −1: ters ilişki. Korelasyon nedensellik değildir; birkaç günlük veriyle sonuç güvenilir olmaz.
