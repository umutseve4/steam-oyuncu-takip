# 🔎 SQL Analizi

_Otomatik üretildi: 27.12.2026 08:29 UTC · sorgular: [`queries.sql`](../queries.sql)_

## 1. Her oyunun en kalabalık olduğu saat (UTC, ortalamaya göre)

| oyun | zirve_saat_utc | zirve_saat_tr | ort_oyuncu | olcum |
|---|---|---|---|---|
| Rainbow Six Siege | 20:00 | 23:00 | 74,665 | 11 |
| Watch Dogs 2 | 15:00 | 18:00 | 4,509 | 6 |
| Titanfall 2 | 13:00 | 16:00 | 2,159 | 8 |
| Star Wars Battlefront II | 17:00 | 20:00 | 1,692 | 15 |
| Watch Dogs | 15:00 | 18:00 | 1,493 | 6 |

## 2. Günlük ortalama ve günlük değişim (%) — LAG window function

| oyun | gun | gunluk_ort | degisim_yuzde |
|---|---|---|---|
| Rainbow Six Siege | 2026-12-27 | 68,474 | -3.4 |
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
| Rainbow Six Siege | 2026-11-12 | 45,640 | -10.6 |
| Rainbow Six Siege | 2026-11-11 | 51,068 | 7.6 |
| Rainbow Six Siege | 2026-11-10 | 47,464 | -1.9 |
| Rainbow Six Siege | 2026-11-09 | 48,402 | -20.8 |
| Rainbow Six Siege | 2026-11-08 | 61,110 | -1.7 |

## 3. Her ölçümde oyunların sıralaması (son 5 ölçüm) — DENSE_RANK

| zaman_utc | oyun | oyuncu | sira |
|---|---|---|---|
| 2026-12-27T08:29:54+00:00 | Rainbow Six Siege | 52,618 | 1 |
| 2026-12-27T08:29:54+00:00 | Titanfall 2 | 2,291 | 2 |
| 2026-12-27T08:29:54+00:00 | Watch Dogs 2 | 1,685 | 3 |
| 2026-12-27T08:29:54+00:00 | Star Wars Battlefront II | 1,239 | 4 |
| 2026-12-27T08:29:54+00:00 | Watch Dogs | 540 | 5 |
| 2026-12-27T01:17:07+00:00 | Rainbow Six Siege | 84,330 | 1 |
| 2026-12-27T01:17:07+00:00 | Star Wars Battlefront II | 2,057 | 2 |
| 2026-12-27T01:17:07+00:00 | Titanfall 2 | 1,610 | 3 |
| 2026-12-27T01:17:07+00:00 | Watch Dogs 2 | 914 | 4 |
| 2026-12-27T01:17:07+00:00 | Watch Dogs | 491 | 5 |
| 2026-12-26T21:39:18+00:00 | Rainbow Six Siege | 91,029 | 1 |
| 2026-12-26T21:39:18+00:00 | Star Wars Battlefront II | 2,871 | 2 |
| 2026-12-26T21:39:18+00:00 | Titanfall 2 | 1,845 | 3 |
| 2026-12-26T21:39:18+00:00 | Watch Dogs 2 | 1,222 | 4 |
| 2026-12-26T21:39:18+00:00 | Watch Dogs | 654 | 5 |
| 2026-12-26T17:57:25+00:00 | Rainbow Six Siege | 69,685 | 1 |
| 2026-12-26T17:57:25+00:00 | Star Wars Battlefront II | 2,496 | 2 |
| 2026-12-26T17:57:25+00:00 | Titanfall 2 | 2,030 | 3 |
| 2026-12-26T17:57:25+00:00 | Watch Dogs 2 | 1,618 | 4 |
| 2026-12-26T17:57:25+00:00 | Watch Dogs | 736 | 5 |
| 2026-12-26T12:42:09+00:00 | Rainbow Six Siege | 45,454 | 1 |
| 2026-12-26T12:42:09+00:00 | Titanfall 2 | 2,996 | 2 |
| 2026-12-26T12:42:09+00:00 | Watch Dogs 2 | 2,174 | 3 |
| 2026-12-26T12:42:09+00:00 | Star Wars Battlefront II | 1,566 | 4 |
| 2026-12-26T12:42:09+00:00 | Watch Dogs | 666 | 5 |

