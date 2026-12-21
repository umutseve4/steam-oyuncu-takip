# 🔎 SQL Analizi

_Otomatik üretildi: 21.12.2026 01:01 UTC · sorgular: [`queries.sql`](../queries.sql)_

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
| Rainbow Six Siege | 2026-12-21 | 78,714 | 13.6 |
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
| Rainbow Six Siege | 2026-11-04 | 47,149 | -9 |
| Rainbow Six Siege | 2026-11-03 | 51,827 | -5.6 |
| Rainbow Six Siege | 2026-11-02 | 54,905 | -12.9 |

## 3. Her ölçümde oyunların sıralaması (son 5 ölçüm) — DENSE_RANK

| zaman_utc | oyun | oyuncu | sira |
|---|---|---|---|
| 2026-12-21T01:00:01+00:00 | Rainbow Six Siege | 78,714 | 1 |
| 2026-12-21T01:00:01+00:00 | Star Wars Battlefront II | 1,673 | 2 |
| 2026-12-21T01:00:01+00:00 | Titanfall 2 | 1,147 | 3 |
| 2026-12-21T01:00:01+00:00 | Watch Dogs 2 | 790 | 4 |
| 2026-12-21T01:00:01+00:00 | Watch Dogs | 429 | 5 |
| 2026-12-20T21:19:07+00:00 | Rainbow Six Siege | 92,201 | 1 |
| 2026-12-20T21:19:07+00:00 | Star Wars Battlefront II | 2,437 | 2 |
| 2026-12-20T21:19:07+00:00 | Titanfall 2 | 1,493 | 3 |
| 2026-12-20T21:19:07+00:00 | Watch Dogs 2 | 1,138 | 4 |
| 2026-12-20T21:19:07+00:00 | Watch Dogs | 617 | 5 |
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

## 4. Oynaklık: hangi oyunun oyuncu sayısı en çok dalgalanıyor? (max-min / ortalama)

| oyun | min | max | ort | dalga_yuzde |
|---|---|---|---|---|
| Watch Dogs 2 | 682 | 8,619 | 2,135 | 371.8 |
| Watch Dogs | 0 | 2,131 | 780 | 273.3 |
| Star Wars Battlefront II | 398 | 2,437 | 1,077 | 189.4 |
| Titanfall 2 | 628 | 3,082 | 1,302 | 188.5 |
| Rainbow Six Siege | 23,921 | 92,550 | 56,520 | 121.4 |

## 5. Hafta içi vs hafta sonu ortalaması

| oyun | hafta_sonu | hafta_ici |
|---|---|---|
| Rainbow Six Siege | 64,123 | 52,509 |
| Star Wars Battlefront II | 1,326 | 945 |
| Titanfall 2 | 1,616 | 1,136 |
| Watch Dogs | 905 | 714 |
| Watch Dogs 2 | 2,496 | 1,944 |

## 6. Mağaza verisi: fiyat, indirim, yorum puanı + anlık oyuncu (JOIN)

| oyun | anlik_oyuncu | fiyat | para_birimi | indirim_yuzde | toplam_yorum | olumlu_yuzde | steam_puani |
|---|---|---|---|---|---|---|---|
| Rainbow Six Siege | 78,714 | 0 | FREE | 0 | – | – | – |
| Star Wars Battlefront II | 1,673 | 3.99 | USD | 90 | – | – | – |
| Titanfall 2 | 1,147 | 4.49 | USD | 85 | – | – | – |
| Watch Dogs 2 | 790 | 5.99 | USD | 85 | – | – | – |
| Watch Dogs | 429 | 3.99 | USD | 75 | – | – | – |

## 7. İndirim etkisi: indirimli günlerde oyuncu sayısı artıyor mu? (JOIN + koşullu AVG)

| oyun | indirimli_gun | normal_gun | max_indirim_yuzde | ort_indirimli | ort_normal | fark_yuzde |
|---|---|---|---|---|---|---|
| Titanfall 2 | 22 | 56 | 85 | 1,736 | 1,156 | 50.1 |
| Watch Dogs 2 | 22 | 56 | 95 | 2,609 | 1,815 | 43.7 |
| Watch Dogs | 22 | 56 | 90 | 847 | 688 | 23 |
| Star Wars Battlefront II | 22 | 56 | 90 | 1,142 | 1,022 | 11.8 |
| Rainbow Six Siege | 0 | 78 | 0 | – | 54,945 | – |

## 8. İndirim × oyuncu sayısı korelasyonu (Pearson r, Python)

| oyun | gun_sayisi | pearson_r | yorum |
|---|---|---|---|
| Rainbow Six Siege | 78 | – | hesaplanamadı (indirim hiç değişmedi) |
| Star Wars Battlefront II | 78 | +0.257 | zayıf pozitif |
| Titanfall 2 | 78 | +0.627 | güçlü pozitif |
| Watch Dogs | 78 | +0.266 | zayıf pozitif |
| Watch Dogs 2 | 78 | +0.376 | zayıf pozitif |

> r ≈ +1: indirim arttıkça oyuncu artıyor · r ≈ 0: ilişki yok · r ≈ −1: ters ilişki. Korelasyon nedensellik değildir; birkaç günlük veriyle sonuç güvenilir olmaz.
