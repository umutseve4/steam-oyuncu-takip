# 🔎 SQL Analizi

_Otomatik üretildi: 18.12.2026 21:44 UTC · sorgular: [`queries.sql`](../queries.sql)_

## 1. Her oyunun en kalabalık olduğu saat (UTC, ortalamaya göre)

| oyun | zirve_saat_utc | zirve_saat_tr | ort_oyuncu | olcum |
|---|---|---|---|---|
| Rainbow Six Siege | 20:00 | 23:00 | 74,665 | 11 |
| Watch Dogs 2 | 15:00 | 18:00 | 5,075 | 5 |
| Titanfall 2 | 15:00 | 18:00 | 1,972 | 5 |
| Watch Dogs | 15:00 | 18:00 | 1,662 | 5 |
| Star Wars Battlefront II | 19:00 | 22:00 | 1,527 | 8 |

## 2. Günlük ortalama ve günlük değişim (%) — LAG window function

| oyun | gun | gunluk_ort | degisim_yuzde |
|---|---|---|---|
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
| Rainbow Six Siege | 2026-11-12 | 45,640 | -10.6 |
| Rainbow Six Siege | 2026-11-11 | 51,068 | 7.6 |
| Rainbow Six Siege | 2026-11-10 | 47,464 | -1.9 |
| Rainbow Six Siege | 2026-11-09 | 48,402 | -20.8 |
| Rainbow Six Siege | 2026-11-08 | 61,110 | -1.7 |
| Rainbow Six Siege | 2026-11-07 | 62,177 | 25.1 |
| Rainbow Six Siege | 2026-11-06 | 49,713 | 1.4 |
| Rainbow Six Siege | 2026-11-05 | 49,050 | 4 |
| Rainbow Six Siege | 2026-11-04 | 47,149 | -9 |
| Rainbow Six Siege | 2026-11-03 | 51,827 | -5.6 |
| Rainbow Six Siege | 2026-11-02 | 54,905 | -12.9 |
| Rainbow Six Siege | 2026-11-01 | 63,002 | 2.9 |
| Rainbow Six Siege | 2026-10-31 | 61,236 | 13.8 |
| Rainbow Six Siege | 2026-10-30 | 53,818 | 3.7 |

## 3. Her ölçümde oyunların sıralaması (son 5 ölçüm) — DENSE_RANK

| zaman_utc | oyun | oyuncu | sira |
|---|---|---|---|
| 2026-12-18T21:44:27+00:00 | Rainbow Six Siege | 81,493 | 1 |
| 2026-12-18T21:44:27+00:00 | Star Wars Battlefront II | 1,792 | 2 |
| 2026-12-18T21:44:27+00:00 | Titanfall 2 | 1,176 | 3 |
| 2026-12-18T21:44:27+00:00 | Watch Dogs 2 | 980 | 4 |
| 2026-12-18T21:44:27+00:00 | Watch Dogs | 516 | 5 |
| 2026-12-18T17:32:48+00:00 | Rainbow Six Siege | 59,636 | 1 |
| 2026-12-18T17:32:48+00:00 | Titanfall 2 | 1,681 | 2 |
| 2026-12-18T17:32:48+00:00 | Watch Dogs 2 | 1,576 | 3 |
| 2026-12-18T17:32:48+00:00 | Star Wars Battlefront II | 1,436 | 4 |
| 2026-12-18T17:32:48+00:00 | Watch Dogs | 575 | 5 |
| 2026-12-18T11:01:18+00:00 | Rainbow Six Siege | 32,199 | 1 |
| 2026-12-18T11:01:18+00:00 | Titanfall 2 | 1,718 | 2 |
| 2026-12-18T11:01:18+00:00 | Watch Dogs 2 | 1,550 | 3 |
| 2026-12-18T11:01:18+00:00 | Star Wars Battlefront II | 653 | 4 |
| 2026-12-18T11:01:18+00:00 | Watch Dogs | 412 | 5 |
| 2026-12-18T04:44:58+00:00 | Rainbow Six Siege | 63,080 | 1 |
| 2026-12-18T04:44:58+00:00 | Titanfall 2 | 1,264 | 2 |
| 2026-12-18T04:44:58+00:00 | Watch Dogs 2 | 995 | 3 |
| 2026-12-18T04:44:58+00:00 | Star Wars Battlefront II | 913 | 4 |
| 2026-12-18T04:44:58+00:00 | Watch Dogs | 345 | 5 |
| 2026-12-17T23:27:50+00:00 | Rainbow Six Siege | 70,962 | 1 |
| 2026-12-17T23:27:50+00:00 | Star Wars Battlefront II | 1,078 | 2 |
| 2026-12-17T23:27:50+00:00 | Titanfall 2 | 855 | 3 |
| 2026-12-17T23:27:50+00:00 | Watch Dogs 2 | 696 | 4 |
| 2026-12-17T23:27:50+00:00 | Watch Dogs | 380 | 5 |