## 4. Oynaklık: hangi oyunun oyuncu sayısı en çok dalgalanıyor? (max-min / ortalama)

| oyun | min | max | ort | dalga_yuzde |
|---|---|---|---|---|
| Watch Dogs 2 | 682 | 8,619 | 2,064 | 384.5 |
| Watch Dogs | 0 | 2,131 | 760 | 280.3 |
| Star Wars Battlefront II | 398 | 2,871 | 1,134 | 218.1 |
| Titanfall 2 | 628 | 3,082 | 1,335 | 183.8 |
| Rainbow Six Siege | 23,921 | 92,550 | 57,217 | 119.9 |

## 5. Hafta içi vs hafta sonu ortalaması

| oyun | hafta_sonu | hafta_ici |
|---|---|---|
| Rainbow Six Siege | 64,473 | 53,516 |
| Star Wars Battlefront II | 1,365 | 1,016 |
| Titanfall 2 | 1,649 | 1,175 |
| Watch Dogs | 887 | 696 |
| Watch Dogs 2 | 2,437 | 1,874 |

## 6. Mağaza verisi: fiyat, indirim, yorum puanı + anlık oyuncu (JOIN)

| oyun | anlik_oyuncu | fiyat | para_birimi | indirim_yuzde | toplam_yorum | olumlu_yuzde | steam_puani |
|---|---|---|---|---|---|---|---|
| Rainbow Six Siege | 52,618 | 0 | FREE | 0 | – | – | – |
| Titanfall 2 | 2,291 | 4.49 | USD | 85 | – | – | – |
| Watch Dogs 2 | 1,685 | 5.99 | USD | 85 | – | – | – |
| Star Wars Battlefront II | 1,239 | 3.99 | USD | 90 | – | – | – |
| Watch Dogs | 540 | 3.99 | USD | 75 | – | – | – |

## 7. İndirim etkisi: indirimli günlerde oyuncu sayısı artıyor mu? (JOIN + koşullu AVG)

| oyun | indirimli_gun | normal_gun | max_indirim_yuzde | ort_indirimli | ort_normal | fark_yuzde |
|---|---|---|---|---|---|---|
| Titanfall 2 | 28 | 56 | 85 | 1,748 | 1,156 | 51.1 |
| Watch Dogs 2 | 28 | 56 | 95 | 2,329 | 1,815 | 28.3 |
| Star Wars Battlefront II | 28 | 56 | 90 | 1,281 | 1,022 | 25.4 |
| Watch Dogs | 28 | 56 | 90 | 782 | 688 | 13.6 |
| Rainbow Six Siege | 0 | 84 | 0 | – | 55,577 | – |

## 8. İndirim × oyuncu sayısı korelasyonu (Pearson r, Python)

| oyun | gun_sayisi | pearson_r | yorum |
|---|---|---|---|
| Rainbow Six Siege | 84 | – | hesaplanamadı (indirim hiç değişmedi) |
| Star Wars Battlefront II | 84 | +0.450 | orta pozitif |
| Titanfall 2 | 84 | +0.657 | güçlü pozitif |
| Watch Dogs | 84 | +0.187 | çok zayıf pozitif |
| Watch Dogs 2 | 84 | +0.269 | zayıf pozitif |

> r ≈ +1: indirim arttıkça oyuncu artıyor · r ≈ 0: ilişki yok · r ≈ −1: ters ilişki. Korelasyon nedensellik değildir; birkaç günlük veriyle sonuç güvenilir olmaz.
