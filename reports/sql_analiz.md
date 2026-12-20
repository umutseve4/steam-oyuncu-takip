# 🔎 SQL Analizi

_Otomatik üretildi: 20.12.2026 17:09 UTC · sorgular: [`queries.sql`](../queries.sql)_

## 1. Her oyunun en kalabalık olduğu saat (UTC, ortalamaya göre)

| oyun | zirve_saat_utc | zirve_saat_tr | ort_oyuncu | olcum |
|---|---|---|---|---|
| Rainbow Six Siege | 20:00 | 23:00 | 74,665 | 11 |
| Watch Dogs 2 | 15:00 | 18:00 | 5,075 | 5 |
| Titanfall 2 | 13:00 | 16:00 | 2,082 | 7 |
| Watch Dogs | 15:00 | 18:00 | 1,662 | 5 |
| Star Wars Battlefront II | 17:00 | 20:00 | 1,547 | 12 |

## 2. Günlük ortalama ve günlük değişim (%) — LAG window function

| oyun | gun | gunluk_ort | degisim_yuzde |
|---|---|---|---|
| Rainbow Six Siege | 2026-12-20 | 63,526 | -4.7 |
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
| Rainbow Six Siege | 2026-11-04 | 47,149 | -9 |
| Rainbow Six Siege | 2026-11-03 | 51,827 | -5.6 |
| Rainbow Six Siege | 2026-11-02 | 54,905 | -12.9 |
| Rainbow Six Siege | 2026-11-01 | 63,002 | 2.9 |

## 3. Her ölçümde oyunların sıralaması (son 5 ölçüm) — DENSE_RANK

| zaman_utc | oyun | oyuncu | sira |
|---|---|---|---|
| 2026-12-20T17:09:41+00:00 | Rainbow Six Siege | 67,524 | 1 |
| 2026-12-20T17:09:41+00:00 | Star Wars Battlefront II | 2,315 | 2 |
| 2026-12-20T17:09:41+00:00 | Titanfall 2 | 1,738 | 3 |
| 2026-12-20T17:09:41+00:00 | Watch Dogs 2 | 1,552 | 4 |
| 2026-12-20T17:09:41+00:00 | Watch Dogs | 777 | 5 |
| 2026-12-20T11:57:32+00:00 | Rainbow Six Siege | 45,292 | 1 |
| 2026-12-20T11:57:32+00:00 | Titanfall 2 | 2,323 | 2 |
| 2026-12-20T11:57:32+00:00 | Watch Dogs 2 | 2,049 | 3 |
| 2026-12-20T11:57:32+00:00 | Star Wars Battlefront II | 1,500 | 4 |
| 2026-12-20T11:57:32+00:00 | Watch Dogs | 630 | 5 |
| 2026-12-20T05:58:27+00:00 | Rainbow Six Siege | 67,392 | 1 |
| 2026-12-20T05:58:27+00:00 | Titanfall 2 | 2,438 | 2 |
| 2026-12-20T05:58:27+00:00 | Watch Dogs 2 | 1,645 | 3 |
| 2026-12-20T05:58:27+00:00 | Star Wars Battlefront II | 1,342 | 4 |
| 2026-12-20T05:58:27+00:00 | Watch Dogs | 491 | 5 |
| 2026-12-20T00:43:10+00:00 | Rainbow Six Siege | 73,895 | 1 |
| 2026-12-20T00:43:10+00:00 | Star Wars Battlefront II | 1,776 | 2 |
| 2026-12-20T00:43:10+00:00 | Titanfall 2 | 1,239 | 3 |
| 2026-12-20T00:43:10+00:00 | Watch Dogs 2 | 929 | 4 |
| 2026-12-20T00:43:10+00:00 | Watch Dogs | 438 | 5 |
| 2026-12-19T21:57:00+00:00 | Rainbow Six Siege | 85,374 | 1 |
| 2026-12-19T21:57:00+00:00 | Star Wars Battlefront II | 2,246 | 2 |
| 2026-12-19T21:57:00+00:00 | Titanfall 2 | 1,393 | 3 |
| 2026-12-19T21:57:00+00:00 | Watch Dogs 2 | 1,173 | 4 |
| 2026-12-19T21:57:00+00:00 | Watch Dogs | 621 | 5 |

