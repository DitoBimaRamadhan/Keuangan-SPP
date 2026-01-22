# 📖 Panduan Penggunaan Sistem Manajemen Pembayaran SPP

Dokumentasi lengkap untuk menggunakan Sistem Manajemen Pembayaran SPP dengan fitur billing otomatis, payment gateway, dan AI financial reporting.

---

## 📑 Daftar Isi

1. [Instalasi & Setup](#instalasi--setup)
2. [Menjalankan Aplikasi](#menjalankan-aplikasi)
3. [Fitur Utama](#fitur-utama)
4. [API Endpoints](#api-endpoints)
5. [Webhook Testing](#webhook-testing)
6. [Dashboard](#dashboard)
7. [Scheduled Jobs](#scheduled-jobs)
8. [AI Financial Report](#ai-financial-report)
9. [Troubleshooting](#troubleshooting)

---

## 🛠️ Instalasi & Setup

### Prerequisites

- Python 3.8 atau lebih tinggi
- pip (Python package manager)
- Git (opsional)
- Postman atau cURL (untuk testing API)

### Langkah Instalasi

#### 1. Clone atau Download Project
```bash
cd "d:\KULIAH\Semester 3\Pemrograman Berorientasi Objek untuk Sistem AI Agenik\Tugas\Keuangan SPP"
```

#### 2. Buat Virtual Environment (Opsional tapi Recommended)
```bash
# Windows (PowerShell)
python -m venv venv
.\venv\Scripts\Activate.ps1

# Windows (CMD)
python -m venv venv
venv\Scripts\activate.bat

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

#### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

**Dependencies yang diinstall:**
- Flask: Web framework
- SQLAlchemy: ORM database
- APScheduler: Scheduled jobs
- Flask-SQLAlchemy: Flask database extension
- python-dotenv: Environment variables
- requests: HTTP client
- pandas: Data analysis (untuk AI report)

#### 4. Setup Database
Database akan otomatis dibuat saat aplikasi pertama kali dijalankan dengan data sample:
- 4 Program Studi dengan SPP amount berbeda
- 4 Payment Methods (Bank Transfer, Virtual Account, E-Wallet, Credit Card)
- Sample mahasiswa

### Konfigurasi

Edit file `app/config.py` untuk mengubah konfigurasi:

```python
# Konfigurasi Billing
BILLING_DAYS_BEFORE_DUE = 14  # Due date 14 hari setelah semester start
OVERDUE_PENALTY_PER_DAY = 10000  # Denda Rp 10.000/hari
OVERDUE_MAX_PENALTY = 500000  # Denda maksimal Rp 500.000

# Webhook Secret (untuk signature verification)
PAYMENT_GATEWAY_SECRET = 'webhook-secret'

# Email Configuration (opsional)
MAIL_SERVER = 'smtp.gmail.com'
MAIL_PORT = 587
MAIL_USERNAME = 'your-email@gmail.com'
MAIL_PASSWORD = 'your-app-password'
```

---

## 🚀 Menjalankan Aplikasi

### Start Server Development

#### Windows (PowerShell)
```powershell
python app.py
```

#### Windows (Command Prompt)
```cmd
python app.py
```

#### macOS/Linux
```bash
python3 app.py
```

**Output:**
```
 * Running on http://127.0.0.1:5000
 * Debug mode: on
```

Aplikasi akan berjalan di: **http://localhost:5000**

### Start Script Alternatif

Windows juga menyediakan script helper:

```bash
# PowerShell
.\RUN.ps1

# Batch
RUN.bat
```

---

## ✨ Fitur Utama

### 1. 📊 Billing Management (Manajemen Tagihan)

#### Generate Billing Otomatis
Sistem secara otomatis generate tagihan SPP untuk semua mahasiswa aktif pada awal semester dengan:
- **Amount**: Berdasarkan program studi
  - Teknik Informatika: Rp 5.000.000
  - Ekonomi: Rp 4.000.000
  - Hukum: Rp 3.500.000
  - Teknik Sipil: Rp 5.500.000

- **Due Date**: 14 hari setelah semester dimulai
- **Status Awal**: Unpaid

#### Manual Generate Billing
Jika perlu manual:
```python
from app.services.billing_service import BillingService

service = BillingService()
result = service.generate_billing_for_semester(semester_id=1, billing_due_days=14)
print(result)
# Output: {'success': True, 'message': '...', 'created_count': 50}
```

### 2. 💰 Payment Processing (Pemrosesan Pembayaran)

#### Record Manual Payment
Untuk mencatat pembayaran yang diterima manual/ATM:

```python
from app.services.payment_service import PaymentService

service = PaymentService()
result = service.process_payment(
    billing_id=1,
    amount=5000000,
    payment_method_id=1,  # ID metode pembayaran
    transaction_id='TXN-001',
    gateway_name='manual'
)
```

#### Update Status Billing
Status billing otomatis updated berdasarkan jumlah pembayaran:
- **Status Unpaid**: Jika belum ada pembayaran
- **Status Partial**: Jika pembayaran < total amount
- **Status Paid**: Jika pembayaran >= total amount

### 3. ⏰ Reminder & Penalty (Pengingat & Denda)

#### Auto Penalty Calculation
- **Trigger**: Setiap hari jam 00:00 (midnight)
- **Calculation**: Rp 10.000 per hari keterlambatan
- **Maximum**: Rp 500.000
- **Auto Update**: Status berubah ke 'overdue' jika melewati due date

#### Payment Reminders
- **Jadwal**: Setiap hari jam 09:00
- **Scope**: 
  - Tagihan akan jatuh tempo dalam 7 hari ke depan
  - Tagihan yang sudah overdue
- **Action**: Send email reminders (bisa dikustomisasi)

### 4. 🚫 KRS Blocking (Blokir KRS)

Mahasiswa **tidak bisa mendaftar KRS** jika memiliki tunggakan (outstanding balance > 0) pada:
- Status unpaid
- Status partial
- Status overdue

Check fungsi:
```python
from app.services.billing_service import BillingService

service = BillingService()
result = service.can_student_register_krs(student_id=1)
# Output: {'can_register': True/False, 'message': '...', 'outstanding': 0}
```

### 5. 📈 Dashboard Keuangan

#### Per Mahasiswa
```
Total Tagihan:  Rp 10.000.000
Sudah Bayar:    Rp 5.000.000
Sisa Bayar:     Rp 5.000.000
Denda:          Rp 100.000
Status:         Partial
```

#### Per Program Studi
```
Program Studi:          Teknik Informatika
Jumlah Mahasiswa:       25
Collection Rate:        68% (17 lunas, 8 partial/unpaid)
Total Revenue:          Rp 85.000.000
Average Payment:        Rp 5.000.000
```

---

## 🔌 API Endpoints

### Base URL
```
http://localhost:5000/api
```

### Billing Endpoints

#### 1. Generate Billing Untuk Semester
```http
POST /api/billing/generate/<semester_id>
Content-Type: application/json

{
    "due_days": 14
}
```

**Response Success (200):**
```json
{
    "success": true,
    "message": "Billing generated successfully",
    "created_count": 50,
    "failed_count": 0
}
```

#### 2. Get Billing Summary (Per Mahasiswa)
```http
GET /api/billing/summary/<student_id>
```

**Response (200):**
```json
{
    "student": {
        "id": 1,
        "nim": "2023001",
        "name": "John Doe",
        "program_studi": "Teknik Informatika"
    },
    "total_billed": 10000000,
    "total_paid": 5000000,
    "total_outstanding": 5000000,
    "billings": [
        {
            "id": 1,
            "semester": "2023-2024 Genap",
            "total_amount": 5000000,
            "paid_amount": 5000000,
            "remaining_amount": 0,
            "status": "paid",
            "due_date": "2024-03-15",
            "penalty": 0
        },
        {
            "id": 2,
            "semester": "2023-2024 Ganjil",
            "total_amount": 5000000,
            "paid_amount": 0,
            "remaining_amount": 5000000,
            "status": "unpaid",
            "due_date": "2024-09-15",
            "penalty": 100000
        }
    ]
}
```

#### 3. Check KRS Eligibility
```http
GET /api/billing/check-krs/<student_id>
```

**Response (200):**
```json
{
    "can_register": true,
    "message": "Mahasiswa bisa mendaftar KRS",
    "outstanding": 0
}
```

Atau jika ada tunggakan:
```json
{
    "can_register": false,
    "message": "Mahasiswa memiliki tunggakan sebesar Rp 5.000.000",
    "outstanding": 5000000
}
```

### Payment Endpoints

#### 1. Process Payment
```http
POST /api/payment/process
Content-Type: application/json

{
    "billing_id": 1,
    "amount": 5000000,
    "payment_method_id": 1,
    "transaction_id": "TXN-2024-001",
    "gateway_name": "manual"
}
```

**Response (200):**
```json
{
    "success": true,
    "message": "Pembayaran sebesar Rp 5.000.000 berhasil dicatat",
    "payment": {
        "id": 1,
        "reference_code": "PAY-20240115-001",
        "amount": 5000000,
        "status": "confirmed",
        "payment_date": "2024-01-15T10:30:00Z",
        "transaction_id": "TXN-2024-001"
    },
    "billing": {
        "id": 1,
        "status": "paid",
        "paid_amount": 5000000,
        "remaining_amount": 0
    }
}
```

#### 2. Get Payment History
```http
GET /api/payment/history/<student_id>
```

**Response (200):**
```json
{
    "student_id": 1,
    "total_payments": 3,
    "payments": [
        {
            "id": 1,
            "reference_code": "PAY-20240115-001",
            "amount": 2500000,
            "status": "confirmed",
            "payment_date": "2024-01-15T10:30:00Z",
            "gateway_name": "manual",
            "billing_id": 2
        }
    ]
}
```

#### 3. Get Payment Statistics
```http
GET /api/payment/statistics
Query Params:
  - start_date: "2024-01-01" (ISO format, opsional)
  - end_date: "2024-12-31" (ISO format, opsional)
```

**Response (200):**
```json
{
    "total_payments": 45,
    "total_amount": 225000000,
    "average_amount": 5000000,
    "date_range": "2024-01-01 to 2024-12-31"
}
```

### Webhook Endpoints

#### 1. Payment Webhook (dari Payment Gateway)
```http
POST /api/webhook/payment
Content-Type: application/json

{
    "transaction_id": "TXN-2024-001",
    "reference_code": "PAY-20240115-001",
    "amount": 5000000,
    "status": "success",
    "signature": "hmac-sha256-signature"
}
```

**Response (200):**
```json
{
    "success": true,
    "message": "Webhook processed successfully"
}
```

#### 2. Simulate Payment Webhook (Testing)
```http
POST /api/webhook/simulate
Content-Type: application/json

{
    "reference_code": "PAY-20240115-001",
    "amount": 5000000,
    "status": "success"
}
```

---

## 🧪 Webhook Testing

### Menggunakan cURL

#### Test Payment Webhook
```bash
curl -X POST http://localhost:5000/api/webhook/payment \
  -H "Content-Type: application/json" \
  -d '{
    "transaction_id": "TXN-2024-001",
    "reference_code": "PAY-20240115-001",
    "amount": 5000000,
    "status": "success",
    "signature": "test-signature"
  }'
```

#### Simulate Payment (Testing)
```bash
curl -X POST http://localhost:5000/api/webhook/simulate \
  -H "Content-Type: application/json" \
  -d '{
    "reference_code": "PAY-20240115-001",
    "amount": 5000000,
    "status": "success"
  }'
```

### Menggunakan Postman

1. **Create New Request**
   - Method: `POST`
   - URL: `http://localhost:5000/api/webhook/payment`

2. **Headers Tab:**
   - Key: `Content-Type`
   - Value: `application/json`

3. **Body Tab:**
   - Select: `raw`
   - Select: `JSON`
   - Paste webhook payload:
   ```json
   {
     "transaction_id": "TXN-2024-001",
     "reference_code": "PAY-20240115-001",
     "amount": 5000000,
     "status": "success",
     "signature": "test-signature"
   }
   ```

4. **Click Send**

### Response Codes

| Code | Meaning | Action |
|------|---------|--------|
| 200 | Webhook processed successfully | Payment updated |
| 400 | Invalid webhook payload | Check payload format |
| 401 | Signature verification failed | Check webhook secret |
| 404 | Payment not found | Verify reference_code |
| 500 | Server error | Check logs |

---

## 📊 Dashboard

### Akses Dashboard
```
http://localhost:5000/dashboard
```

### Fitur Dashboard

#### 1. Overview Keuangan
- Total Revenue (Bulan Ini)
- Collection Rate (%)
- Rata-rata Pembayaran
- Mahasiswa dengan Tunggakan

#### 2. Per Student Analytics
- Riwayat Pembayaran
- Status Tagihan
- Outstanding Balance
- Calculation Denda

#### 3. Per Program Studi Analytics
- Collection Rate per Prodi
- Revenue Breakdown
- Student Distribution

#### 4. Payment Charts
- Grafik Pembayaran per Bulan
- Trend Tunggakan
- Status Distribution (Paid/Partial/Unpaid)

---

## ⏲️ Scheduled Jobs

### Jobs yang Berjalan Otomatis

#### 1. Generate Billing Job
- **Jadwal**: Hari pertama setiap bulan, jam 00:00
- **Task**: Membuat billing untuk semua mahasiswa aktif
- **Config**: `app/schedulers/billing_scheduler.py`

```
Jadwal: 1 Januari, 1 Februari, 1 Maret, dst...
Jam: 00:00 (Tengah malam)
Aksi: generate_billing_for_semester()
```

#### 2. Update Penalty Job
- **Jadwal**: Setiap hari, jam 00:00
- **Task**: Hitung dan update denda keterlambatan
- **Calculation**: Rp 10.000/hari (max Rp 500.000)

```
Jadwal: Setiap hari
Jam: 00:00
Aksi: calculate_penalty() + update status to overdue
```

#### 3. Send Reminder Job
- **Jadwal**: Setiap hari, jam 09:00
- **Task**: Kirim reminder pembayaran ke:
  - Mahasiswa dengan due date dalam 7 hari
  - Mahasiswa dengan status overdue

```
Jadwal: Setiap hari
Jam: 09:00
Aksi: send_email_reminder() [masih simulasi]
```

### Monitor Scheduled Jobs

Cek status scheduler di logs:
```bash
# Check logs
tail -f logs/app.log | grep -i scheduler
```

### Disable/Enable Scheduled Jobs

Edit `app/__init__.py`:
```python
# Disable scheduler
# setup_billing_scheduler(app)

# Atau gunakan environment variable
if os.getenv('ENABLE_SCHEDULER', 'true') == 'true':
    setup_billing_scheduler(app)
```

---

## 🤖 AI Financial Report

### Generate Financial Report

#### Method 1: Via API
```http
POST /api/ai/financial-report
Content-Type: application/json

{
    "start_date": "2024-01-01",
    "end_date": "2024-12-31",
    "include_recommendations": true
}
```

**Response (200):**
```json
{
    "period": "2024-01-01 to 2024-12-31",
    "summary": {
        "total_revenue": 225000000,
        "total_invoiced": 250000000,
        "collection_rate": 90,
        "total_students": 50,
        "students_paid": 45,
        "students_partial": 3,
        "students_unpaid": 2
    },
    "monthly_breakdown": [
        {
            "month": "2024-01",
            "revenue": 15000000,
            "collection_rate": 85
        }
    ],
    "top_debtors": [
        {
            "rank": 1,
            "nim": "2023001",
            "name": "John Doe",
            "outstanding": 5000000,
            "days_overdue": 45
        }
    ],
    "recommendations": [
        "Kirim reminder ke 5 mahasiswa dengan tunggakan > 2 bulan",
        "Lakukan follow-up ke 3 mahasiswa dengan tunggakan > 3 bulan",
        "Pertimbangkan payment plan untuk 2 mahasiswa dengan tunggakan > 6 bulan"
    ]
}
```

#### Method 2: Via Python Script
```python
from app.services.ai_service import AIService

service = AIService()
report = service.generate_financial_report(
    start_date='2024-01-01',
    end_date='2024-12-31'
)

print(report)
```

#### Method 3: From CSV File
```python
from app.services.ai_service import AIService

service = AIService()
report = service.analyze_payment_csv('path/to/payments.csv')

# Export to file
import json
with open('financial_report.json', 'w') as f:
    json.dump(report, f, indent=2, ensure_ascii=False)
```

### Sample Payment CSV Format

File: `payments.csv`
```csv
nim,nama,jumlah,tanggal,status,program_studi
2023001,John Doe,2500000,2024-01-15,confirmed,Teknik Informatika
2023002,Jane Smith,5000000,2024-01-20,confirmed,Ekonomi
2023003,Bob Wilson,0,2024-02-15,unpaid,Teknik Informatika
2023001,John Doe,2500000,2024-02-15,confirmed,Teknik Informatika
```

### AI Insights yang Dihasilkan

1. **Total Revenue**: Jumlah uang yang sudah masuk
2. **Collection Rate**: % mahasiswa yang sudah bayar
3. **Top 10 Debtors**: Mahasiswa dengan tunggakan terbesar
4. **Monthly Trend**: Analisis pembayaran per bulan
5. **Recommendations**: Saran aksi untuk finance team

---

## 🆘 Troubleshooting

### 1. Database Error: "sqlite3.DatabaseError"

**Problem**: Database corrupt atau gagal initialize

**Solution**:
```bash
# Delete database file
del spp_management.db

# Restart application
python app.py
```

Database akan otomatis dibuat ulang dengan sample data.

### 2. Port 5000 Already in Use

**Problem**: Port 5000 sudah digunakan aplikasi lain

**Solution**:
```bash
# Change port in app.py
app.run(debug=True, port=5001)
```

Atau gunakan environment variable:
```bash
$env:FLASK_PORT = 5001
python app.py
```

### 3. Scheduler Not Running

**Problem**: Scheduled jobs tidak berjalan

**Solution**:
```python
# Check di app/__init__.py
from app.schedulers import setup_billing_scheduler

if __name__ == '__main__':
    setup_billing_scheduler(app)  # Make sure ini ada
    app.run(debug=True)
```

**Atau** check logs:
```bash
tail -f logs/app.log
```

### 4. Webhook Signature Verification Failed

**Problem**: `Webhook signature verification failed`

**Solution**:
```bash
# Check webhook secret di config.py
PAYMENT_GATEWAY_SECRET = 'correct-secret-key'

# Make sure signature calculation match
# Gunakan HMAC-SHA256 dengan secret key yang sama
```

### 5. Email Not Sending

**Problem**: Email reminder tidak terkirim

**Solution**:
```python
# Cek konfigurasi di app/config.py
MAIL_SERVER = 'smtp.gmail.com'
MAIL_PORT = 587
MAIL_USERNAME = 'your-email@gmail.com'
MAIL_PASSWORD = 'app-password'  # Use app password for Gmail

# Atau skip email setup (simulasi only)
# Cek di send_reminder_job() - bisa disesuaikan
```

### 6. Student Not Found in Billing Generation

**Problem**: Beberapa mahasiswa tidak terinclude dalam billing generation

**Solution**:
```python
# Pastikan mahasiswa memiliki status 'active'
# Check di database:
SELECT * FROM student WHERE status != 'active';

# Update status jika perlu
UPDATE student SET status = 'active' WHERE id = 1;
```

### 7. KRS Block Not Working

**Problem**: Mahasiswa dengan tunggakan masih bisa register KRS

**Solution**:
```python
# Check KRS registration endpoint
# Pastikan panggil can_student_register_krs() sebelum allow registration

from app.services.billing_service import BillingService

bs = BillingService()
result = bs.can_student_register_krs(student_id)

if not result['can_register']:
    # Block registration
    return {'error': result['message']}, 403
```

---

## 📝 Log Files

Aplikasi menyimpan logs di folder `logs/`:

```
logs/
├── app.log          # Main application logs
├── error.log        # Error logs
└── payment.log      # Payment transaction logs
```

**View Logs**:
```bash
# Real-time log monitoring (Windows PowerShell)
Get-Content logs/app.log -Wait

# Real-time log monitoring (macOS/Linux)
tail -f logs/app.log

# View error logs
type logs/error.log

# Search for specific error
grep -i "error" logs/app.log
```

---

## 📞 Support & Contact

Untuk bantuan atau pertanyaan:

1. **Check Documentation**: Baca file `README.md` dan `IMPLEMENTATION_GUIDE.md`
2. **Check Logs**: Lihat `logs/app.log` untuk error details
3. **Review Test Cases**: Lihat `tests/` folder untuk usage examples

---

## 📌 Cheat Sheet

### Common Commands

```bash
# Start application
python app.py

# Generate billing manually
curl -X POST http://localhost:5000/api/billing/generate/1

# Get student billing summary
curl http://localhost:5000/api/billing/summary/1

# Check KRS eligibility
curl http://localhost:5000/api/billing/check-krs/1

# Process payment
curl -X POST http://localhost:5000/api/payment/process \
  -H "Content-Type: application/json" \
  -d '{"billing_id":1,"amount":5000000,"payment_method_id":1,"transaction_id":"TXN001"}'

# Simulate webhook payment
curl -X POST http://localhost:5000/api/webhook/simulate \
  -H "Content-Type: application/json" \
  -d '{"reference_code":"PAY-001","amount":5000000,"status":"success"}'

# Get financial report
curl http://localhost:5000/api/ai/financial-report

# View logs
tail -f logs/app.log
```

---

## 🎓 Learning Outcomes

Setelah menggunakan sistem ini, Anda akan memahami:

- ✅ Payment state management dan status tracking
- ✅ Scheduled background jobs dengan APScheduler
- ✅ Financial reporting dan data analytics
- ✅ Webhook handling untuk payment gateway integration
- ✅ Database transactions dan atomicity
- ✅ RESTful API design dan implementation
- ✅ AI-powered insights generation

---

**Versi**: 1.0  
**Last Updated**: January 2026  
**Status**: ✅ Production Ready
