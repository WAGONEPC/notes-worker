# Notes Worker — Cloudflare Workers + CI/CD (Cloud Native Sederhana)

Praktikum Cloud Computing: aplikasi **Notes API** serverless di Cloudflare Workers,
disimpan di Workers KV, diuji otomatis, dan di-deploy lewat GitHub Actions setiap `git push`.

- Worker: `notes-api-2023230021`
- URL produksi: https://notes-api-2023230021.notes-api-2023230021.workers.dev/notes
- Repository: https://github.com/WAGONEPC/notes-api-2023230021

Endpoint:

| Method | Path | Keterangan | Status |
|---|---|---|---|
| POST | `/notes` | Buat catatan, body JSON `{"text":"..."}` (maks 280 karakter) | 201 / 400 bila JSON salah atau `text` kosong |
| GET | `/notes` | List semua catatan (maks 50) | 200 |
| GET | `/notes/:id` | Satu catatan, **tugas Create/C6 Langkah 7** | 200 / 404 bila tidak ada |
| DELETE | `/notes` | — | 405 |

Prasyarat: akun GitHub, akun Cloudflare (gratis, tanpa kartu kredit), Git, Node.js 20+,
dan `npm`.

**Terminal utama: CMD di Antigravity.** README ini juga menyertakan padanan
**PowerShell** untuk perintah yang sintaksnya berbeda (ditandai "Versi PowerShell").
Sebagian besar perintah (`npm`, `npx wrangler`, `git`) sama di kedua shell; yang
berbeda khusus: CMD memakai `&`/`&&` untuk merangkai perintah dan `rem` untuk
komentar, PowerShell memakai `;` (atau baris terpisah) dan `#`, serta `curl.exe`
(bukan `curl` — di PowerShell `curl` adalah alias `Invoke-WebRequest`).
Jangan campur file/perintah CMD ke PowerShell atau sebaliknya: `echo {"text":...}`
di PowerShell gagal `UnexpectedToken`, dan `(echo a&echo b)> file` gagal
`AmpersandNotAllowed`. Cek prompt terminalmu (CMD: `C:\...>`, PowerShell: `PS ...>`)
sebelum menjalankan blok perintah.
Semua nilai di bawah (ID KV, URL, angka latency) adalah output asli sesi ini.

---

## Langkah 1 — Inisialisasi proyek (±10 menit)

```cmd
mkdir notes-worker && cd notes-worker
git init -b main
mkdir src
mkdir test
mkdir .github\workflows
npm init -y
npm install --save-dev wrangler
```

Di CMD, `mkdir` tidak punya flag `-p` dan tidak menerima beberapa folder sekaligus,
jadi buat satu folder per baris. Baris `mkdir .github\workflows` membuat folder
`.github` dan `workflows` sekaligus.

> Di PowerShell, baris pertama (`mkdir notes-worker && cd notes-worker`) gagal
> karena `&&` tidak didukung Windows PowerShell 5.1. Ganti dengan:
> `mkdir notes-worker; Set-Location notes-worker` — sisa perintah di blok itu sama persis.

Lalu ubah `package.json` menjadi persis seperti ini (versi wrangler mengikuti hasil
`npm install`, di sesi ini terpasang `4.173.1`):

```json
{
  "name": "notes-worker",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "test": "node --test",
    "dev": "wrangler dev",
    "deploy": "wrangler deploy"
  },
  "devDependencies": {
    "wrangler": "^4.173.1"
  }
}
```

Cek versi alat pada awal rekaman:

```cmd
git --version
node --version
npm --version
npx wrangler --version
```

## Langkah 2 — Tulis worker (±15 menit)

`src/index.js` (logika lengkap modul; fungsi `json()` helper response):

```js
function json(body, status = 200) {
  return new Response(JSON.stringify(body), {
    status,
    headers: { "Content-Type": "application/json" },
  });
}

export default {
  async fetch(request, env) {
    const url = new URL(request.url);

    if (url.pathname !== "/notes") {
      return json({ error: "Not found" }, 404);
    }

    if (request.method === "POST") {
      let data;
      try {
        data = await request.json();
      } catch {
        return json({ error: "Invalid JSON" }, 400);
      }
      const text = String(data?.text ?? "").trim();
      if (!text) {
        return json({ error: "Field 'text' is required" }, 400);
      }
      const item = {
        id: crypto.randomUUID(),
        text: text.slice(0, 280),
        created_at: Math.floor(Date.now() / 1000),
      };
      await env.NOTES.put(`note:${item.id}`, JSON.stringify(item));
      return json(item, 201);
    }

    if (request.method === "GET") {
      const list = await env.NOTES.list({ prefix: "note:", limit: 50 });
      const items = await Promise.all(
        list.keys.map((k) => env.NOTES.get(k.name, "json")),
      );
      return json(items.filter(Boolean));
    }

    return json({ error: "Method not allowed" }, 405);
  },
};
```

