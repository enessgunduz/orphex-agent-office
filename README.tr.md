<h1 align="center">
  <img src="assets/banner.png" alt="Orphex Agent Office" width="760">
</h1>

<div align="center">

[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-D97757?logo=anthropic&logoColor=white&style=flat)](https://docs.anthropic.com/en/docs/claude-code)
[![Orphex MCP](https://img.shields.io/badge/Orphex-MCP-0183ff?style=flat)](https://orphex.co)
[![agents](https://img.shields.io/badge/agent-25%2B-ffd666?style=flat)](#-ekip)
[![license](https://img.shields.io/badge/license-Apache--2.0-0183ff?style=flat)](LICENSE)

</div>

<div align="center">

[English](README.md) · **Türkçe**

</div>

<div align="center">
<a href="https://orphex.co">🌐 Orphex</a> • <a href="https://mcp.orphex.co/skills/docs">📖 MCP dokümanı</a> • <a href="#-hızlı-başlangıç">🚀 Hızlı başlangıç</a> • <a href="#-branchler">🌿 Branch'ler</a> • <a href="https://github.com/pixel-agents-hq/pixel-agents">👾 Pixel Agents</a>
</div>

<br/>

Orphex Agent Office, Orphex'teki reklam agent'larını **tek bir şefin yönettiği bir ekibe** dönüştürür.
25 ayrı pencereyle uğraşmazsın, hangi agent'a ne soracağını da düşünmezsin. Şefe derdini yazarsın,
şef işi doğru uzmana verir, gerekirse birkaç uzmanı aynı anda çalıştırır ve cevapları tek bir raporda
toplar. İstersen ekibi piksel bir ofiste canlı izlersin: bütün ekip masasında oturur, şefin iş verdiği agent
çalışmaya başlar.

<p align="center">
  <img src="assets/office.png" alt="Piksel ofiste çalışan Orphex ekibi" width="640" style="image-rendering: pixelated;">
</p>

## ✨ Özellikler

- **Tek şef, tek pencere:** Yalnızca şefle konuşursun. O, isteğine en uygun Orphex agent'ını seçer.
- **Paralel uzmanlar:** "Genel durum ne?" gibi geniş sorularda anomali, bütçe ve kreatif uzmanları aynı anda çalışır.
- **Önce onay:** Agent'lar yalnızca okur ve önerir. Bir değişiklik, sen sohbette onaylamadan hiçbir hesapta uygulanmaz.
- **Kendi hesabına göre kurulum:** `/orphex-setup` bağlı platformlarına bakar ve sana uygun agent'ları seçip açar.
- **Orphex MCP dahil:** Ayrı bir connector kurman gerekmez. İlk kullanımda Orphex hesabınla giriş yaparsın, o kadar.
- **Piksel ofis:** `/office` bütün ekibini bir [Pixel Agents](https://github.com/pixel-agents-hq/pixel-agents) ofisine oturtur, kimin çalıştığını canlı gösterir.

## 🧠 Nasıl çalışır

```mermaid
flowchart LR
    U([Sen]) -->|"Dün bir sorun var mıydı?"| S{{Şef}}
    S --> A[Anomaly]
    S --> M[Meta Budget]
    S --> C[Creative Performance]
    A & M & C -->|Orphex MCP| O[(Reklam hesapların)]
    A & M & C --> S
    S -->|tek rapor + onay bekleyen öneriler| U
```

Her Orphex agent'ı bir Claude Code **sub-agent**'ıdır. Agent'ın görevini, yetkilerini ve sınırlarını
Orphex belirler. Şef yalnızca işi doğru agent'a yönlendirir ve sonuçları birleştirir.

## 📋 Gereksinimler

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI ya da Claude masaüstü uygulamasının Code sekmesi)
- Bir [Orphex](https://orphex.co) hesabı ve ona bağlı en az bir reklam platformu
- Piksel ofis için Node.js 20 veya üstü (isteğe bağlı)

## 🚀 Hızlı başlangıç

**1. Plugin'i kur**

```bash
claude plugin marketplace add enessgunduz/orphex-agent-office
claude plugin install orphex-team@orphex-agent-office
```

**2. Ekibine bir ev aç**

```bash
mkdir orphex-ekip && cd orphex-ekip && claude
```

**3. Ekibi kur:** `/orphex-setup` yaz. İlk Orphex çağrısında tarayıcıda Orphex girişi açılır. Kurulum
workspace'ini seçer, agent'ları önerir ve senin onayınla açar.

**4. Şefle tanış:** `claude` ile yeni bir oturum aç. Artık karşında şef var.

## 💬 Şefe ne sorabilirsin

| Sen yazarsın | Şef kime verir |
|---|---|
| "Dün site ve reklamlarda normal dışı bir şey var mıydı?" | Anomaly |
| "Meta bütçem planın altında mı?" | Meta Budget, Budget Pacing |
| "Hangi reklamlar yoruldu?" | Creative Performance |
| "Dönüşümler neden sıfıra düştü?" | Incident Triage → Tracking |
| "Bu haftanın harcama değerlendirmesini yap." | Weekly Spend Review |
| "İsraf eden arama terimleri neler?" | Search Term Negatives |

## 👥 Ekip

Ekibin, Orphex hesabında açık olan agent'lardan oluşur. `/orphex-setup` bağlı platformlarına bakar ve
kotan elverdiği kadar uygun agent seçer. Bazı örnekler:

- **Koordinatörler:** Search Program, Creative and Audience Program, Incident Triage, Weekly Spend Review
- **Google Ads:** Budget and Return, Bid Target, Keywords, Negatives, Search Structure, Brand Search, Ad Assets
- **Meta:** Meta Budget, Meta Structure
- **Diğer kanallar:** Retargeting (Criteo), Social (LinkedIn, Reddit, Pinterest…), Markets, Placements
- **Ölçüm:** Measurement Health, Tracking Root Cause, Anomaly, Unattended Change, Change Review

Agent listen değişince `/orphex-setup` komutunu yeniden çalıştırman yeterli.

## 🔒 Onay akışı

Hiçbir agent hesabında kendi başına değişiklik yapmaz:

1. Agent bir değişiklik önerir, örneğin bir kampanyanın bütçesini %15 artırmayı.
2. Şef önizlemeyi sana gösterir: ne değişecek, eski ve yeni değer ne.
3. Sen sohbette açıkça onaylarsan uygulanır. Onaylamazsan hiçbir şey olmaz.

## 👾 Piksel ofis

```
/office
```

Şef yerel bir [Pixel Agents](https://github.com/pixel-agents-hq/pixel-agents) ofisi açar ve sana adresini
verir. Ekipteki her agent'ın kendi masası ve görünümü vardır. Şef bir agent'a iş verince o agent
masasında çalışmaya başlar (üzerine gelince işini görürsün), iş bitince yine dinlenir. Ofis yalnızca
senin ekibini gösterir, diğer Claude oturumlarını göstermez ve yalnızca senin bilgisayarında çalışır.
Bu özelliği ekleyen [Pixel Agents sürümünü](https://github.com/enessgunduz/pixel-agents/tree/roster) kullanır.

## 🌿 Branch'ler

Her yapay zekâ istemcisinin kendi branch'i var. Her branch, o istemcinin Orphex bağlantı bilgilerini taşır.

| Branch | İstemci | Durum |
|---|---|---|
| [`claude`](../../tree/claude) | Claude Code | ✅ hazır |
| `chatgpt` | ChatGPT / Codex | 🛠️ sırada |

## ❓ SSS

<details>
<summary><b>Agent'larım bir şey bozabilir mi?</b></summary>

Hayır. Agent'lar yalnızca okur ve önerir. Bir değişiklik, sen onaylamadan uygulanmaz. Her agent'ın
yapabileceği işlemlerin üst sınırını da Orphex belirler.
</details>

<details>
<summary><b>Kaç agent açabilirim?</b></summary>

Orphex hesabının agent kotası kadar. `/orphex-setup` kotayı aşmaz ve dışarıda kalan agent'ları gerekçesiyle söyler.
</details>

<details>
<summary><b>Verilerim nereye gidiyor?</b></summary>

Agent'lar verilerini doğrudan Orphex MCP'den, senin Orphex girişinle okur. Ekibe özel dosyalar
(`.claude/agents/`) yalnızca senin klasöründe durur.
</details>

<details>
<summary><b>Aynı agent'tan iki tane görür müyüm?</b></summary>

Hayır. Her agent, kendi masasında tek bir karakterdir. Şef aynı agent'a yeniden iş verirse onu
devam ettirir ve aynı karakter yeniden çalışmaya başlar.
</details>

## 🙏 Teşekkürler

- Piksel ofis: [Pixel Agents](https://github.com/pixel-agents-hq/pixel-agents) (MIT), ekip özelliği [bizim sürümümüzde](https://github.com/enessgunduz/pixel-agents/tree/roster) eklendi; karakterler [JIK-A-4, Metro City](https://jik-a-4.itch.io/metrocity-free-topdown-character-pack)
- Agent'lar ve veri: [Orphex](https://orphex.co)

## 📄 Lisans

[Apache-2.0](LICENSE)