## 4. Oynaklık: hangi oyunun oyuncu sayısı en çok dalgalanıyor? (max-min / ortalama)

| oyun | min | max | ort | dalga_yuzde |
|---|---|---|---|---|
| Watch Dogs 2 | 682 | 8,619 | 2,143 | 370.3 |
| Watch Dogs | 0 | 2,131 | 782 | 272.6 |
| Titanfall 2 | 628 | 3,082 | 1,302 | 188.5 |
| Star Wars Battlefront II | 398 | 2,315 | 1,070 | 179.2 |
| Rainbow Six Siege | 23,921 | 92,550 | 56,310 | 121.9 |

## 5. Hafta içi vs hafta sonu ortalaması

| oyun | hafta_sonu | hafta_ici |
|---|---|---|
| Rainbow Six Siege | 63,827 | 52,364 |
| Star Wars Battlefront II | 1,315 | 941 |
| Titanfall 2 | 1,617 | 1,136 |
| Watch Dogs | 908 | 715 |
| Watch Dogs 2 | 2,510 | 1,950 |

## 6. Mağaza verisi: fiyat, indirim, yorum puanı + anlık oyuncu (JOIN)

| oyun | anlik_oyuncu | fiyat | para_birimi | indirim_yuzde | toplam_yorum | olumlu_yuzde | steam_puani |
|---|---|---|---|---|---|---|---|
| Rainbow Six Siege | 67,524 | 0 | FREE | 0 | – | – | – |
| Star Wars Battlefront II | 2,315 | 3.99 | USD | 90 | – | – | – |
| Titanfall 2 | 1,738 | 4.49 | USD | 85 | – | – | – |
| Watch Dogs 2 | 1,552 | 5.99 | USD | 85 | – | – | – |
| Watch Dogs | 777 | 3.99 | USD | 75 | – | – | – |

## 7. İndirim etkisi: indirimli günlerde oyuncu sayısı artıyor mu? (JOIN + koşullu AVG)

| oyun | indirimli_gun | normal_gun | max_indirim_yuzde | ort_indirimli | ort_normal | fark_yuzde |
|---|---|---|---|---|---|---|
| Titanfall 2 | 21 | 56 | 85 | 1,768 | 1,156 | 52.9 |
| Watch Dogs 2 | 21 | 56 | 95 | 2,700 | 1,815 | 48.7 |
| Watch Dogs | 21 | 56 | 90 | 866 | 688 | 25.9 |
| Star Wars Battlefront II | 21 | 56 | 90 | 1,110 | 1,022 | 8.6 |
| Rainbow Six Siege | 0 | 77 | 0 | – | 54,562 | – |

## 8. İndirim × oyuncu sayısı korelasyonu (Pearson r, Python)

| oyun | gun_sayisi | pearson_r | yorum |
|---|---|---|---|
| Rainbow Six Siege | 77 | – | hesaplanamadı (indirim hiç değişmedi) |
| Star Wars Battlefront II | 77 | +0.200 | çok zayıf pozitif |
| Titanfall 2 | 77 | +0.650 | güçlü pozitif |
| Watch Dogs | 77 | +0.290 | zayıf pozitif |
| Watch Dogs 2 | 77 | +0.412 | orta pozitif |

> r ≈ +1: indirim arttıkça oyuncu artıyor · r ≈ 0: ilişki yok · r ≈ −1: ters ilişki. Korelasyon nedensellik değildir; birkaç günlük veriyle sonuç güvenilir olmaz.
