# claude-workspace-kit

Can İskeçeli'nin tüm projelerinde ortak kullandığı Claude Code "yönetişim" kiti:
genel çalışma kuralları, şüpheci bir denetçi alt ajanı ve fiziksel silmeyi
engelleyip karantinaya yönlendiren bir PreToolUse hook'u.

## İçindekiler

| Dosya | Hedefte nereye gider |
|---|---|
| `CLAUDE.general.md` | `CLAUDE.md`'nin başına eklenir (repoya özel içerik korunur) |
| `denetci.md` | `.claude/agents/denetci.md` |
| `elestirmen.md` | `.claude/agents/elestirmen.md` (insanların göreceği çıktıya taze göz) |
| `skills/gorev` | `.claude/skills/gorev` (tek cümlelik işi faz onayı beklemeden bitirir) |
| `skills/ikinci-tur` | `.claude/skills/ikinci-tur` ("olmamış", "daha iyi yap" gibi geri bildirimi somutlaştırır) |
| `skills/ekrandan` | `.claude/skills/ekrandan` (ekran görüntüsü ya da krokiden çalışır) |
| `KURULUM-GLOBAL.md` | Kopyalanmaz; bir bilgisayarın `~/.claude` klasörüne kurulum talimatı |
| `silme_kilidi.py` | `.claude/hooks/silme_kilidi.py` |
| `settings.fragment.json` | `.claude/settings.json`'a merge edilir |
| `merge_kurulum.py` | `install.sh`'in kullandığı yardımcı (kopyalanmaz) |
| `test_silme_kilidi.py` | Hook'un karar mantığını 51 senaryoyla doğrular (gerçek silme yapmaz; kendi geçici git deposunu kurup siler, makineye özel bir yola bağımlı değil) |

## Kurulum (yeni/mevcut bir repoya)

```bash
# 1) Bu kiti klonla (ya da zaten klonluysa güncelle)
git clone https://github.com/caniskeceli-svg/claude-workspace-kit.git
cd claude-workspace-kit

# 2) Hedef repoya kur
./install.sh /path/to/hedef-repo
```

`install.sh`:
- `denetci.md`, `elestirmen.md`, üç skill'i ve `silme_kilidi.py`'yi kopyalar.
- `CLAUDE.md`'nin başına genel kurallar bölümünü ekler — repoya özel içerik **asla silinmez**; script tekrar çalıştırılırsa aynı bölümü yerinde günceller (idempotent, marker: `<!-- claude-workspace-kit:start/end -->`).
- `.claude/settings.json`'a hook girdisini **merge** eder; var olan başka hook'lara dokunmaz. `silme_kilidi.py` zaten kayıtlıysa (ör. Windows'ta `py -3.12` ile) ikinci girdi eklemez.
- Kurulumun sonunda `test_silme_kilidi.py`'yi hedefe **az önce kopyalanan** `silme_kilidi.py`'ye karşı otomatik çalıştırır (kendi geçici git deposunu kurup siler, hedef repoya dokunmaz) ve 51/51 sonucunu ekrana yazar — kurulumun gerçekten çalıştığını anında doğrular.

Tek bağımlılık: `python3` (hook ve merge script'i için) ve `bash`.

## `silme_kilidi.py` ne yapar

Her `Bash` araç çağrısından önce çalışır (PreToolUse). Komutu `shlex` ile
ayrıştırır (tırnak içini korur, `bash -c "..."` gibi iç kabukları da açar),
ve şu öncelik sırasıyla karar verir:

1. **Gizli dosya** (`.env*`, `*.key`, `*.pem`, `secrets*`) → her zaman engelli.
2. **Repo dışı hedef** → engelli.
3. **Junk/derleme çıktısı** (`__pycache__`, `.pytest_cache`, `node_modules`,
   `dist`, `build`, `.cache`, `*.pyc`) repo içindeyse → serbest.
4. **git-takipli** dosya/dizin (repo içinde) → serbest (geri gelir).
5. Diğer her silme (takipsiz, junk değil) → **engelli**, karantina önerilir.
6. `git push --force`/`--force-with-lease`, `git clean`, `git reset --hard`,
   `git branch -D`, uzak branch silme → **her zaman engelli** (git-takipli
   olsa bile — bunlar tek dosya silme değil, repo geçmişini/durumunu bozan
   işlemler).
7. `find -delete` / `find -exec rm`, `rsync --delete` → **her zaman engelli**
   (hedefleri dinamik, güvenli değerlendirilemez).

Ayrıştırma başarısız olursa ya da belirsizse **fail-closed**: engeller.

## Test

```bash
python3 test_silme_kilidi.py
```

Repo bağımsızdır: sabit bir makine yoluna bağlı değil, her çalıştırmada
kendi geçici git deposunu (`git init`, birkaç takipli/takipsiz dosya, bir
`.env`) `/tmp` altında kurar, 51 senaryoyu (engellenmesi ve geçmesi
gerekenler) doğrudan karar fonksiyonuna (`degerlendir()`) sorar, sonunda
(başarılı/başarısız fark etmeksizin) geçici depoyu siler. `install.sh` bunu
kurulumun son adımı olarak zaten otomatik çalıştırır; elle de bir hedef
repoya kurulmuş kopyayı doğrulamak için dizin argümanı verilebilir:

```bash
python3 test_silme_kilidi.py /path/to/hedef-repo/.claude/hooks
```

Gerçek hook protokolünü (stdin JSON → exit code) doğrulamak için:

```bash
echo '{"tool_name":"Bash","tool_input":{"command":"git push --force origin main"}}' \
  | CLAUDE_PROJECT_DIR=/path/to/repo python3 silme_kilidi.py; echo "exit=$?"   # 2 beklenir
```

## Bilinen sınırlamalar

- `rm` hedefinin göreli yolu, Bash aracının **o anki çalışma dizinine** göre
  değil, `$CLAUDE_PROJECT_DIR`'e göre çözülür (hook, komutun gerçek `cwd`'sini
  bilemez). Proje kökünden uzakta `cd` yapılmışsa yanlış değerlendirebilir.
- `xargs rm` gibi dolaylı çağrılar (hedef, `rm`'in kendi argümanı değil,
  başka bir programın ürettiği girdi) yakalanmaz.
- Bu bir **sondan güvenlik ağı**dır, tek koruma katmanı olarak güvenilmemeli;
  asıl disiplin `CLAUDE.general.md`'deki "silme yok, karantinaya taşı" kuralı.
