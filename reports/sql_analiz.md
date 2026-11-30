# 🔎 SQL Analizi

_Otomatik üretildi: 30.11.2026 07:23 UTC · sorgular: [`queries.sql`](../queries.sql)_

## 1. Her oyunun en kalabalık olduğu saat (UTC, ortalamaya göre)

| oyun | zirve_saat_utc | zirve_saat_tr | ort_oyuncu | olcum |
|---|---|---|---|---|
| Rainbow Six Siege | 20:00 | 23:00 | 74,665 | 11 |
| Watch Dogs 2 | 15:00 | 18:00 | 5,075 | 5 |
| Titanfall 2 | 15:00 | 18:00 | 1,972 | 5 |
| Watch Dogs | 15:00 | 18:00 | 1,662 | 5 |
| Star Wars Battlefront II | 19:00 | 22:00 | 1,554 | 7 |

## 2. Günlük ortalama ve günlük değişim (%) — LAG window function

| oyun | gun | gunluk_ort | degisim_yuzde |
|---|---|---|---|
| Rainbow Six Siege | 2026-11-30 | 29,179 | -47.8 |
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
| Rainbow Six Siege | 2026-10-29 | 51,878 | 5.1 |
| Rainbow Six Siege | 2026-10-28 | 49,379 | -11.8 |
| Rainbow Six Siege | 2026-10-27 | 55,996 | 13.6 |
| Rainbow Six Siege | 2026-10-26 | 49,313 | -29.3 |
| Rainbow Six Siege | 2026-10-25 | 69,753 | 4.5 |
| Rainbow Six Siege | 2026-10-24 | 66,776 | 18.2 |
| Rainbow Six Siege | 2026-10-23 | 56,497 | 9 |
| Rainbow Six Siege | 2026-10-22 | 51,832 | 0.8 |
| Rainbow Six Siege | 2026-10-21 | 51,423 | -1.5 |
| Rainbow Six Siege | 2026-10-20 | 52,203 | -9.7 |
| Rainbow Six Siege | 2026-10-19 | 57,819 | -18.8 |
| Rainbow Six Siege | 2026-10-18 | 71,219 | 2.3 |
| Rainbow Six Siege | 2026-10-17 | 69,613 | 15 |
| Rainbow Six Siege | 2026-10-16 | 60,516 | 11.3 |
| Rainbow Six Siege | 2026-10-15 | 54,362 | 3.6 |
| Rainbow Six Siege | 2026-10-14 | 52,483 | -1.4 |
| Rainbow Six Siege | 2026-10-13 | 53,235 | -10.1 |
| Rainbow Six Siege | 2026-10-12 | 59,244 | -13.6 |

## 3. Her ölçümde oyunların sıralaması (son 5 ölçüm) — DENSE_RANK

| zaman_utc | oyun | oyuncu | sira |
|---|---|---|---|
| 2026-11-30T07:21:18+00:00 | Rainbow Six Siege | 29,179 | 1 |
| 2026-11-30T07:21:18+00:00 | Watch Dogs 2 | 1,608 | 2 |
| 2026-11-30T07:21:18+00:00 | Titanfall 2 | 1,503 | 3 |
| 2026-11-30T07:21:18+00:00 | Star Wars Battlefront II | 593 | 4 |
| 2026-11-30T07:21:18+00:00 | Watch Dogs | 544 | 5 |
| 2026-11-29T23:51:05+00:00 | Rainbow Six Siege | 63,224 | 1 |
| 2026-11-29T23:51:05+00:00 | Star Wars Battlefront II | 1,491 | 2 |
| 2026-11-29T23:51:05+00:00 | Watch Dogs 2 | 1,472 | 3 |
| 2026-11-29T23:51:05+00:00 | Titanfall 2 | 1,404 | 4 |
| 2026-11-29T23:51:05+00:00 | Watch Dogs | 786 | 5 |
| 2026-11-29T17:32:09+00:00 | Rainbow Six Siege | 59,058 | 1 |
| 2026-11-29T17:32:09+00:00 | Watch Dogs 2 | 2,870 | 2 |
| 2026-11-29T17:32:09+00:00 | Titanfall 2 | 2,036 | 3 |
| 2026-11-29T17:32:09+00:00 | Star Wars Battlefront II | 1,972 | 4 |
| 2026-11-29T17:32:09+00:00 | Watch Dogs | 1,207 | 5 |
| 2026-11-29T08:28:03+00:00 | Rainbow Six Siege | 39,626 | 1 |
| 2026-11-29T08:28:03+00:00 | Watch Dogs 2 | 3,411 | 2 |
| 2026-11-29T08:28:03+00:00 | Titanfall 2 | 3,082 | 3 |
| 2026-11-29T08:28:03+00:00 | Star Wars Battlefront II | 923 | 4 |
| 2026-11-29T08:28:03+00:00 | Watch Dogs | 912 | 5 |
| 2026-11-29T00:18:52+00:00 | Rainbow Six Siege | 61,869 | 1 |
| 2026-11-29T00:18:52+00:00 | Watch Dogs 2 | 1,791 | 2 |
| 2026-11-29T00:18:52+00:00 | Titanfall 2 | 1,624 | 3 |
| 2026-11-29T00:18:52+00:00 | Star Wars Battlefront II | 1,553 | 4 |
| 2026-11-29T00:18:52+00:00 | Watch Dogs | 800 | 5 |

