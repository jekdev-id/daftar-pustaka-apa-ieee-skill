# Daftar Pustaka APA 7 / IEEE — Agent Skill

> **English:** Bibliography formatter for AI agents: APA 7 or IEEE references, auto-sorted, DOCX hanging indent, missing-field warnings. Instructions are in Bahasa Indonesia. Works with any AI agent that loads `SKILL.md` skill folders (Claude Code, OpenCode, and others). MIT licensed.

Skill untuk agen AI (format `SKILL.md`). Bagian dari koleksi skill **[JekDev](https://github.com/jekdev-id/JekDev)**.

## Gunanya

Skill agen AI rapikan daftar pustaka ke APA 7 / IEEE, urut otomatis, DOCX hanging indent.

## Fitur

- Gaya APA 7 dan IEEE, bahasa Indonesia atau Inggris
- Urut otomatis (abjad untuk APA, nomor untuk IEEE)
- Judul miring dan hanging indent 1,27 cm di DOCX
- Peringatan field kosong (tidak menebak tahun/halaman/DOI)
- Jenis sumber: jurnal, buku, web, skripsi, prosiding

## Contoh pakai

Minta ke agen kamu, misalnya:

> Rapikan daftar pustaka berikut ke format APA 7 dan simpan sebagai Daftar_Pustaka.docx.

Perintah yang dijalankan agen (dari dalam folder skill):

```sh
python scripts/daftar_pustaka.py sumber.json --gaya apa --docx Daftar_Pustaka.docx
```

Detail lengkap ada di [`SKILL.md`](SKILL.md).

## Cara pasang

Nama folder sebaiknya sama dengan nama skill (`jasa_daftar_pustaka`).

**Claude Code**

```sh
git clone https://github.com/jekdev-id/daftar-pustaka-apa-ieee-skill.git ~/.claude/skills/jasa_daftar_pustaka
```

Untuk satu proyek saja: clone ke `.claude/skills/jasa_daftar_pustaka` di folder proyek.

**OpenCode / agen lain**

Clone atau salin folder ini ke folder skill yang dibaca agen kamu (mis. `~/.config/opencode/skills/jasa_daftar_pustaka/`, atau folder skill di pengaturan agen), lalu mulai ulang agen.

## Dependensi

- python-docx (hanya untuk output DOCX)

```sh
pip install python-docx
```

## Struktur

```
jasa_daftar_pustaka/
├── LICENSE
├── README.md
├── SKILL.md
├── scripts/daftar_pustaka.py
```

## Catatan

- Ini alat bantu: selalu periksa hasilnya sebelum dipakai atau dikirim.
- Tidak memakai layanan online/API berbayar.

## Lisensi

MIT — lihat [LICENSE](LICENSE). © 2026 JekDev.

Skill lain dari JekDev: https://github.com/jekdev-id/JekDev
