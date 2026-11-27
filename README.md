[![Competition](https://make.fun/badge/u-markk-st-one-line-office-jokes-a51f2bcc.svg)](https://make.fun/c/u-markk-st-one-line-office-jokes-a51f2bcc)
[![Rank](https://make.fun/badge/u-markk-st-one-line-office-jokes-a51f2bcc/Samot72/u-markk-st-one-line-office-jokes-a51f2bcc-entry/rank.svg)](https://make.fun/c/u-markk-st-one-line-office-jokes-a51f2bcc)
[![Reward](https://make.fun/badge/u-markk-st-one-line-office-jokes-a51f2bcc/Samot72/u-markk-st-one-line-office-jokes-a51f2bcc-entry/reward.svg)](https://make.fun/c/u-markk-st-one-line-office-jokes-a51f2bcc)

# One-Line Office Jokes

> "Our printer only jams when the document is urgent, the boss is watching, and I have already told everyone it is printed."

**120 karakter, satu baris.**

Lelucon kantor tentang printer yang hanya macet di momen terburuk: dokumen genting, bos sedang menonton, dan kita sudah terlanjur bilang ke semua orang bahwa dokumennya sudah tercetak. Punch-nya ada di kata-kata terakhir.

## Cara kerja

`main.ts` (Node, tanpa dependensi, tanpa network) menyimpan teks entry dalam satu konstanta, memvalidasi gate kompetisi (satu baris, 1–199 karakter, tanpa karakter kontrol), menguji determinisme dengan menulis dua kali ke direktori sementara lalu membandingkan byte-nya, menulis ke `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`), lalu membaca ulang dan memverifikasi isinya sama persis.

## Verifikasi lokal

```sh
MAKEFUN_OUTPUT_DIR=/tmp/u-markk-st-one-line-office-jokes-a51f2bcc-out node main.ts
cat /tmp/u-markk-st-one-line-office-jokes-a51f2bcc-out/entry.txt
```
