# SSH MCP Server

Claude Desktop veya Cursor IDE üzerinden **doğal dil** ile uzak sunucuları yönetin. Bu MCP sunucusu SSH bağlantısı kurar ve komutları sizin adınıza çalıştırır—Linux VM, Google Cloud, AWS EC2, DigitalOcean ve kendi sunucularınız için uygundur.

## Özellikler

- **Şifre veya SSH anahtarı** — Şifre veya özel anahtar (dosya yolu veya içerik) kullanın. Anahtar tabanlı auth için şifre gerekmez (GCP, AWS vb.).
- **Gerçek zamanlı çıktı** — Komut çıktısı anlık akar
- **AI entegrasyonu** — Claude Desktop ve Cursor IDE ile çalışır
- **Doğal dil kontrolü** — "GCP VM'ime bağlan ve disk kullanımını göster"
- **Minimal kurulum** — 3 araç, sıfır config

## Gereksinimler

- **Node.js v18+** — [İndir](https://nodejs.org/)
- **Claude Desktop** veya **Cursor IDE**
- SSH erişimi olan uzak sunucu (Linux, Ubuntu, GCP VM, AWS EC2 vb.)

## Hızlı Başlangıç

MCP config dosyanıza ekleyin:

**Claude Desktop** — `%APPDATA%\Claude\claude_desktop_config.json` (Windows) veya `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS)

**Cursor IDE** — `~/.cursor/mcp.json` (global) veya `.cursor/mcp.json` (proje)

```json
{
  "mcpServers": {
    "ssh": {
      "command": "npx",
      "args": ["-y", "git+https://github.com/mertcankaraoglu/ssh-mcp.git#main"]
    }
  }
}
```

Uygulamayı yeniden başlatın. Sonra: *"192.168.1.100 adresindeki sunucuya ubuntu kullanıcısı ve xyz şifresiyle bağlan"* veya *"~/.ssh/id_rsa anahtarıyla bağlan"* deyin.

## Kimlik Doğrulama

**Ya** şifre **ya da** SSH anahtarı sağlamalısınız. Anahtar tabanlı auth için şifre **gerekmez**.

### Seçenek 1: Şifre

```
host, username, password
```

### Seçenek 2: SSH anahtarı (GCP, AWS, üretim için önerilir)

**Dosya yolu ile** (örn. `~/.ssh/id_rsa`):

```
host, username, privateKeyPath: "~/.ssh/id_rsa"
```

**Anahtar içeriği ile** (PEM string):

```
host, username, privateKey: "-----BEGIN OPENSSH PRIVATE KEY-----\n..."
```

**Şifreli anahtar** — Anahtar korumalıysa `passphrase` ekleyin.

### Platform örnekleri

| Platform | Tipik kurulum |
|----------|---------------|
| **Google Cloud VM** | `privateKeyPath: "~/.ssh/google_compute_engine"` |
| **AWS EC2** | `privateKeyPath: "~/.ssh/my-key.pem"` |
| **DigitalOcean** | `privateKeyPath: "~/.ssh/id_rsa"` |
| **Kendi sunucunuz** | Şifre veya `~/.ssh/id_rsa` |

## Araçlar

| Araç | Açıklama |
|------|----------|
| `ssh_connect` | SSH sunucusuna bağlan (host, username, password **veya** privateKey/privateKeyPath) |
| `ssh_exec` | Bağlı sunucuda komut çalıştır |
| `ssh_disconnect` | Bağlantıyı kapat |

## Lisans

MIT — [LICENSE](LICENSE) dosyasına bakın.

---

**[English](README.md)** | ⭐ Projeyi beğendiyseniz yıldız vermeyi unutmayın
