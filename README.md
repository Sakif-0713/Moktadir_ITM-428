# PromptLab — AI-Assisted Knowledge & Prompt/RAG Evaluation Workbench

[![Live Demo](https://img.shields.io/badge/Live%20Demo-moktadiritm428.xo.je-10B981?style=flat-square&logo=googlechrome&logoColor=white)](https://moktadiritm428.xo.je/)
![Laravel](https://img.shields.io/badge/Laravel-13.x-FF2D20?style=flat-square&logo=laravel)
![PHP](https://img.shields.io/badge/PHP-8.3+-777BB4?style=flat-square&logo=php)
![MySQL](https://img.shields.io/badge/MySQL-8.0+%20%2F%20MariaDB-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PHPUnit](https://img.shields.io/badge/Tests-14%20Passed%20(43%20Assertions)-10B981?style=flat-square)
![Course](https://img.shields.io/badge/ZUMS-ITM%20427%20%2F%20ITM%20428%20Lab-2563EB?style=flat-square)

An enterprise-style **Software Engineering & RAG Evaluation Workbench** built with **Laravel MVC**. Designed for **ZUMS ITM 427 (Software Engineering)** & **ITM 428 (Software Engineering Lab)** aligned with **CLO1–CLO4**.

- **Live Hosted App:** https://moktadiritm428.xo.je/
- **1-Click Public Evaluator Demo:** https://moktadiritm428.xo.je/demo/guest-login *(no login required)*
- **GitHub Repository:** https://github.com/Sakif-0713/Moktadir_ITM-428

---

## ✨ Key Features

- **1-Click Evaluator Demo (`/demo/guest-login`):** Zero-login friction for instructors and reviewers; launches directly into a pre-seeded workspace.
- **Interactive 3D Homepage & SaaS UI:** 1-second intro splash, ambient pastel mesh background, and a 3D scroll-driven pipeline walkthrough explaining how RAG evaluation works.
- **Workspaces & Role Metadata:** Multi-workspace CRUD with ownership/contributor metadata.
- **Knowledge Base & Chunking Engine:** Upload `.txt`/`.md` files or paste text, inspect generated chunks, switch chunking strategies, and track document revision history.
- **Prompt Studio (Memento Pattern):** Edit system/user prompts with automatic `{{variable}}` detection, immutable version snapshots (`PromptVersion`), and one-click rollback.
- **Side-by-Side Test Runner (Facade Pattern):** Compare 1–4 prompt versions on the same query with latency (`ms`), token usage, retrieved chunks, and Pass/Fail regression status.
- **QA & Refactoring Audit (`RefactorLog`):** In-app traceability log documenting design pattern introductions and bug fixes.

---

## 🏛️ Software Engineering & Design Patterns

| Pattern | Implementation | Purpose |
|---|---|---|
| **Facade Pattern** | `App\Services\Facades\EvaluationFacade` | Unifies chunking, top-k retrieval, `{{variable}}` interpolation, Gemini API calls, automatic `DeterministicMockProvider` fallback, and rubric scoring behind one clean interface. |
| **Strategy Pattern** | `App\Services\RAG\Chunking\*`<br>`App\Services\RAG\Retrieval\*`<br>`App\Services\RAG\Evaluation\*` | Runtime-swappable algorithms for **Chunking** (*Fixed-Size* vs. *Paragraph-Boundary*), **Retrieval** (*Lexical Overlap* vs. *Hybrid Similarity*), and **Evaluation Rubrics** (*Grounding/Faithfulness* vs. *Completeness/Structure*). |
| **Memento Pattern** | `App\Services\Versioning\MementoService` | Captures immutable `PromptVersion` and `DocumentVersion` snapshots and supports safe rollback without losing history. |

---

## 🚀 Run Locally on Your PC (`php artisan` + MySQL)

### Prerequisites
- **PHP 8.3+** (with `pdo_mysql`, `pdo_sqlite`, `mbstring`, `openssl`, `tokenizer`)
- **Composer 2.x**
- **MySQL 8.0+** or **MariaDB 10.4+** (e.g., XAMPP, Laragon, WAMP, or standalone MySQL)

### Step-by-Step Setup

```bash
# 1. Clone the repository
git clone https://github.com/Sakif-0713/Moktadir_ITM-428.git
cd Moktadir_ITM-428

# 2. Install PHP dependencies
composer install

# 3. Create environment file & generate application key
cp .env.example .env
php artisan key:generate
```

*(On Windows PowerShell, use `copy .env.example .env` instead of `cp`.)*

### Configure MySQL in `.env`
Create an empty MySQL database named `rag_workbench` (in phpMyAdmin or MySQL CLI: `CREATE DATABASE rag_workbench;`), then verify `.env` has:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=rag_workbench
DB_USERNAME=root
DB_PASSWORD=
```

### Populate the Database (Choose Either Method)

**Option A — Using Laravel Migrations & Seeders (Recommended):**
```bash
php artisan migrate --seed
```

**Option B — Importing Standalone `database.sql` Directly:**
```bash
mysql -u root -p rag_workbench < database.sql
```
*(Or in **phpMyAdmin**: select `rag_workbench` → **Import** → choose [`database.sql`](database.sql) → **Go**.)*

### Start the Local Server
```bash
php artisan serve
```
Open **http://127.0.0.1:8000** in your browser and click **Launch 1-Click Live Demo**.

---

## 🌐 InfinityFree Shared Hosting Deployment

1. **Select PHP 8.3** in InfinityFree Control Panel → **Select PHP Version**.
2. **Create MySQL Database** and import [`database.sql`](database.sql) via **phpMyAdmin**.
3. **Prepare Production Files Locally:**
   ```bash
   composer install --no-dev --optimize-autoloader
   cp .env.infinityfree.example .env
   ```
   Update `.env` with your InfinityFree `APP_URL`, `DB_HOST`, `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD`.
4. **Upload** `.htaccess`, `.env`, `artisan`, `composer.json`, `app/`, `bootstrap/`, `config/`, `database/`, `public/`, `resources/`, `routes/`, `storage/`, and `vendor/` into `htdocs/`.

---

## 🧪 Running the Automated QA Test Suite
```bash
php artisan test
```
**Verification:** `14 passed, 43 assertions` across:
- **Unit Tests:** Chunking, Retrieval, and Evaluation Rubric Strategies
- **Boundary & Robustness Tests:** Empty documents, zero/oversized chunk clamping, missing `{{variables}}`, and simulated HTTP 429 API fallback
- **Integration Tests:** End-to-end `EvaluationFacade` pipeline & `MementoService` rollback
- **Smoke Tests:** 1-click guest login, all primary routes HTTP 200, validation errors, and 404 handling