Penjelasan singkat untuk presenter: `env.NOTES` adalah binding Workers KV;
request tidak cocok `/notes` → 404, method selain GET/POST → 405.

## Langkah 3 — Unit test dengan Node test runner (±10 menit)

`test/index.test.js` memakai fake KV (`Map`) sehingga tidak butuh akun cloud:

```js
import test from "node:test";
import assert from "node:assert/strict";
import worker from "../src/index.js";

function fakeKV() {
  const m = new Map();
  return {
    async put(k, v) { m.set(k, v); },
    async get(k, type) {
      const v = m.get(k);
      if (v === undefined) return null;
      return type === "json" ? JSON.parse(v) : v;
    },
    async list({ prefix }) {
      return { keys: [...m.keys()].filter((k) =>
        k.startsWith(prefix)).map((name) => ({ name })) };
    },
  };
}

const call = (method, body, env = { NOTES: fakeKV() }, path = "/notes") =>
  worker.fetch(new Request(`http://x${path}`, { method, body }), env);

test("POST invalid JSON returns 400", async () => {
  assert.equal((await call("POST", "{bukan json")).status, 400);
});

test("POST empty text returns 400", async () => {
  assert.equal((await call("POST", JSON.stringify({ text: " " }))).status, 400);
});

test("POST then GET returns created note", async () => {
  const env = { NOTES: fakeKV() };
  const created = await call("POST", JSON.stringify({ text: "halo" }), env);
  assert.equal(created.status, 201);
  const list = await (await call("GET", undefined, env)).json();
  assert.equal(list.length, 1);
  assert.equal(list[0].text, "halo");
});

