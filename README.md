# SvelteKit AI Agent Skill

**SvelteKit AI Agent Skill** adalah ekstensi _Workflow_ terstruktur khusus yang dirancang untuk kecerdasan buatan berbasis _agent_ (terutama untuk Antigravity / Agentic IDE). Skill ini mengubah wawasan AI bawaan menjadi wawasan sekaliber **SvelteKit Systems Engineer** tingkat senior.

Melalui _workflow_ ini, AI difokuskan secara kaku agar memproduksi arsitektur SvelteKit yang aman, rapi, dan paling modern (mendukung konvensi **Svelte 5 Runes**) tanpa celah terekspos kode _legacy_.

---

## Fitur Utama

Bila _Workflow_ ini dipicu, agen AI diprogram untuk secara otomatis memproses langkah-langkah eksklusif berikut:

1.  **Context Engine (Pendeteksian Konteks Otomatis):**
    Agen dilarang memprogram sebelum menggunakan alat sistemnya (run terminal/baca file) untuk memindai versi `package.json` Anda. Mengetahui apakah proyek menggunakan Svelte 4, Svelte 5, Tailwind CSS, serta TypeScript.

2.  **Intent Analysis:**
    Agen akan memisahkan fitur menjadi `FRONTEND`, `FULLSTACK`, atau `HYBRID` dan mengaplikasikan mode pengerjaan secara kondisional.

3.  **Hardcoded Policy Enforcement:**
    - **Mandat Svelte 5:** Jika _package_ menunjukkan versi `^5.x`, agen **DIHARAMKAN** memakai dekorator usang seperti `export let` dan diwajibkan selalu memakai struktur Runes masa depan (`$state`, `$derived`, `$effect`).
    - **Pemisahan Dinding Rahasia:** Agen secara proaktif menghindari pembuatan kode _Prisma_ / kebocoran env rahasia (`$env/*/private`) masuk dalam folder statis/komponen _Client_. Seluruh tugas _backend_ langsung dialihkan ke `+page.server.ts`.

4.  **Gatekeeping / Validation Mode:**
    Agen menguji logika pikirannya sediri secara interaktif sebelum menulis di _file system_.

---

## Cara Penggunaan (Antigravity & AI IDE)

_Skill_ cerdas ini tidak memerlukan peladen lokal (_server_), aplikasi pihak ketiga, maupun konfigurasi API rumit karena terintegrasi langsung dalam _memori native_ AI Antigravity.

### Instalasi File

1. Buka repositori target SvelteKit Anda.
2. Salin folder `workflows` dari repositori ini ke _root_ direktori SvelteKit Anda.
   ```text
   my-svelte-project/
   ├── src/
   ├── workflows/
   │   └── sveltekit-agent-skill.md  <-- Tempatkan di sini
   ├── package.json
   └── svelte.config.js
   ```

### Memicu (_Triggering_) AI

Saat Anda dalam sesi ngobrol/memerintah asisten AI Antigravity di dalam IDE Anda, cukup arahkan/sebutkan nama _workflow_ ini sebagai panduan utama:

**Menggunakan Sebutan Filename (Mention):**

> `"@workflows/sveltekit-agent-skill.md Buatkan saya sistem authentikasi form login beserta +page.server.ts nya."`

**Menggunakan Prompt Kalimat Alami:**

> `"Tolong bangun halaman profil user. Patuhi semua aturan di dalam workflows/sveltekit-agent-skill.md secara ketat!"`

_(Mulai dari detik tersebut, AI akan menjalankan inspeksi pre-kode persis layaknya instruksi tingkat lanjut yang tertera)._

---

## Penafian Keamanan

Instruksi ini bertujuan membimbing alur arsitektur AI dan meredam potensi halusinasi. Pastikan Anda tidak menghapus blok `Validation Gatekeeper` di dalam _workflow_ agar AI tidak membaurkan fungsi _Client_ dan _Server_ di dalam SvelteKit.
