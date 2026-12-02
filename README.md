# nxnative-ipa-builder

Workflow GitHub Actions untuk membina fail iOS `.ipa` menggunakan `nxnative` pada mesin macOS awan (tanpa memerlukan Mac).

> **Peringatan Privasi Repo Public:**
> - **GitHub Secrets** (pautan Google Drive anda) sentiasa **sulit dan terenkripsi** walaupun repositori ini bersifat `Public`.
> - **Namun**, log Actions dan fail **Artifacts** yang dimuat naik (termasuk fail `.ipa` yang disimpan sehingga 7 hari) boleh dilihat dan dimuat turun oleh orang awam di repositori `Public`. Padam artifact sejurus selepas anda memuat turunnya, atau tukar repositori kepada `Private` melalui **Settings → Danger Zone → Change repository visibility**.
> - **Jangan sekali-kali** muat naik atau commit fail dump game (`.nsp`/`.xci`), `prod.keys`, atau pautan Google Drive anda ke dalam repositori ini.

---

## Langkah Pantas (Quick Start)

### 1. Muat naik fail ke Google Drive
1. Muat naik fail dump game asas (`.nsp` / `.xci` atau arkib), `prod.keys`, serta fail **update** dan **DLC** (jika ada) secara berasingan ke Google Drive.
2. Untuk setiap fail, klik kanan → **Share** → tukar **General access** daripada *Restricted* kepada **Anyone with the link** (peranan: **Viewer**), kemudian klik **Copy link**.

### 2. Tambah GitHub Secrets
Masukkan pautan Google Drive ke dalam Secrets dengan nama tepat (sensitif huruf besar/kecil):

| Nama Secret | Status | Kandungan |
| --- | --- | --- |
| `Game_URL` | Wajib | Pautan perkongsian Google Drive untuk dump game asas |
| `Keys_URL` | Wajib | Pautan perkongsian Google Drive untuk `prod.keys` |
| `Update_URL` | Pilihan | Pautan perkongsian Google Drive untuk fail update |
| `DLC_URL` | Pilihan | Pautan perkongsian Google Drive untuk fail DLC |

**Cara Web UI:**
Buka `Settings` → `Secrets and variables` → `Actions` → `New repository secret`.

**Cara GitHub CLI (`gh`):**
```powershell
gh secret set Game_URL -R akiltermizi-glitch/nxnative-ipa-builder
gh secret set Keys_URL -R akiltermizi-glitch/nxnative-ipa-builder
# Pilihan:
gh secret set Update_URL -R akiltermizi-glitch/nxnative-ipa-builder
gh secret set DLC_URL -R akiltermizi-glitch/nxnative-ipa-builder
```

### 3. Jalankan Build
1. Buka tab **Actions** di repositori GitHub anda.
2. Pilih workflow **NxNative - Generic IPA Builder**.
3. Klik **Run workflow**, pilih branch `main`, dan pilih opsyen peranti:
   - `iPhone 15 or older (BC fallback)` — laluan binaan fallback tekstur BC.
   - `iPhone 15 Pro/Pro Max or newer (standard)` — laluan binaan standard upstream.
4. Biarkan `profile_id` kosong melainkan anda perlu override pengesanan automatik.
5. Setelah selesai, muat turun fail `.ipa` di bahagian **Artifacts** pada halaman ringkasan run tersebut, kemudian padam artifact jika perlu.