test("DELETE returns 405", async () => {
  assert.equal((await call("DELETE")).status, 405);
});
```

Jalankan dan tunjukkan pada video:

```cmd
npm test
```

Output asli sesi ini: `tests 4, pass 4, fail 0`.

## Langkah 4 — Konfigurasi Wrangler dan KV (±15 menit)

Perintah login membuka browser — login Cloudflare, lalu klik Authorize:

```cmd
npx wrangler login
npx wrangler kv namespace create NOTES
```

Output sesi ini (salin `id` namespace ke `wrangler.toml`):

```
✨ Success!
[[kv_namespaces]]
binding = "NOTES"
id = "db157160c51b46c0812a725208f0f53b"
```

Isi `wrangler.toml` (ganti nama worker dengan pola modul `notes-api-<NIM>`):

```toml
name = "notes-api-2023230021"
main = "src/index.js"
compatibility_date = "2025-01-01"
[[kv_namespaces]]
binding = "NOTES"
id = "db157160c51b46c0812a725208f0f53b"
```

> Catatan presenter: untuk uji lokal sebelum punya namespace, binding dengan
> `id = "00000000000000000000000000000000"` tetap bisa jalan di `wrangler dev`
> karena KV-nya lokal — tetapi wajib diganti ID asli sebelum deploy.

## Langkah 5 — Uji lokal dan deploy manual (±15 menit)

Server lokal jalan di http://localhost:8787. Biarkan terminal ini tetap terbuka:

```cmd
npx wrangler dev
```

Di terminal lain (terminal baru di Antigravity, di folder `notes-worker`):
CMD gagal membaca JSON inline karena kutipnya berubah → balasan
`{"error":"Invalid JSON"}`. Jadi tulis body ke file dulu, lalu kirim file itu:

Versi CMD:

```cmd
echo {"text":"catatan pertama"} > note.json
curl.exe -s -X POST http://localhost:8787/notes -H "Content-Type: application/json" --data-binary "@note.json"
rem Hasil: {"id":"dced3196-d036-456c-9ad8-451a7c410017","text":"catatan pertama","created_at":1797232009}
curl.exe http://localhost:8787/notes
del note.json
```

> Peringatan PowerShell: jangan jalankan `echo {"text":"catatan pertama"} > note.json`
> di PowerShell (prompt `PS ...>`). PowerShell membaca `{...}` sebagai *script block*,
> sehingga muncul error `UnexpectedToken: :"catatan pertama"`. Pakai versi di bawah ini;
> `curl.exe` tetap dipakai karena `curl` di PowerShell adalah alias `Invoke-WebRequest`.
>
> Jangan pakai `Set-Content -Encoding utf8` di Windows PowerShell 5.1: hasilnya
> diawali BOM UTF-8 (`EF BB BF`), dan Worker menolaknya dengan `{"error":"Invalid JSON"}`
> walau isi file terlihat benar. Tulis file tanpa BOM dengan cara di bawah ini.

Versi PowerShell:

```powershell
[System.IO.File]::WriteAllText("$PWD\note.json", '{"text":"catatan pertama"}', (New-Object System.Text.UTF8Encoding $false))
curl.exe -s -X POST http://localhost:8787/notes -H "Content-Type: application/json" --data-binary "@note.json"
# Hasil: {"id":"dced3196-d036-456c-9ad8-451a7c410017","text":"catatan pertama","created_at":1797232009}
curl.exe http://localhost:8787/notes
Remove-Item note.json
```

Baris terakhir menghapus `note.json` agar file contoh itu tidak ikut ter-commit.

Deploy manual pertama:

```cmd
npx wrangler deploy
```

Di sesi ini deploy mendapat URL https://notes-api-2023230021.notes-api-2023230021.workers.dev
dengan Current Version ID `81fc33fb-4eae-4e39-9665-c8417df36ec2`. Perintah ini sama di CMD dan PowerShell.

Uji URL produksi seperti uji lokal (POST catatan, lalu GET list).

## Langkah 6 — Pipeline CI/CD (±25 menit)

1. Di dashboard Cloudflare (https://dash.cloudflare.com/profile/api-tokens):
   **Create Token → template "Edit Cloudflare Workers" → Use template →
   Account Resources = akun Anda → Continue to summary → Create Token**.
   Copy token saat itu juga — **hanya ditampilkan sekali, jangan dibagikan/dicommit**.
2. Catat **Account ID** (di dashboard; sesi ini `1c04a29bf255457512f9d2ef0cc2bbc3`).
3. Di GitHub repo → **Settings → Secrets and variables → Actions → New repository secret**:
   - `CLOUDFLARE_API_TOKEN` = token dari langkah 1
   - `CLOUDFLARE_ACCOUNT_ID` = Account ID di atas

Workflow `.github/workflows/ci-cd.yml`:

```yaml
name: ci-cd
on:
  push:
    branches: [main]
  pull_request:
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm test
  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

> `npm ci` butuh `package-lock.json` — file itu dibuat `npm install` Langkah 1
> dan **harus ikut ter-commit**, kalau tidak job `test` gagal di CI.

## Langkah 7 — Uji pipeline dan tambah fitur / C6 (±20 menit)

```cmd
(echo node_modules&echo .wrangler)> .gitignore
git add . && git commit -m "feat: notes worker with ci/cd"
git remote add origin https://github.com/<user>/notes-worker.git
git push -u origin main
```

> Di PowerShell perintah CMD di atas gagal: `&` adalah operator reserved
> (`AmpersandNotAllowed`), dan `&&` tidak didukung Windows PowerShell 5.1.
> Pakai versi berikut — jalankan tiap baris sendiri-sendiri:

```powershell
@("node_modules", ".wrangler") | Set-Content -Encoding ASCII .gitignore
git add .
git commit -m "feat: notes worker with ci/cd"
git remote add origin https://github.com/<user>/notes-worker.git
git push -u origin main
```

Di sesi ini repo yang dipakai adalah repo baru
https://github.com/WAGONEPC/notes-api-2023230021 (dibuat dengan
`gh repo create WAGONEPC/notes-api-2023230021 --public --source . --remote baru --push`).
Pastikan kedua job **test** dan **deploy** hijau di tab **Actions**.

> Bila push file workflow ditolak dengan pesan *"without `workflow` scope"*,
> jalankan `gh auth refresh -h github.com -s workflow`, authorize kode di
> https://github.com/login/device, lalu push ulang.

**Tugas Create (C6): endpoint `GET /notes/:id`.** Di `src/index.js`, tambahkan
blok berikut **setelah** baris `const url = new URL(request.url);` dan **sebelum**
path `/notes` dicek (`if (url.pathname !== "/notes")`). Jangan taruh blok ini
di atas deklarasi `url` — akan muncul `ReferenceError: Cannot access 'url' before
initialization` dan semua test gagal:

