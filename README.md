# ai-marketplace

Claude Desktop, Cowork ve Claude Code icin plugin marketplace.

> Repo adi `ai-marketplace`, ama marketplace **`workbench`** adiyla kayit olur (adin kaynagi
> `scripts/build_marketplace.py` icindeki `MARKETPLACE_NAME`). Plugin ID'leri bu yuzden
> `<plugin>@workbench` seklinde. Repo adi ile marketplace adinin ayni olmasi gerekmez.

Kaynak: `https://github.com/ozgurerrdem/ai-marketplace.git`

Pluginler iki sekilde tutulur:

- `kind: "plugin"` olanlar (context-mode, andrej-karpathy-skills, ui-ux-pro-max) burada
  **kopyalanmaz**, upstream GitHub repolarina referans edilir; Claude kurulum aninda icerigi
  oradan ceker ve kendiliginden guncel kalir.
- `kind: "local"` olanlar (serena, context7, engineering-standards, marketplace-setup) bu repoda
  **tutulur**; guncellemesi elle yapilir.

## Icerik

| Plugin | Kaynak | Tur | Ne ise yarar |
|---|---|---|---|
| **engineering-standards** | `plugins/engineering-standards` (bu repo) | 5 skill | Genel muhendislik standartlari: .NET, MSSQL, PostgreSQL, React, legacy .NET |
| **context-mode** | `mksglu/context-mode` | skill + yerel MCP | Buyuk tool ciktilarini yerel FTS5 veritabanina alip ajana ozet doner; context penceresini korur |
| **serena** | `plugins/serena` -> `oraios/serena` | yerel MCP | LSP tabanli sembol duzeyi kod navigasyonu ve duzenleme |
| **context7** | `plugins/context7` -> `upstash/context7` | yerel MCP | Kutuphanelerin surume ozel guncel dokumanlarini context'e ceker |
| **andrej-karpathy-skills** | `multica-ai/andrej-karpathy-skills` | skill | LLM kodlama hatalarini azaltan davranissal kurallar |
| **ui-ux-pro-max** | `nextlevelbuilder/ui-ux-pro-max-skill` | skill | UI/UX tasarim zekasi: stil, palet, font eslesmesi, grafik ve UX kurallari |
| **marketplace-setup** | `plugins/marketplace-setup` (bu repo) | 3 komut | `/marketplace-setup`, `/marketplace-doctor`, `/marketplace-refresh` |

### engineering-standards opsiyoneldir

`engineering-standards`, `sources.json`'da `"optional": true` isaretlidir: marketplace
katalogunda listelenir ama ekip sablonunda **varsayilan olarak acilmaz**. .NET/SQL/React
agirlikli oldugu icin ihtiyaci olan projede elle acilir:

```json
"enabledPlugins": { "engineering-standards@workbench": true }
```

| Skill | Kapsam |
|---|---|
| `dotnet-core` | Clean Architecture, DI kaydi, servis tasarimi, hata yonetimi, structured log, async/CancellationToken, cache, kod kalite kurallari |
| `mssql` | MSSQL: stored procedure/fonksiyon, T-SQL optimizasyonu, Dapper cagrisi, connection omru, indeks, deadlock |
| `postgresql` | PostgreSQL: PL/pgSQL fonksiyon/prosedur, Npgsql + Dapper, `ON CONFLICT` upsert, kilitleme, JSONB, indeks |
| `react` | React: TypeScript, klasor yapisi, sunucu verisi, form ve validasyon, routing, API katmani |
| `legacy-dotnet` | .NET Framework / WCF: guvenli degisiklik, deadlock'tan kacinma, kademeli modernizasyon |

## Kurulum

### Tek kisilik kullanim (Claude Desktop UI)

Claude Desktop: **Customize > Plugins > Personal plugins > `+` > Add marketplace**
-> `https://github.com/ozgurerrdem/ai-marketplace.git`
-> katalogdan istedigin plugini **Install**.

Guncelleme: marketplace kartindaki menuden **Update**. Upstream repolardaki son commit cekilir.

