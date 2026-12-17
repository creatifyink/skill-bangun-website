# Skill Bangun Website

Tiga skill Claude untuk membuat website portofolio dan jalur order studio, dari desain kasar sampai tayang.

| Skill | Dipakai di mana | Unduh |
| :--- | :--- | :--- |
| `bangun-website` | Chat Claude: desain kasar dan BLUEPRINT.md | [ZIP](zip/bangun-website.zip) |
| `bangun-website-code` | Claude Code: membangun web sampai tayang | [ZIP](zip/bangun-website-code.zip) |
| `tulisan-tanpa-gaya-ai` | Pendamping untuk merapikan teks | [ZIP](zip/tulisan-tanpa-gaya-ai.zip) |

## Cara pasang di Claude

1. Unduh ketiga ZIP di tabel atas. Jangan diekstrak.
2. Di Claude, buka **Customize > Skills**, klik **+**, pilih **Create skill**, lalu **Upload a skill**.
3. Unggah ZIP satu per satu dan pastikan ketiganya aktif.
4. Mulai chat baru, lampirkan 2 sampai 3 karya terbaik dan daftar harga, lalu ketik "bikin website".

## Cara pasang di Claude Code

Minta Claude Code menjalankan perintah ini:

```bash
git clone https://github.com/creatifyink/skill-bangun-website.git
mkdir -p ~/.claude/skills
cp -r skill-bangun-website/bangun-website skill-bangun-website/bangun-website-code skill-bangun-website/tulisan-tanpa-gaya-ai ~/.claude/skills/
```

Lalu buka sesi baru di folder web studio dan ketik "lanjut web".

## Keterangan

Panduan versi 0.7.5 dari plugin Paket Belajar S7. Panduan aslinya dari plugin [Yuk Saling Berguru](https://github.com/mellakamal/yuk-saling-berguru). Repo ini hanya bisa dibaca. Kalau ada yang perlu diubah, hubungi Wahyu.
