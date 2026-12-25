# 🔎 SQL Analizi

_Otomatik üretildi: 25.12.2026 05:22 UTC · sorgular: [`queries.sql`](../queries.sql)_

## 1. Her oyunun en kalabalık olduğu saat (UTC, ortalamaya göre)

| oyun | zirve_saat_utc | zirve_saat_tr | ort_oyuncu | olcum |
|---|---|---|---|---|
| Rainbow Six Siege | 20:00 | 23:00 | 74,665 | 11 |
| Watch Dogs 2 | 15:00 | 18:00 | 4,509 | 6 |
| Titanfall 2 | 13:00 | 16:00 | 2,082 | 7 |
| Star Wars Battlefront II | 17:00 | 20:00 | 1,635 | 14 |
| Watch Dogs | 15:00 | 18:00 | 1,493 | 6 |

## 2. Günlük ortalama ve günlük değişim (%) — LAG window function

| oyun | gun | gunluk_ort | degisim_yuzde |
|---|---|---|---|
| Rainbow Six Siege | 2026-12-25 | 61,527 | -4.6 |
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
| Rainbow Six Siege | 2026-11-12 | 45,640 | -10.6 |
| Rainbow Six Siege | 2026-11-11 | 51,068 | 7.6 |
| Rainbow Six Siege | 2026-11-10 | 47,464 | -1.9 |
| Rainbow Six Siege | 2026-11-09 | 48,402 | -20.8 |
| Rainbow Six Siege | 2026-11-08 | 61,110 | -1.7 |
| Rainbow Six Siege | 2026-11-07 | 62,177 | 25.1 |
| Rainbow Six Siege | 2026-11-06 | 49,713 | 1.4 |

## 3. Her ölçümde oyunların sıralaması (son 5 ölçüm) — DENSE_RANK

| zaman_utc | oyun | oyuncu | sira |
|---|---|---|---|
| 2026-12-25T05:20:30+00:00 | Rainbow Six Siege | 61,527 | 1 |
| 2026-12-25T05:20:30+00:00 | Titanfall 2 | 1,739 | 2 |
| 2026-12-25T05:20:30+00:00 | Star Wars Battlefront II | 1,266 | 3 |
| 2026-12-25T05:20:30+00:00 | Watch Dogs 2 | 1,067 | 4 |
| 2026-12-25T05:20:30+00:00 | Watch Dogs | 402 | 5 |
| 2026-12-24T23:22:40+00:00 | Rainbow Six Siege | 72,115 | 1 |
| 2026-12-24T23:22:40+00:00 | Star Wars Battlefront II | 1,826 | 2 |
| 2026-12-24T23:22:40+00:00 | Titanfall 2 | 1,360 | 3 |
| 2026-12-24T23:22:40+00:00 | Watch Dogs 2 | 833 | 4 |
| 2026-12-24T23:22:40+00:00 | Watch Dogs | 493 | 5 |
| 2026-12-24T18:31:13+00:00 | Rainbow Six Siege | 64,078 | 1 |
| 2026-12-24T18:31:13+00:00 | Star Wars Battlefront II | 2,041 | 2 |
| 2026-12-24T18:31:13+00:00 | Titanfall 2 | 1,498 | 3 |
| 2026-12-24T18:31:13+00:00 | Watch Dogs 2 | 1,219 | 4 |
| 2026-12-24T18:31:13+00:00 | Watch Dogs | 634 | 5 |
| 2026-12-24T11:15:37+00:00 | Rainbow Six Siege | 37,670 | 1 |
| 2026-12-24T11:15:37+00:00 | Titanfall 2 | 1,832 | 2 |
| 2026-12-24T11:15:37+00:00 | Watch Dogs 2 | 1,517 | 3 |
| 2026-12-24T11:15:37+00:00 | Star Wars Battlefront II | 1,234 | 4 |
| 2026-12-24T11:15:37+00:00 | Watch Dogs | 466 | 5 |
| 2026-12-24T03:03:30+00:00 | Rainbow Six Siege | 84,063 | 1 |
| 2026-12-24T03:03:30+00:00 | Star Wars Battlefront II | 1,853 | 2 |
| 2026-12-24T03:03:30+00:00 | Titanfall 2 | 1,428 | 3 |
| 2026-12-24T03:03:30+00:00 | Watch Dogs 2 | 882 | 4 |
| 2026-12-24T03:03:30+00:00 | Watch Dogs | 408 | 5 |