**Onemli:** Sadece marketplace'i eklemek (`Add marketplace` /
`claude plugin marketplace add <url>`) hicbir plugin'i kurmaz — bu adim yalnizca katalogu
kaydeder. Her plugin ayrica tek tek **Install** edilmeli /
`claude plugin install <ad>@workbench` calistirilmalidir. Bu, sadece o an kurulumu yapan
kisinin makinesini etkiler.

**Ayni repoyu hem Desktop UI'dan hem Claude Code'dan eklemeyin.** Iki yuzey farkli
adlandirma kullanir (Desktop repo adini, Claude Code `marketplace.json` icindeki `name`
alanini) ve ayni katalog iki ayri marketplace gibi gorunur; pluginler listede cift cikar.
Tek bir yuzey secin.

### Proje icin otomatik dagitim (`.claude/settings.json`)

Bir projede herkesin ayni plugin setini otomatik almasi icin dogru yontem, hedef projenin
`.claude/settings.json` dosyasina marketplace kaydini ve istenen plugin listesini yazip
**git'e commitlemek**tir. Bir gelistirici projeyi ilk kez trust ettiginde Claude Code bu
dosyaya bakar ve marketplace + plugin kurulumunu **onerir** (tek seferlik onay ister, sessiz
kurulum yapmaz).

Hazir sablon: [`plugins/marketplace-setup/team-settings.json`](plugins/marketplace-setup/team-settings.json)
— icerigini hedef projenin `.claude/settings.json`'una birlestirin (mevcut anahtarlari koruyarak).
Bu sablon `sources.json`'dan otomatik uretilir, elle guncellenmez.

`/marketplace-setup` komutu bu birlestirmeyi bir proje icin otomatik yapar; ayrica global
`CLAUDE.md`'ye kurulu arac/skill kullanim kurallarini ekler.

### On kosullar

| Plugin | Gereksinim |
|---|---|
| serena | `uv` (`winget install astral-sh.uv`). Buyuk repolarda ilk kullanimdan once `serena project index` |
| context7 | Node.js (`npx` ile calisir) |
| context-mode | Node.js |
| engineering-standards, karpathy, ui-ux-pro-max, marketplace-setup | yok (saf skill/komut) |

## Yeni kaynak ekleme

`sources.json` dosyasina bir kayit ekle ve push et. GitHub Actions `.claude-plugin/marketplace.json`
dosyasini yeniden uretir. Yerelde uretmek icin:

```
python scripts/build_marketplace.py
```

| `kind` | Ne zaman |
|---|---|
| `plugin` | Hedef reponun kokunde `.claude-plugin/plugin.json` var |
| `skills-subdir` | Hedef repoda manifest yok; `path` altindaki `SKILL.md` klasorleri otomatik taranir |
| `local` | `plugins/<ad>/` altinda bu repoda tutulan plugin (MCP sarmalayicilari ve kendi skill setlerimiz) |

`plugin` ve `skills-subdir` kaynaklarinin cozumlenmesi GitHub API'sine gider; workflow
rate limit'e takilmamak icin `GITHUB_TOKEN` kullanir.

## Otomatik senkronizasyon

`.github/workflows/sync-marketplace.yml`:

- Her gun 03:00 UTC (zamanlanmis)
- **Actions > Marketplace Sync > Run workflow** ile manuel
- `main` uzerinde `sources.json`, `scripts/build_marketplace.py` veya `plugins/` degistiginde

Workflow upstream repolari tarar, `marketplace.json` ile `team-settings.json` dosyalarini
yeniden uretir ve degisiklik varsa commit atar. Ek token gerekmez; `contents: write` izni
yeterlidir.

## Yapi

```
.claude-plugin/marketplace.json           # uretilen katalog, elle duzenlenmez
sources.json                              # elle duzenlenen tek dosya
scripts/build_marketplace.py              # katalog + ekip sablonu ureteci
.github/workflows/sync-marketplace.yml    # senkronizasyon workflow'u
plugins/
  serena/                     # MCP sarmalayici (.mcp.json)
  context7/                   # MCP sarmalayici (.mcp.json)
  engineering-standards/      # genel skill seti (opsiyonel)
  marketplace-setup/
    commands/                 # /marketplace-setup, -doctor, -refresh
    team-settings.json        # uretilen ekip sablonu, elle duzenlenmez
```