```js
const single = url.pathname.match(/^\/notes\/([^/]+)$/);
if (single) {
  if (request.method !== "GET") {
    return json({ error: "Method not allowed" }, 405);
  }
  const item = await env.NOTES.get(
    `note:${decodeURIComponent(single[1])}`, "json");
  if (!item) return json({ error: "Not found" }, 404);
  return json(item);
}
```

Tambahkan satu test di `test/index.test.js`, lalu jalankan ulang:

```js
test("GET /notes/:id returns note, 404 if missing", async () => {
  const env = { NOTES: fakeKV() };
  const created = await (await call("POST", JSON.stringify({ text: "halo" }), env)).json();
  const got = await call("GET", undefined, env, `/notes/${created.id}`);
  assert.equal(got.status, 200);
  assert.equal((await got.json()).text, "halo");
  const missing = await call("GET", undefined, env, "/notes/tidak-ada");
  assert.equal(missing.status, 404);
});
```

```cmd
npm test
git add . && git commit -m "feat: add GET /notes/:id"
git push
```

> Di PowerShell, `&&` tidak didukung Windows PowerShell 5.1 — jalankan
> `git add .` dan `git commit ...` sebagai dua perintah terpisah. Hasil yang
> diharapkan: `tests 5, pass 5, fail 0`. Push ini memicu deploy otomatis oleh
> Actions, tanpa `wrangler deploy` manual.

Verifikasi di URL produksi: id yang didapat dari POST → `GET /notes/<id>` balas
catatan yang sama (200), dan `/notes/tidak-ada` balas `404 {"error":"Not found"}`.

## Langkah 8 — Evaluasi dan clean-up (±15 menit)

Ukur latency 20 request berturut-turut dengan loop 20 kali:

> Peringatan PowerShell: jangan jalankan loop CMD `for /L %i in (1,1,20) do ...`
> di PowerShell (prompt `PS ...>`). PowerShell membaca `for` sebagai keyword
> loop-nya sendiri, sehingga muncul error
> `Missing opening '(' after keyword 'for'` (`MissingOpenParenthesisAfterKeyword`).
> Loop `for /L` hanya ada di CMD; di PowerShell pakai `ForEach-Object` (versi di bawah).

Versi CMD (hanya untuk CMD):

```cmd
for /L %i in (1,1,20) do curl.exe -s -o NUL -w "%{time_total} %{http_code}\n" https://notes-api-2023230021.notes-api-2023230021.workers.dev/notes
```

Ketik `%i` satu kali seperti di atas karena perintah dijalankan langsung di CMD.
Kalau nanti ditulis di file `.bat`, tulis `%%i` sebagai gantinya.

Versi PowerShell (loop `for /L` tidak ada di PowerShell):

```powershell
1..20 | ForEach-Object { curl.exe -s -o NUL -w '%{time_total} %{http_code}\n' 'https://notes-api-2023230021.notes-api-2023230021.workers.dev/notes' }
```

Jalankan juga di terminal lain (opsional, untuk video). Perintah ini menampilkan log
real-time; picu request GET `/notes` dari terminal lain saat ia jalan:

```cmd
npx wrangler tail
```

Hasil asli sesi ini (semua HTTP 200):

| Metrik | Request ke-1 | Rata-rata ke-2 s.d. 20 | Min | Maks |
|---|---|---|---|---|
| `time_total` (detik) | 0.7526 | 0.1925 | 0.1461 | 0.2427 |

Analisis untuk presenter: request pertama jauh lebih lambat (efek jaringan/dns dan
jalur dingin), request berikutnya stabil ±0.19 detik dari lokasi mesin ini — angka
ini **tidak boleh dibandingkan mentah-mentah** dengan AWS Lambda tanpa menyamakan
lokasi jaringan. Batas free plan Cloudflare Workers (hard limit harian) jauh lebih
aman dibanding risiko biaya AWS bila lupa clean-up.

**Clean-up (wajib, tunjukkan di akhir video):**

```cmd
npx wrangler delete
npx wrangler kv namespace delete --namespace-id db157160c51b46c0812a725208f0f53b
```

> Setelah clean-up, URL `.workers.dev` tidak lagi aktif — itu memang tujuan
> Langkah 8. Jangan commit API token/secrets ke repo mana pun.

