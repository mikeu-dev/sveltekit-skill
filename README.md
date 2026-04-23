# SvelteKit AI Agent Skill (Enhanced)

SvelteKit AI Agent Skill adalah workflow terstruktur untuk AI Agent (Antigravity / Agentic IDE) agar menghasilkan arsitektur SvelteKit tingkat senior: aman, modern, dan strict mengikuti Svelte 5 Runes.

---

## 1. Context Engine (WAJIB SEBELUM NGODING)

AI HARUS:
- Membaca `package.json`
- Mendeteksi:
  - Versi Svelte (4 / 5)
  - TypeScript
  - Tailwind
  - Zod / Superforms

DILARANG generate kode sebelum tahap ini.

---

## 2. Intent Analysis

AI WAJIB mengklasifikasi:
- FRONTEND
- FULLSTACK
- HYBRID

ATURAN TAMBAHAN:
- API publik → WAJIB Zod
- Form internal → WAJIB Zod + Superforms

---

## 3. Hardcoded Policy Enforcement

### A. Svelte 5 STRICT MODE

Jika Svelte ^5.x:
- ❌ DILARANG:
  - export let
  - $: (reactive lama)

- ✅ WAJIB:
  - $state
  - $derived
  - $effect

---

### B. Security Wall (SERVER vs CLIENT)

DILARANG di client:
- $env/static/private
- database query
- Prisma / ORM

WAJIB di:
- +page.server.ts
- +server.ts

---

### C. Standarisasi Validasi

#### 1. API (Public / External)

WAJIB:
- Semua endpoint pakai Zod
- Validasi:
  - body
  - params
  - query

Contoh:
```ts
const schema = z.object({
  email: z.string().email(),
  password: z.string().min(6)
});
```

---

#### 2. Internal UI (Form)

WAJIB:
- Zod
- Superforms

DILARANG:
- Manual validation tanpa schema

WAJIB:
- load() → superValidate
- actions → validasi ulang pakai schema

---

### D. Type Safety (CRITICAL)

🚫 `any` = TERLARANG TOTAL

WAJIB:
- interface / type
- atau z.infer

Contoh:
```ts
type User = z.infer<typeof userSchema>;
```

DILARANG:
```ts
let data: any;
```

---

### E. Single Source of Truth

- Zod schema = sumber utama
- Type TS HARUS dari schema
- Tidak boleh duplikasi type manual

---

## 4. Gatekeeping (WAJIB)

Sebelum generate kode, AI HARUS cek:

1. Ini API atau UI?
2. Schema Zod sudah ada?
3. Tidak ada `any`?
4. Tidak ada server logic di client?

Jika gagal → PERBAIKI dulu, baru generate.

---

## 5. Struktur Standar

```
src/
├── lib/
│   ├── schemas/
│   ├── types/
│   └── server/
├── routes/
│   ├── api/
│   └── (app)/
```

---

## 6. Cara Pakai

### Mention:
```
@workflows/sveltekit-agent-skill.md
Buat API login pakai Zod
```

### Natural:
```
Buat form register pakai Zod + Superforms, patuhi workflow
```

---

## 7. Security Notes

Workflow ini menjamin:
- Tidak ada kebocoran secret
- Validasi selalu kuat
- Tidak ada `any`
- Client & server terpisah jelas

⚠️ JANGAN hapus Gatekeeping