## 4. Oynaklık: hangi oyunun oyuncu sayısı en çok dalgalanıyor? (max-min / ortalama)

| oyun | min | max | ort | dalga_yuzde |
|---|---|---|---|---|
| Watch Dogs 2 | 682 | 8,619 | 2,162 | 367.1 |
| Watch Dogs | 0 | 2,131 | 788 | 270.3 |
| Titanfall 2 | 628 | 3,082 | 1,280 | 191.7 |
| Star Wars Battlefront II | 398 | 2,156 | 1,048 | 167.7 |
| Rainbow Six Siege | 23,921 | 92,550 | 56,008 | 122.5 |

## 5. Hafta içi vs hafta sonu ortalaması

| oyun | hafta_sonu | hafta_ici |
|---|---|---|
| Rainbow Six Siege | 63,677 | 52,364 |
| Star Wars Battlefront II | 1,273 | 941 |
| Titanfall 2 | 1,583 | 1,136 |
| Watch Dogs | 942 | 715 |
| Watch Dogs 2 | 2,607 | 1,950 |

## 6. Mağaza verisi: fiyat, indirim, yorum puanı + anlık oyuncu (JOIN)

| oyun | anlik_oyuncu | fiyat | para_birimi | indirim_yuzde | toplam_yorum | olumlu_yuzde | steam_puani |
|---|---|---|---|---|---|---|---|
| Rainbow Six Siege | 81,493 | 0 | FREE | 0 | – | – | – |
| Star Wars Battlefront II | 1,792 | 3.99 | USD | 90 | – | – | – |
| Titanfall 2 | 1,176 | 4.49 | USD | 85 | – | – | – |
| Watch Dogs 2 | 980 | 5.99 | USD | 85 | – | – | – |
| Watch Dogs | 516 | 3.99 | USD | 75 | – | – | – |

## 7. İndirim etkisi: indirimli günlerde oyuncu sayısı artıyor mu? (JOIN + koşullu AVG)

| oyun | indirimli_gun | normal_gun | max_indirim_yuzde | ort_indirimli | ort_normal | fark_yuzde |
|---|---|---|---|---|---|---|
| Watch Dogs 2 | 19 | 56 | 95 | 2,817 | 1,815 | 55.2 |
| Titanfall 2 | 19 | 56 | 85 | 1,750 | 1,156 | 51.3 |
| Watch Dogs | 19 | 56 | 90 | 896 | 688 | 30.2 |
| Star Wars Battlefront II | 19 | 56 | 90 | 1,047 | 1,022 | 2.5 |
| Rainbow Six Siege | 0 | 75 | 0 | – | 54,281 | – |

## 8. İndirim × oyuncu sayısı korelasyonu (Pearson r, Python)

| oyun | gun_sayisi | pearson_r | yorum |
|---|---|---|---|
| Rainbow Six Siege | 75 | – | hesaplanamadı (indirim hiç değişmedi) |
| Star Wars Battlefront II | 75 | +0.062 | çok zayıf pozitif |
| Titanfall 2 | 75 | +0.626 | güçlü pozitif |
| Watch Dogs | 75 | +0.320 | zayıf pozitif |
| Watch Dogs 2 | 75 | +0.448 | orta pozitif |

> r ≈ +1: indirim arttıkça oyuncu artıyor · r ≈ 0: ilişki yok · r ≈ −1: ters ilişki. Korelasyon nedensellik değildir; birkaç günlük veriyle sonuç güvenilir olmaz.
