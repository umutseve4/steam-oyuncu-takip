# 🔎 SQL Analizi

_Otomatik üretildi: 07.12.2026 14:54 UTC · sorgular: [`queries.sql`](../queries.sql)_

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

## 3. Her ölçümde oyunların sıralaması (son 5 ölçüm) — DENSE_RANK

| zaman_utc | oyun | oyuncu | sira |
|---|---|---|---|
| 2026-12-07T14:54:39+00:00 | Rainbow Six Siege | 47,416 | 1 |
| 2026-12-07T14:54:39+00:00 | Watch Dogs 2 | 2,423 | 2 |
| 2026-12-07T14:54:39+00:00 | Titanfall 2 | 1,921 | 3 |
| 2026-12-07T14:54:39+00:00 | Star Wars Battlefront II | 899 | 4 |
| 2026-12-07T14:54:39+00:00 | Watch Dogs | 720 | 5 |
| 2026-12-07T03:09:39+00:00 | Rainbow Six Siege | 77,739 | 1 |
| 2026-12-07T03:09:39+00:00 | Titanfall 2 | 1,221 | 2 |
| 2026-12-07T03:09:39+00:00 | Star Wars Battlefront II | 1,164 | 3 |
| 2026-12-07T03:09:39+00:00 | Watch Dogs 2 | 1,037 | 4 |
| 2026-12-07T03:09:39+00:00 | Watch Dogs | 525 | 5 |
| 2026-12-06T21:40:57+00:00 | Rainbow Six Siege | 92,550 | 1 |
| 2026-12-06T21:40:57+00:00 | Star Wars Battlefront II | 1,626 | 2 |
| 2026-12-06T21:40:57+00:00 | Watch Dogs 2 | 1,325 | 3 |
| 2026-12-06T21:40:57+00:00 | Titanfall 2 | 1,228 | 4 |
| 2026-12-06T21:40:57+00:00 | Watch Dogs | 781 | 5 |
| 2026-12-06T13:03:46+00:00 | Rainbow Six Siege | 55,437 | 1 |
| 2026-12-06T13:03:46+00:00 | Watch Dogs 2 | 2,921 | 2 |
| 2026-12-06T13:03:46+00:00 | Titanfall 2 | 2,392 | 3 |
| 2026-12-06T13:03:46+00:00 | Star Wars Battlefront II | 1,183 | 4 |
| 2026-12-06T13:03:46+00:00 | Watch Dogs | 891 | 5 |
| 2026-12-06T03:51:12+00:00 | Rainbow Six Siege | 83,869 | 1 |
| 2026-12-06T03:51:12+00:00 | Titanfall 2 | 1,942 | 2 |
| 2026-12-06T03:51:12+00:00 | Watch Dogs 2 | 1,726 | 3 |
| 2026-12-06T03:51:12+00:00 | Star Wars Battlefront II | 1,306 | 4 |
| 2026-12-06T03:51:12+00:00 | Watch Dogs | 659 | 5 |

## 4. Oynaklık: hangi oyunun oyuncu sayısı en çok dalgalanıyor? (max-min / ortalama)

| oyun | min | max | ort | dalga_yuzde |
|---|---|---|---|---|
| Watch Dogs 2 | 685 | 8,619 | 2,252 | 352.4 |
| Watch Dogs | 0 | 2,131 | 819 | 260.2 |
| Titanfall 2 | 628 | 3,082 | 1,295 | 189.5 |
| Star Wars Battlefront II | 398 | 2,156 | 1,052 | 167.1 |
| Rainbow Six Siege | 23,921 | 92,550 | 55,765 | 123.1 |

## 5. Hafta içi vs hafta sonu ortalaması

| oyun | hafta_sonu | hafta_ici |
|---|---|---|
| Rainbow Six Siege | 63,765 | 51,615 |
| Star Wars Battlefront II | 1,280 | 934 |
| Titanfall 2 | 1,586 | 1,144 |
| Watch Dogs | 954 | 749 |
| Watch Dogs 2 | 2,636 | 2,052 |

## 6. Mağaza verisi: fiyat, indirim, yorum puanı + anlık oyuncu (JOIN)

| oyun | anlik_oyuncu | fiyat | para_birimi | indirim_yuzde | toplam_yorum | olumlu_yuzde | steam_puani |
|---|---|---|---|---|---|---|---|
| Rainbow Six Siege | 47,416 | 0 | FREE | 0 | – | – | – |
| Watch Dogs 2 | 2,423 | 39.99 | USD | 0 | – | – | – |
| Titanfall 2 | 1,921 | 29.99 | USD | 0 | – | – | – |
| Star Wars Battlefront II | 899 | 39.99 | USD | 0 | – | – | – |
| Watch Dogs | 720 | 15.99 | USD | 0 | – | – | – |

## 7. İndirim etkisi: indirimli günlerde oyuncu sayısı artıyor mu? (JOIN + koşullu AVG)

| oyun | indirimli_gun | normal_gun | max_indirim_yuzde | ort_indirimli | ort_normal | fark_yuzde |
|---|---|---|---|---|---|---|
| Titanfall 2 | 18 | 46 | 85 | 1,766 | 1,154 | 53 |
| Watch Dogs 2 | 18 | 46 | 95 | 2,903 | 1,904 | 52.5 |
| Watch Dogs | 18 | 46 | 90 | 920 | 726 | 26.6 |
| Star Wars Battlefront II | 18 | 46 | 80 | 1,038 | 1,031 | 0.7 |
| Rainbow Six Siege | 0 | 64 | 0 | – | 53,796 | – |

## 8. İndirim × oyuncu sayısı korelasyonu (Pearson r, Python)

| oyun | gun_sayisi | pearson_r | yorum |
|---|---|---|---|
| Rainbow Six Siege | 64 | – | hesaplanamadı (indirim hiç değişmedi) |
| Star Wars Battlefront II | 64 | +0.020 | çok zayıf pozitif |
| Titanfall 2 | 64 | +0.661 | güçlü pozitif |
| Watch Dogs | 64 | +0.305 | zayıf pozitif |
| Watch Dogs 2 | 64 | +0.453 | orta pozitif |

> r ≈ +1: indirim arttıkça oyuncu artıyor · r ≈ 0: ilişki yok · r ≈ −1: ters ilişki. Korelasyon nedensellik değildir; birkaç günlük veriyle sonuç güvenilir olmaz.
