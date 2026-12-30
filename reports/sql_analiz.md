# 🔎 SQL Analizi

_Otomatik üretildi: 30.12.2026 15:54 UTC · sorgular: [`queries.sql`](../queries.sql)_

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
| Rainbow Six Siege | 2026-12-30 | 69,968 | 1.2 |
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
| Rainbow Six Siege | 2026-11-12 | 45,640 | -10.6 |
| Rainbow Six Siege | 2026-11-11 | 51,068 | 7.6 |

## 3. Her ölçümde oyunların sıralaması (son 5 ölçüm) — DENSE_RANK

| zaman_utc | oyun | oyuncu | sira |
|---|---|---|---|
| 2026-12-30T15:54:57+00:00 | Rainbow Six Siege | 61,490 | 1 |
| 2026-12-30T15:54:57+00:00 | Star Wars Battlefront II | 2,336 | 2 |
| 2026-12-30T15:54:57+00:00 | Titanfall 2 | 2,084 | 3 |
| 2026-12-30T15:54:57+00:00 | Watch Dogs 2 | 1,522 | 4 |
| 2026-12-30T15:54:57+00:00 | Watch Dogs | 614 | 5 |
| 2026-12-30T07:44:27+00:00 | Rainbow Six Siege | 54,842 | 1 |
| 2026-12-30T07:44:27+00:00 | Titanfall 2 | 1,584 | 2 |
| 2026-12-30T07:44:27+00:00 | Star Wars Battlefront II | 1,195 | 3 |
| 2026-12-30T07:44:27+00:00 | Watch Dogs 2 | 1,003 | 4 |
| 2026-12-30T07:44:27+00:00 | Watch Dogs | 384 | 5 |
| 2026-12-30T00:16:49+00:00 | Rainbow Six Siege | 93,573 | 1 |
| 2026-12-30T00:16:49+00:00 | Star Wars Battlefront II | 2,305 | 2 |
| 2026-12-30T00:16:49+00:00 | Titanfall 2 | 1,534 | 3 |
| 2026-12-30T00:16:49+00:00 | Watch Dogs 2 | 819 | 4 |
| 2026-12-30T00:16:49+00:00 | Watch Dogs | 448 | 5 |
| 2026-12-29T18:39:20+00:00 | Rainbow Six Siege | 77,661 | 1 |
| 2026-12-29T18:39:20+00:00 | Star Wars Battlefront II | 2,648 | 2 |
| 2026-12-29T18:39:20+00:00 | Titanfall 2 | 1,758 | 3 |
| 2026-12-29T18:39:20+00:00 | Watch Dogs 2 | 1,248 | 4 |
| 2026-12-29T18:39:20+00:00 | Watch Dogs | 676 | 5 |
| 2026-12-29T10:39:02+00:00 | Rainbow Six Siege | 36,928 | 1 |
| 2026-12-29T10:39:02+00:00 | Titanfall 2 | 1,717 | 2 |
| 2026-12-29T10:39:02+00:00 | Watch Dogs 2 | 1,233 | 3 |
| 2026-12-29T10:39:02+00:00 | Star Wars Battlefront II | 1,198 | 4 |
| 2026-12-29T10:39:02+00:00 | Watch Dogs | 421 | 5 |

## 4. Oynaklık: hangi oyunun oyuncu sayısı en çok dalgalanıyor? (max-min / ortalama)

| oyun | min | max | ort | dalga_yuzde |
|---|---|---|---|---|
| Watch Dogs 2 | 682 | 8,619 | 2,032 | 390.6 |
| Watch Dogs | 0 | 2,131 | 753 | 283.1 |
| Star Wars Battlefront II | 398 | 3,176 | 1,169 | 237.6 |
| Titanfall 2 | 628 | 3,082 | 1,350 | 181.8 |
| Rainbow Six Siege | 23,921 | 96,256 | 57,754 | 125.2 |

## 5. Hafta içi vs hafta sonu ortalaması

| oyun | hafta_sonu | hafta_ici |
|---|---|---|
| Rainbow Six Siege | 64,763 | 54,266 |
| Star Wars Battlefront II | 1,392 | 1,058 |
| Titanfall 2 | 1,657 | 1,197 |
| Watch Dogs | 884 | 688 |
| Watch Dogs 2 | 2,418 | 1,840 |

## 6. Mağaza verisi: fiyat, indirim, yorum puanı + anlık oyuncu (JOIN)

| oyun | anlik_oyuncu | fiyat | para_birimi | indirim_yuzde | toplam_yorum | olumlu_yuzde | steam_puani |
|---|---|---|---|---|---|---|---|
| Rainbow Six Siege | 61,490 | 0 | FREE | 0 | – | – | – |
| Star Wars Battlefront II | 2,336 | 3.99 | USD | 90 | – | – | – |
| Titanfall 2 | 2,084 | 4.49 | USD | 85 | – | – | – |
| Watch Dogs 2 | 1,522 | 5.99 | USD | 85 | – | – | – |
| Watch Dogs | 614 | 3.99 | USD | 75 | – | – | – |

## 7. İndirim etkisi: indirimli günlerde oyuncu sayısı artıyor mu? (JOIN + koşullu AVG)

| oyun | indirimli_gun | normal_gun | max_indirim_yuzde | ort_indirimli | ort_normal | fark_yuzde |
|---|---|---|---|---|---|---|
| Titanfall 2 | 31 | 56 | 85 | 1,745 | 1,156 | 50.9 |
| Star Wars Battlefront II | 31 | 56 | 90 | 1,367 | 1,022 | 33.8 |
| Watch Dogs 2 | 31 | 56 | 95 | 2,211 | 1,815 | 21.8 |
| Watch Dogs | 31 | 56 | 90 | 758 | 688 | 10.2 |
| Rainbow Six Siege | 0 | 87 | 0 | – | 56,170 | – |

## 8. İndirim × oyuncu sayısı korelasyonu (Pearson r, Python)

| oyun | gun_sayisi | pearson_r | yorum |
|---|---|---|---|
| Rainbow Six Siege | 87 | – | hesaplanamadı (indirim hiç değişmedi) |
| Star Wars Battlefront II | 87 | +0.520 | orta pozitif |
| Titanfall 2 | 87 | +0.667 | güçlü pozitif |
| Watch Dogs | 87 | +0.155 | çok zayıf pozitif |
| Watch Dogs 2 | 87 | +0.218 | zayıf pozitif |

> r ≈ +1: indirim arttıkça oyuncu artıyor · r ≈ 0: ilişki yok · r ≈ −1: ters ilişki. Korelasyon nedensellik değildir; birkaç günlük veriyle sonuç güvenilir olmaz.
