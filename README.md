# ቦንዳ ገበያ (Bonda Gebeya)

የልብስ፣ ጫማ እና ቦርሳ መገበያያ አፕ / Clothes, shoes and bags marketplace for Ethiopia.
App Creator EYOB © 2026

## አቀማመጥ / Structure
| አቃፊ | ይዘት |
|---|---|
| `web/` | የአፑ ፊት ለፊት (HTML/CSS/JS)። አሁን ሙከራ ነው፤ መረጃ በስልኩ ውስጥ ብቻ ይቀመጣል። |
| `api/` | PHP API (ደረጃ 2 ላይ ይጨመራል) |
| `db/` | MySQL ንድፍ (`schema.sql`፣ ደረጃ 2) |
| `assets/` | ሎጎ፣ የአፕ አዶ፣ የመክፈቻ ገጽ ምስሎች |
| `docs/` | እቅድ እና ማስታወሻዎች |

## ዋና ደንቦች / Rules
1. ሚስጥር (የይለፍ ቃል፣ የዳታቤዝ ቁልፍ፣ ቶከን) ወደ GitHub በጭራሽ አይግባ። `.env` ይጠቀሙ።
2. ሁሉም የገንዘብ ስራ (Wallet) በሰርቨር ላይ ብቻ ይሆናል።
3. ማከማቻው የግል (Private) ይሁን።

## መተከል / Deploy (AletCloud)
GitHub ማከማቻ ያገናኙ → ቅርንጫፍ `main` ይምረጡ → እያንዳንዱ push በራስ-ሰር ይተከላል።