## 4. Oynaklık: hangi oyunun oyuncu sayısı en çok dalgalanıyor? (max-min / ortalama)

| oyun | min | max | ort | dalga_yuzde |
|---|---|---|---|---|
| Watch Dogs 2 | 682 | 8,619 | 2,082 | 381.1 |
| Watch Dogs | 0 | 2,131 | 765 | 278.5 |
| Titanfall 2 | 628 | 3,082 | 1,311 | 187.2 |
| Star Wars Battlefront II | 398 | 2,437 | 1,107 | 184.2 |
| Rainbow Six Siege | 23,921 | 92,550 | 56,852 | 120.7 |

## 5. Hafta içi vs hafta sonu ortalaması

| oyun | hafta_sonu | hafta_ici |
|---|---|---|
| Rainbow Six Siege | 64,123 | 53,309 |
| Star Wars Battlefront II | 1,326 | 1,000 |
| Titanfall 2 | 1,616 | 1,162 |
| Watch Dogs | 905 | 697 |
| Watch Dogs 2 | 2,496 | 1,881 |

## 6. Mağaza verisi: fiyat, indirim, yorum puanı + anlık oyuncu (JOIN)

| oyun | anlik_oyuncu | fiyat | para_birimi | indirim_yuzde | toplam_yorum | olumlu_yuzde | steam_puani |
|---|---|---|---|---|---|---|---|
| Rainbow Six Siege | 61,527 | 0 | FREE | 0 | – | – | – |
| Titanfall 2 | 1,739 | 4.49 | USD | 85 | – | – | – |
| Star Wars Battlefront II | 1,266 | 3.99 | USD | 90 | – | – | – |
| Watch Dogs 2 | 1,067 | 5.99 | USD | 85 | – | – | – |
| Watch Dogs | 402 | 3.99 | USD | 75 | – | – | – |

## 7. İndirim etkisi: indirimli günlerde oyuncu sayısı artıyor mu? (JOIN + koşullu AVG)

| oyun | indirimli_gun | normal_gun | max_indirim_yuzde | ort_indirimli | ort_normal | fark_yuzde |
|---|---|---|---|---|---|---|
| Titanfall 2 | 26 | 56 | 85 | 1,712 | 1,156 | 48.1 |
| Watch Dogs 2 | 26 | 56 | 95 | 2,387 | 1,815 | 31.5 |
| Star Wars Battlefront II | 26 | 56 | 90 | 1,210 | 1,022 | 18.4 |
| Watch Dogs | 26 | 56 | 90 | 791 | 688 | 15 |
| Rainbow Six Siege | 0 | 82 | 0 | – | 55,182 | – |

## 8. İndirim × oyuncu sayısı korelasyonu (Pearson r, Python)

| oyun | gun_sayisi | pearson_r | yorum |
|---|---|---|---|
| Rainbow Six Siege | 82 | – | hesaplanamadı (indirim hiç değişmedi) |
| Star Wars Battlefront II | 82 | +0.372 | zayıf pozitif |
| Titanfall 2 | 82 | +0.633 | güçlü pozitif |
| Watch Dogs | 82 | +0.198 | çok zayıf pozitif |
| Watch Dogs 2 | 82 | +0.290 | zayıf pozitif |

> r ≈ +1: indirim arttıkça oyuncu artıyor · r ≈ 0: ilişki yok · r ≈ −1: ters ilişki. Korelasyon nedensellik değildir; birkaç günlük veriyle sonuç güvenilir olmaz.