## 4. Oynaklık: hangi oyunun oyuncu sayısı en çok dalgalanıyor? (max-min / ortalama)

| oyun | min | max | ort | dalga_yuzde |
|---|---|---|---|---|
| Watch Dogs 2 | 685 | 8,619 | 2,275 | 348.7 |
| Watch Dogs | 0 | 2,131 | 828 | 257.2 |
| Titanfall 2 | 628 | 3,082 | 1,263 | 194.3 |
| Star Wars Battlefront II | 398 | 2,156 | 1,049 | 167.6 |
| Rainbow Six Siege | 23,921 | 91,821 | 55,510 | 122.3 |

## 5. Hafta içi vs hafta sonu ortalaması

| oyun | hafta_sonu | hafta_ici |
|---|---|---|
| Rainbow Six Siege | 63,013 | 51,683 |
| Star Wars Battlefront II | 1,274 | 934 |
| Titanfall 2 | 1,558 | 1,113 |
| Watch Dogs | 968 | 757 |
| Watch Dogs 2 | 2,677 | 2,070 |

## 6. Mağaza verisi: fiyat, indirim, yorum puanı + anlık oyuncu (JOIN)

| oyun | anlik_oyuncu | fiyat | para_birimi | indirim_yuzde | toplam_yorum | olumlu_yuzde | steam_puani |
|---|---|---|---|---|---|---|---|
| Rainbow Six Siege | 29,179 | 0 | FREE | 0 | – | – | – |
| Watch Dogs 2 | 1,608 | 5.99 | USD | 85 | – | – | – |
| Titanfall 2 | 1,503 | 4.49 | USD | 85 | – | – | – |
| Star Wars Battlefront II | 593 | 7.99 | USD | 80 | – | – | – |
| Watch Dogs | 544 | 3.99 | USD | 75 | – | – | – |

## 7. İndirim etkisi: indirimli günlerde oyuncu sayısı artıyor mu? (JOIN + koşullu AVG)

| oyun | indirimli_gun | normal_gun | max_indirim_yuzde | ort_indirimli | ort_normal | fark_yuzde |
|---|---|---|---|---|---|---|
| Watch Dogs 2 | 16 | 41 | 95 | 3,036 | 1,904 | 59.5 |
| Titanfall 2 | 15 | 42 | 85 | 1,748 | 1,096 | 59.5 |
| Watch Dogs | 16 | 41 | 90 | 960 | 735 | 30.6 |
| Star Wars Battlefront II | 15 | 42 | 80 | 1,097 | 1,016 | 7.9 |
| Rainbow Six Siege | 0 | 57 | 0 | – | 53,780 | – |

## 8. İndirim × oyuncu sayısı korelasyonu (Pearson r, Python)

| oyun | gun_sayisi | pearson_r | yorum |
|---|---|---|---|
| Rainbow Six Siege | 57 | – | hesaplanamadı (indirim hiç değişmedi) |
| Star Wars Battlefront II | 57 | +0.184 | çok zayıf pozitif |
| Titanfall 2 | 57 | +0.723 | güçlü pozitif |
| Watch Dogs | 57 | +0.335 | zayıf pozitif |
| Watch Dogs 2 | 57 | +0.484 | orta pozitif |

> r ≈ +1: indirim arttıkça oyuncu artıyor · r ≈ 0: ilişki yok · r ≈ −1: ters ilişki. Korelasyon nedensellik değildir; birkaç günlük veriyle sonuç güvenilir olmaz.
