# 🔎 SQL Analizi

_Otomatik üretildi: 24.12.2026 11:15 UTC · sorgular: [`queries.sql`](../queries.sql)_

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
| Rainbow Six Siege | 2026-12-24 | 60,867 | -10.3 |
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
| Rainbow Six Siege | 2026-11-05 | 49,050 | 4 |

## 3. Her ölçümde oyunların sıralaması (son 5 ölçüm) — DENSE_RANK

| zaman_utc | oyun | oyuncu | sira |
|---|---|---|---|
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
| 2026-12-23T22:42:59+00:00 | Rainbow Six Siege | 91,421 | 1 |
| 2026-12-23T22:42:59+00:00 | Star Wars Battlefront II | 2,362 | 2 |
| 2026-12-23T22:42:59+00:00 | Titanfall 2 | 1,426 | 3 |
| 2026-12-23T22:42:59+00:00 | Watch Dogs 2 | 869 | 4 |
| 2026-12-23T22:42:59+00:00 | Watch Dogs | 509 | 5 |
| 2026-12-23T17:06:53+00:00 | Rainbow Six Siege | 62,980 | 1 |
| 2026-12-23T17:06:53+00:00 | Star Wars Battlefront II | 2,217 | 2 |
| 2026-12-23T17:06:53+00:00 | Titanfall 2 | 1,609 | 3 |
| 2026-12-23T17:06:53+00:00 | Watch Dogs 2 | 1,350 | 4 |
| 2026-12-23T17:06:53+00:00 | Watch Dogs | 613 | 5 |
| 2026-12-23T09:43:12+00:00 | Rainbow Six Siege | 35,375 | 1 |
| 2026-12-23T09:43:12+00:00 | Titanfall 2 | 1,642 | 2 |
| 2026-12-23T09:43:12+00:00 | Watch Dogs 2 | 1,334 | 3 |
| 2026-12-23T09:43:12+00:00 | Star Wars Battlefront II | 1,021 | 4 |
| 2026-12-23T09:43:12+00:00 | Watch Dogs | 393 | 5 |

## 4. Oynaklık: hangi oyunun oyuncu sayısı en çok dalgalanıyor? (max-min / ortalama)

| oyun | min | max | ort | dalga_yuzde |
|---|---|---|---|---|
| Watch Dogs 2 | 682 | 8,619 | 2,093 | 379.2 |
| Watch Dogs | 0 | 2,131 | 768 | 277.5 |
| Titanfall 2 | 628 | 3,082 | 1,309 | 187.5 |
| Star Wars Battlefront II | 398 | 2,437 | 1,101 | 185.2 |
| Rainbow Six Siege | 23,921 | 92,550 | 56,759 | 120.9 |

## 5. Hafta içi vs hafta sonu ortalaması

| oyun | hafta_sonu | hafta_ici |
|---|---|---|
| Rainbow Six Siege | 64,123 | 53,115 |
| Star Wars Battlefront II | 1,326 | 989 |
| Titanfall 2 | 1,616 | 1,157 |
| Watch Dogs | 905 | 700 |
| Watch Dogs 2 | 2,496 | 1,894 |

## 6. Mağaza verisi: fiyat, indirim, yorum puanı + anlık oyuncu (JOIN)

| oyun | anlik_oyuncu | fiyat | para_birimi | indirim_yuzde | toplam_yorum | olumlu_yuzde | steam_puani |
|---|---|---|---|---|---|---|---|
| Rainbow Six Siege | 37,670 | 0 | FREE | 0 | – | – | – |
| Titanfall 2 | 1,832 | 4.49 | USD | 85 | – | – | – |
| Watch Dogs 2 | 1,517 | 5.99 | USD | 85 | – | – | – |
| Star Wars Battlefront II | 1,234 | 3.99 | USD | 90 | – | – | – |
| Watch Dogs | 466 | 3.99 | USD | 75 | – | – | – |

## 7. İndirim etkisi: indirimli günlerde oyuncu sayısı artıyor mu? (JOIN + koşullu AVG)

| oyun | indirimli_gun | normal_gun | max_indirim_yuzde | ort_indirimli | ort_normal | fark_yuzde |
|---|---|---|---|---|---|---|
| Titanfall 2 | 25 | 56 | 85 | 1,715 | 1,156 | 48.3 |
| Watch Dogs 2 | 25 | 56 | 95 | 2,443 | 1,815 | 34.6 |
| Star Wars Battlefront II | 25 | 56 | 90 | 1,200 | 1,022 | 17.5 |
| Watch Dogs | 25 | 56 | 90 | 804 | 688 | 16.9 |
| Rainbow Six Siege | 0 | 81 | 0 | – | 55,059 | – |

## 8. İndirim × oyuncu sayısı korelasyonu (Pearson r, Python)

| oyun | gun_sayisi | pearson_r | yorum |
|---|---|---|---|
| Rainbow Six Siege | 81 | – | hesaplanamadı (indirim hiç değişmedi) |
| Star Wars Battlefront II | 81 | +0.357 | zayıf pozitif |
| Titanfall 2 | 81 | +0.631 | güçlü pozitif |
| Watch Dogs | 81 | +0.215 | zayıf pozitif |
| Watch Dogs 2 | 81 | +0.313 | zayıf pozitif |

> r ≈ +1: indirim arttıkça oyuncu artıyor · r ≈ 0: ilişki yok · r ≈ −1: ters ilişki. Korelasyon nedensellik değildir; birkaç günlük veriyle sonuç güvenilir olmaz.