---

## Troubleshooting (dari modul)

| Gejala | Penyebab | Solusi |
|---|---|---|
| `npm test` tidak menemukan test | Nama file/direktori | Pakai `test/*.test.js` dan `"type": "module"` |
| `crypto is not defined` | Node.js lama | Pakai Node.js 20+ |
| Deploy gagal: *not authenticated* | Belum login / token salah | `npx wrangler login` atau cek secret GitHub |
| Error binding `NOTES` undefined | ID KV belum diisi / binding beda nama | Samakan `binding` dengan `env.NOTES` |
| CI gagal `npm ci` | `package-lock.json` belum ter-commit | Commit lockfile |
| GET tidak langsung menampilkan data baru | KV eventually-consistent | Tunggu beberapa saat; pakai D1 bila perlu konsistensi kuat |
| Error 1101 | Exception pada handler | Cek `npx wrangler tail`, perbaiki handler |
| Limit harian terlampaui | Batas free plan | Kurangi request; cek limit terbaru di dokumentasi |
| Push workflow ditolak (*workflow scope*) | Scope token `gh` kurang | `gh auth refresh -h github.com -s workflow` |
| CMD: `Invalid JSON` padahal body benar | Kutip `curl -d` berubah di CMD | Pakai `--data-binary "@file.json"` (Langkah 5) |
| CMD: `mkdir` gagal menerima beberapa folder | CMD tidak punya `mkdir -p` | Buat satu folder per baris: `mkdir src`, `mkdir test`, `mkdir .github\workflows` |
| PowerShell: `UnexpectedToken: :"..."` saat `echo {"text":...} > note.json` | `{...}` dibaca PowerShell sebagai *script block* | Pakai versi PowerShell Langkah 5 (`WriteAllText` tanpa BOM) |
| PowerShell: `{"error":"Invalid JSON"}` padahal `note.json` terlihat benar | `Set-Content -Encoding utf8` di PS 5.1 menulis BOM `EF BB BF` yang ditolak Worker | Tulis file tanpa BOM: `[System.IO.File]::WriteAllText(..., (New-Object System.Text.UTF8Encoding $false))` |
| PowerShell: `AmpersandNotAllowed` / `&&` error | `&`/`&&` CMD tidak didukung PS 5.1 | Pakai `;` atau jalankan perintah satu per satu; buat `.gitignore` dengan `@("node_modules", ".wrangler") \| Set-Content -Encoding ASCII .gitignore` |
| PowerShell: `rem` tidak dikenal | Komentar CMD (`rem`) bukan komentar PowerShell | Di PowerShell komentar diawali `#` |
| `npm test`: semua test gagal `Cannot access 'url' before initialization` | Blok `GET /notes/:id` ditaruh sebelum `const url = new URL(request.url)` (TDZ) | Pindahkan deklarasi `url` ke atas blok C6; semua test akan pulih |
| PowerShell: `Missing opening '(' after keyword 'for'` saat menjalankan `for /L %i ...` | Loop `for /L` adalah sintaks CMD; `for` di PowerShell adalah keyword loop lain | Di PowerShell pakai `1..20 \| ForEach-Object { curl.exe ... }` (Langkah 8) |

## Pertanyaan refleksi (untuk penutup video)

1. **Implikasi V8 isolates terhadap cold start?** Isolate itu jauh lebih ringan daripada
   satu container/microVM per fungsi, jadi startup-nya sangat cepat (hampir tidak terasa
   cold start-nya). Konsekuensinya runtime hanya Web-standard API, bukan Node.js penuh,
   dan memori per request dibatasi.
2. **Kapan eventual consistency KV menimbulkan bug?** Misalnya habis POST catatan lalu
   GET langsung menampilkan list kosong, karena data baru belum tersebar ke semua edge.
   Mitigasi: tunggu/retry sesaat, atau pakai D1/Durable Objects bila datanya butuh
   konsistensi kuat (contoh: stok barang, saldo).
3. **Memisahkan staging dan production di pipeline?** Bedakan berdasarkan branch:
   push ke branch staging deploy ke worker staging (KV terpisah), push ke `main`
   deploy ke production. Di GitHub Actions job `deploy` diberi kondisi
   `if: github.ref == 'refs/heads/main'` untuk production, dan bisa ditambah
   approval manual (environment GitHub) sebelum deploy production.
