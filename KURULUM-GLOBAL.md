# Global kurulum (Can'ın bir bilgisayarına, `~/.claude` altına)

Bu dosyayı Claude Code okuyup uygular. Can'ın yapacağı tek şey sondaki onayı vermektir.

1. Kiti geçici bir klasöre klonla (zaten varsa `git pull --ff-only`).
2. `~/.claude/CLAUDE.md`, `~/.claude/agents/`, `~/.claude/skills/` (varsa) ve `~/.claude/settings.json` dosyalarını `~/.claude/yedek-<tarih>/` altına kopyala. Var olan yedeğin üzerine yazma.
3. Yeni halleri önce geçici klasörde hazırla (3-5), farkı en fazla 10 satırda göster ve tek soru sor: "Uygulayayım mı?" Onaydan sonra `~/.claude` altına yaz. Kopyalanacaklar:
   - `denetci.md`, `elestirmen.md` → `~/.claude/agents/`
   - `skills/gorev`, `skills/ikinci-tur`, `skills/ekrandan` → `~/.claude/skills/`
   - Mevcut `denetci.md` kitteki eski sürümden farklıysa (ör. Windows notları eklenmişse) üzerine yazma; yalnızca `description` satırını kittekiyle değiştir.
4. `~/.claude/CLAUDE.md` içinde yalnızca şu bölümleri `CLAUDE.general.md`'dekilerle değiştir ya da ekle: "Çalışma yöntemi", "Test ve kontrol sınırı", "Görsel ve çıktı", "Alt ajanlar". Bunlar dışındaki her şey (Windows, PowerShell, şifreleme, model/gateway notları, güvenlik kuralları) **olduğu gibi kalır**. Yalnızca eski "Çalışma yöntemi" bölümü çıkar; başka yerde çelişki görürsen silme, farkta listele.
5. `settings.json`'a ve silme kilidi hook'una **dokunma**.
6. Geri alma: yedek klasöründeki dosyaları geri kopyalamak.
