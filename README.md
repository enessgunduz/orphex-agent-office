# Orphex Agent Office

Orphex agent ekibini tek bir şef üzerinden yönet. Şefe yazarsın, o isteği ilgili Orphex agent'ına
iletir, cevapları toplar ve hiçbir değişikliği senin onayın olmadan uygulamaz. İstersen ekibi
piksel bir ofiste canlı izlersin.

## Branch'ler

| Branch | İstemci | Durum |
|---|---|---|
| `claude` | Claude Code | hazır |
| `chatgpt` | ChatGPT / Codex | sırada |

## Kurulum (Claude Code)

```bash
claude plugin marketplace add enessgunduz/orphex-agent-office
claude plugin install orphex-team@orphex-agent-office
mkdir orphex-ekip && cd orphex-ekip && claude
```

1. `/orphex-kur` yaz.
   - İlk Orphex çağrısında tarayıcıda Orphex girişi açılır.
   - Kurulum workspace'ini seçer.
   - Bağlı platformlarına göre agent'ları önerir ve senin onayınla açar.
   - Her agent için `.claude/agents/orphex-*.md` dosyasını yazar.
2. `claude` ile yeni bir oturum aç. Artık şefle konuşuyorsun.

## Kullanım

- Şefe doğal dille yaz:
  - "Dün normal dışı bir şey var mı?"
  - "Meta bütçem planın altında mı?"
  - "Haftalık harcama özetini çıkar."
- Şef bir değişiklik önerirse önizlemesini gösterir. Sen sohbette onaylamadıkça hiçbir şey uygulanmaz.
- `/ofis` piksel ofisi açar ([Pixel Agents](https://github.com/pixel-agents-hq/pixel-agents)). Şefin
  görevlendirdiği her agent orada kendi karakteriyle çalışır.
- Agent listen değişince `/orphex-kur` komutunu yeniden çalıştır.

## Notlar

- Bir Orphex hesabı ve bağlı en az bir reklam platformu gerekir. Açabileceğin agent sayısı
  hesabının kotasıyla sınırlıdır.
- `.claude/agents/` klasörü sana özeldir (workspace ve agent referansları içerir), repoya girmez.
