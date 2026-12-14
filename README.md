# TicketFlash (`ticket_system`) — Fullstack Django Lab 5A & 5B

ระบบจองตั๋วคอนเสิร์ตออนไลน์พัฒนาด้วย Django ตามใบงานปฏิบัติการที่ 5 (Lab 5A & 5B)

## โครงสร้างแอปพลิเคชัน
- **`events`**: โมเดล `Category` และ `Event` (Normalization 3NF, `ForeignKey` แบบ `SET_NULL`, `related_name='events'`), Class-Based Views (`EventListView` ใช้ `select_related('category')`, `EventDetailView`)
- **`orders`**: โมเดล `Order`, `OrderForm(ModelForm)` พร้อม Custom Validation (`clean_quantity()`), Function-Based Views (`create_order` ใช้ `commit=False`, ตัดสต็อก และ PRG Pattern `redirect('order-success', ...)`)
- **`payments`**: โมเดล `Payment` (`OneToOneField` เชื่อม `Order`) และหน้า `checkout`
- **`templates/base.html` & `static/css/style.css`**: โครงสร้าง Template Inheritance แบบ DRY และไฟล์ CSS กลาง

## วิธีรันโปรเจกต์
```bash
python -m venv venv
# Windows PowerShell
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
เปิดเบราว์เซอร์ไปที่ `http://127.0.0.1:8000/`
