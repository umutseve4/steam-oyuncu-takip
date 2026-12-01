# 🔎 SQL Analizi

_Otomatik üretildi: 01.12.2026 09:55 UTC · sorgular: [`queries.sql`](../queries.sql)_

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

## 3. Her ölçümde oyunların sıralaması (son 5 ölçüm) — DENSE_RANK

| zaman_utc | oyun | oyuncu | sira |
|---|---|---|---|
| 2026-12-01T09:53:15+00:00 | Rainbow Six Siege | 24,300 | 1 |
| 2026-12-01T09:53:15+00:00 | Titanfall 2 | 2,071 | 2 |
| 2026-12-01T09:53:15+00:00 | Watch Dogs 2 | 2,067 | 3 |
| 2026-12-01T09:53:15+00:00 | Star Wars Battlefront II | 600 | 4 |
| 2026-12-01T09:53:15+00:00 | Watch Dogs | 575 | 5 |
| 2026-11-30T21:00:01+00:00 | Rainbow Six Siege | 57,052 | 1 |
| 2026-11-30T21:00:01+00:00 | Watch Dogs 2 | 1,711 | 2 |
| 2026-11-30T21:00:01+00:00 | Star Wars Battlefront II | 1,480 | 3 |
| 2026-11-30T21:00:01+00:00 | Titanfall 2 | 1,352 | 4 |
| 2026-11-30T21:00:01+00:00 | Watch Dogs | 783 | 5 |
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

## 4. Oynaklık: hangi oyunun oyuncu sayısı en çok dalgalanıyor? (max-min / ortalama)

| oyun | min | max | ort | dalga_yuzde |
|---|---|---|---|---|
| Watch Dogs 2 | 685 | 8,619 | 2,272 | 349.2 |
| Watch Dogs | 0 | 2,131 | 827 | 257.6 |
| Titanfall 2 | 628 | 3,082 | 1,267 | 193.7 |
| Star Wars Battlefront II | 398 | 2,156 | 1,049 | 167.6 |
| Rainbow Six Siege | 23,921 | 91,821 | 55,381 | 122.6 |

## 5. Hafta içi vs hafta sonu ortalaması

| oyun | hafta_sonu | hafta_ici |
|---|---|---|
| Rainbow Six Siege | 63,013 | 51,539 |
| Star Wars Battlefront II | 1,274 | 936 |
| Titanfall 2 | 1,558 | 1,121 |
| Watch Dogs | 968 | 756 |
| Watch Dogs 2 | 2,677 | 2,068 |

## 6. Mağaza verisi: fiyat, indirim, yorum puanı + anlık oyuncu (JOIN)

| oyun | anlik_oyuncu | fiyat | para_birimi | indirim_yuzde | toplam_yorum | olumlu_yuzde | steam_puani |
|---|---|---|---|---|---|---|---|
| Rainbow Six Siege | 24,300 | 0 | FREE | 0 | – | – | – |
| Titanfall 2 | 2,071 | 4.49 | USD | 85 | – | – | – |
| Watch Dogs 2 | 2,067 | 5.99 | USD | 85 | – | – | – |
| Star Wars Battlefront II | 600 | 7.99 | USD | 80 | – | – | – |
| Watch Dogs | 575 | 3.99 | USD | 75 | – | – | – |

## 7. İndirim etkisi: indirimli günlerde oyuncu sayısı artıyor mu? (JOIN + koşullu AVG)

| oyun | indirimli_gun | normal_gun | max_indirim_yuzde | ort_indirimli | ort_normal | fark_yuzde |
|---|---|---|---|---|---|---|
| Titanfall 2 | 16 | 42 | 85 | 1,763 | 1,096 | 60.9 |
| Watch Dogs 2 | 17 | 41 | 95 | 2,982 | 1,904 | 56.6 |
| Watch Dogs | 17 | 41 | 90 | 944 | 735 | 28.5 |
| Star Wars Battlefront II | 16 | 42 | 80 | 1,093 | 1,016 | 7.6 |
| Rainbow Six Siege | 0 | 58 | 0 | – | 53,512 | – |

## 8. İndirim × oyuncu sayısı korelasyonu (Pearson r, Python)

| oyun | gun_sayisi | pearson_r | yorum |
|---|---|---|---|
| Rainbow Six Siege | 58 | – | hesaplanamadı (indirim hiç değişmedi) |
| Star Wars Battlefront II | 58 | +0.180 | çok zayıf pozitif |
| Titanfall 2 | 58 | +0.734 | güçlü pozitif |
| Watch Dogs | 58 | +0.321 | zayıf pozitif |
| Watch Dogs 2 | 58 | +0.473 | orta pozitif |

> r ≈ +1: indirim arttıkça oyuncu artıyor · r ≈ 0: ilişki yok · r ≈ −1: ters ilişki. Korelasyon nedensellik değildir; birkaç günlük veriyle sonuç güvenilir olmaz.
