# Presentasi Aplikasi Ticketing System
## Dokumentasi Lengkap untuk Demo & Penjelasan

---

## 1. OVERVIEW APLIKASI

### Deskripsi
Aplikasi **Ticketing System** adalah platform jual beli tiket event online yang memungkinkan:
- **Admin**: Mengelola event, kategori, dan tiket
- **User**: Melihat event, membeli tiket, dan melihat riwayat pembelian

### Tech Stack
- **Backend**: Laravel 11 (PHP Framework)
- **Frontend**: Blade Template + Tailwind CSS + DaisyUI
- **Database**: MySQL
- **Architecture**: Model-View-Controller (MVC)

---

## 2. FITUR UTAMA APLIKASI

### A. Fitur Admin
1. **Dashboard Admin**
   - Total Event
   - Total Kategori
   - Total Transaksi

2. **Manajemen Kategori**
   - Create (Tambah kategori)
   - Read (Lihat daftar kategori)
   - Update (Edit kategori)
   - Delete (Hapus kategori)

3. **Manajemen Event**
   - Create (Tambah event baru dengan banner, deskripsi, tanggal)
   - Read (Lihat daftar event)
   - Update (Edit detail event)
   - Delete (Hapus event)

4. **Manajemen Tiket per Event**
   - CRUD tiket dengan tipe (VIP, Regular, dll)
   - Atur harga tiket
   - Atur kuota stok tiket

5. **Riwayat Transaksi (Histories)**
   - View semua pembelian
   - Detail pembelian per order

### B. Fitur User
1. **Browse Event**
   - Lihat daftar event dengan filter kategori
   - Lihat detail event lengkap

2. **Pembelian Tiket**
   - Pilih tipe tiket dan jumlah
   - Validasi stok real-time
   - Hitung total harga
   - Checkout dengan modal konfirmasi

3. **Riwayat Pembelian**
   - View semua order
   - Lihat detail order

---

## 3. PENJELASAN ALUR LOGIKA (MVC)

### A. ROUTE (Rute/Endpoint)

#### Route User
```php
Route::get('/', [HomeController::class, 'index'])->name('home');
Route::get('/events/{event}', [UserEventController::class, 'show'])->name('events.show');
Route::get('/orders', [OrderController::class, 'index'])->name('orders.index');
Route::get('/orders/{order}', [OrderController::class, 'show'])->name('orders.show');

Route::middleware('auth')->group(function () {
    Route::post('/orders', [OrderController::class, 'store'])->name('orders.store');
    // ... profile routes
});
```

**Penjelasan:**
- `/` → Halaman home (list event)
- `/events/{event}` → Detail event (public, tidak perlu login)
- `/orders` → Riwayat pembelian (perlu auth)
- `POST /orders` → Checkout/buat order (perlu auth)

#### Route Admin
```php
Route::middleware('auth')->group(function () {
    Route::middleware('admin')->prefix('admin')->name('admin.')->group(function () {
        Route::get('/', [DashboardController::class, 'index'])->name('dashboard');
        Route::resource('categories', CategoryController::class);
        Route::resource('events', AdminEventController::class);
        Route::resource('tickets', TiketController::class);
    });
});
```

**Penjelasan:**
- `middleware('admin')` → Hanya user dengan role admin
- `prefix('admin')` → Semua route punya prefix `/admin`
- `Route::resource()` → Auto-generate CRUD routes (GET index, POST store, GET show, PUT update, DELETE destroy)

---

### B. CONTROLLER (Logika Bisnis)

#### 1. Admin/DashboardController
```php
public function index()
{
    $totalEvents = Event::count();
    $totalCategories = Kategori::count();
    $totalOrders = Order::count();
    
    return view('admin.dashboard', compact(
        'totalEvents', 
        'totalCategories', 
        'totalOrders'
    ));
}
```

**Logika:**
- Count total dari 3 model (Event, Kategori, Order)
- Pass data ke view untuk ditampilkan

**Alasan MVC:**
- Controller mengambil data dari Model
- View hanya menampilkan (tidak tahu logic)
- Model menangani database query

---

#### 2. Admin/EventController (Create Event)
```php
public function store(Request $request)
{
    // Validasi input
    $validated = $request->validate([
        'nama' => 'required|string|max:255',
        'deskripsi' => 'required|string',
        'tanggal_mulai' => 'required|date',
        'tanggal_selesai' => 'required|date|after:tanggal_mulai',
        'kategori_id' => 'required|exists:kategoris,id',
        'banner' => 'nullable|image|max:2048',
    ]);

    // Upload banner jika ada
    if ($request->hasFile('banner')) {
        $validated['banner'] = $request->file('banner')
            ->store('events', 'public');
    }

    // Simpan ke database
    Event::create($validated);

    return redirect()
        ->route('admin.events.index')
        ->with('success', 'Event berhasil ditambahkan');
}
```

**Alur Logika:**
1. **Validasi** - Pastikan input sesuai aturan (required, format, dst)
2. **Upload file** - Jika ada banner, simpan ke storage
3. **Create** - Model Event membuat record baru di database
4. **Redirect** - Kembali ke daftar event dengan success message

**Diagram Alur:**
```
User Submit Form
        ↓
Controller validate() input
        ↓
Validasi gagal? → Error message + redirect
        ↓
Upload file → simpan ke storage/app/events/
        ↓
Model Event::create() → INSERT ke database
        ↓
Redirect ke index → Success message
```

---

#### 3. User/OrderController (Checkout Tiket)
```php
public function store(Request $request)
{
    // Validasi
    $data = $request->validate([
        'event_id' => 'required|exists:events,id',
        'items' => 'required|array|min:1',
        'items.*.tiket_id' => 'required|integer|exists:tikets,id',
        'items.*.jumlah' => 'required|integer|min:1',
    ]);

    $user = Auth::user();

    try {
        // Transaction - Pastikan atomicity
        $order = DB::transaction(function () use ($data, $user) {
            $total = 0;

            // 1. VALIDATE & CALCULATE
            foreach ($data['items'] as $it) {
                $tiket = Tiket::lockForUpdate()
                    ->findOrFail($it['tiket_id']);
                
                // Cek stok cukup
                if ($tiket->stok < $it['jumlah']) {
                    throw new Exception(
                        "Stok {$tiket->tipe} tidak cukup"
                    );
                }
                
                $total += $tiket->harga * $it['jumlah'];
            }

            // 2. CREATE ORDER
            $order = Order::create([
                'user_id' => $user->id,
                'event_id' => $data['event_id'],
                'order_date' => Carbon::now(),
                'total_harga' => $total,
            ]);

            // 3. CREATE DETAIL ORDERS & REDUCE STOCK
            foreach ($data['items'] as $it) {
                $tiket = Tiket::findOrFail($it['tiket_id']);
                
                DetailOrder::create([
                    'order_id' => $order->id,
                    'tiket_id' => $tiket->id,
                    'jumlah' => $it['jumlah'],
                    'subtotal_harga' => $tiket->harga * $it['jumlah'],
                ]);

                // Kurangi stok
                $tiket->stok = max(0, $tiket->stok - $it['jumlah']);
                $tiket->save();
            }

            return $order;
        });

        return response()->json([
            'ok' => true, 
            'order_id' => $order->id,
            'redirect' => route('orders.index')
        ]);

    } catch (Exception $e) {
        return response()->json([
            'ok' => false, 
            'message' => $e->getMessage()
        ], 422);
    }
}
```

**Alur Logika Lengkap:**

```
User klik Checkout (AJAX)
        ↓
Controller terima items: [
    {tiket_id: 1, jumlah: 2},
    {tiket_id: 2, jumlah: 1}
]
        ↓
===== TRANSACTION (Atomicity) =====
        ↓
STEP 1: Validasi & Lock Tiket
  - Tiket::lockForUpdate() → Lock row tiket di DB
  - Cek: stok >= jumlah?
  - Kalau tidak cukup → THROW ERROR & ROLLBACK
        ↓
STEP 2: Hitung Total Harga
  - total = (tiket1.harga × qty1) + (tiket2.harga × qty2)
        ↓
STEP 3: Create Order
  - Order::create() → INSERT ke tabel orders
  - order_id, user_id, event_id, total_harga
        ↓
STEP 4: Create Detail Orders & Reduce Stock
  - LOOP setiap item:
    - DetailOrder::create() → INSERT ke detail_orders
    - Tiket->stok -= qty → UPDATE stok tiket
        ↓
Semua berhasil? → COMMIT transaction
        ↓
Response JSON: {ok: true, redirect: /orders}
        ↓
===== END TRANSACTION =====
        ↓
Browser redirect ke /orders
```

---

### C. MODEL (Database Interaction & Relationships)

#### Model: Event
```php
class Event extends Model
{
    protected $fillable = [
        'nama', 'deskripsi', 'tanggal_mulai', 
        'tanggal_selesai', 'kategori_id', 'banner'
    ];

    // Relationship: Event punya banyak Tiket
    public function tikets()
    {
        return $this->hasMany(Tiket::class);
    }

    // Relationship: Event punya satu Kategori
    public function kategori()
    {
        return $this->belongsTo(Kategori::class);
    }

    // Relationship: Event punya banyak Order
    public function orders()
    {
        return $this->hasMany(Order::class);
    }
}
```

**Penjelasan Relationship:**
```
1 Event ──→ Many Tikets
         ←──
        (Event memiliki banyak tiket)

1 Kategori ──→ Many Events
            ←──
           (Kategori punya banyak event)

1 Event ──→ Many Orders
        ←──
       (Event memiliki banyak order)
```

#### Model: Order & DetailOrder
```php
class Order extends Model
{
    protected $fillable = [
        'user_id', 'event_id', 'order_date', 'total_harga'
    ];

    public function event()
    {
        return $this->belongsTo(Event::class);
    }

    public function user()
    {
        return $this->belongsTo(User::class);
    }

    // Order punya banyak DetailOrder (item tiket)
    public function detailOrders()
    {
        return $this->hasMany(DetailOrder::class);
    }
}

class DetailOrder extends Model
{
    protected $fillable = [
        'order_id', 'tiket_id', 'jumlah', 'subtotal_harga'
    ];

    public function order()
    {
        return $this->belongsTo(Order::class);
    }

    public function tiket()
    {
        return $this->belongsTo(Tiket::class);
    }
}
```

**Mengapa DetailOrder Terpisah?**
- Order bisa memiliki banyak tiket dengan tipe berbeda
- Contoh: 1 Order = 2 tiket VIP + 3 tiket Regular
- DetailOrder menyimpan detail per tiket dalam 1 order
- Lebih flexible & mudah di-query

---

## 4. PENJELASAN ALUR PEMBELIAN TIKET (Complete Flow)

### A. User View Event
```
1. User buka /events/{event_id}
   ↓
2. Route trigger: UserEventController@show($event)
   ↓
3. Controller logic:
   - $event->load('tikets', 'kategori')
   - Load semua tiket + kategori terkait
   ↓
4. View: resources/views/events/show.blade.php
   - Tampilkan detail event
   - Tampilkan semua tiket dengan qty input
   - Hitung realtime: total harga + qty
```

### B. User Pilih Tiket & Checkout
```
Frontend (Blade Template):
- Qty input untuk tiket VIP: <input type="number" id="qty-1">
- Qty input untuk tiket Regular: <input type="number" id="qty-2">
- Real-time calculation: updateSummary()
- Button "Checkout" → openCheckout() modal
- Modal konfirmasi → confirmCheckout()

JavaScript:
1. updateSummary()
   - Loop semua tiket
   - Baca qty input
   - Hitung total_qty & total_price
   - Disable checkout jika qty = 0

2. confirmCheckout() 
   - Gather items: [{tiket_id: 1, jumlah: 2}, ...]
   - POST ke /orders (AJAX) dengan JSON
   - Tunggu response dari server

Server (OrderController@store):
- Validasi input
- Lock tiket di database
- Cek stok
- Hitung total
- Create Order + DetailOrder
- Reduce stok tiket
- Response JSON: {ok: true, redirect: /orders}

3. JavaScript dapat response
   - redirect ke /orders (success page)
   - User lihat order yang baru dibuat
```

---

## 5. PENJELASAN ALUR ADMIN (Kelola Event)

### Flow: Admin Tambah Event Baru
```
1. Admin buka: /admin
   ↓
2. Sidebar: klik "Event"
   Route: admin.events.index
   ↓
3. Controller: AdminEventController@index()
   - Event::paginate()
   - return view dengan daftar event
   ↓
4. View: admin/event/index.blade.php
   - Tampilkan tabel event
   - Button "Tambah Event"
   ↓
5. Admin klik "Tambah Event"
   Route: admin.events.create
   ↓
6. Controller: AdminEventController@create()
   - return view form kosong
   ↓
7. View: admin/event/create.blade.php
   - Form input: nama, deskripsi, kategori, banner
   - Button Submit
   ↓
8. Admin isi form & submit
   Route: POST /admin/events
   ↓
9. Controller: AdminEventController@store()
   - Validasi input
   - Upload banner (jika ada)
   - Event::create($validated)
   - return redirect dengan success
   ↓
10. Kembali ke /admin/events
    - Event baru muncul di daftar
    - Success message ditampilkan
```

### Flow: Admin Kelola Tiket untuk Event
```
1. Admin di daftar event
   ↓
2. Klik "Edit Event" atau "Lihat Tiket"
   Route: admin.events.edit OR admin.tickets.index
   ↓
3. View detail event + daftar tiket
   ↓
4. Admin bisa:
   a. Tambah tiket baru:
      - Tipe (VIP, Regular, dll)
      - Harga
      - Stok
      - POST /admin/tickets
   
   b. Edit tiket:
      - Update harga/stok
      - PUT /admin/tickets/{id}
   
   c. Hapus tiket:
      - DELETE /admin/tickets/{id}
```

---

## 6. REASONING: ALASAN PENGGUNAAN POLA KODE TERTENTU

### A. Mengapa MVC Architecture?

**Separation of Concerns:**
```
Model   → Hanya handle database (create, read, update, delete)
View    → Hanya display data (tidak boleh ada logic kompleks)
Control → Handle request, validasi, orchestrate Model & View
```

**Keuntungan:**
- Mudah di-maintain (setiap bagian punya tanggung jawab jelas)
- Mudah di-test (bisa test Model, Controller, View terpisah)
- Scalable (bisa add fitur tanpa merusak yang lain)
- Reusable (Model bisa dipakai di Controller berbeda)

### B. Mengapa Relationship Eloquent?

```php
// Tanpa Relationship (BAD):
$event = Event::find(1);
$kategori = Kategori::find($event->kategori_id);
$tikets = Tiket::where('event_id', 1)->get();

// Dengan Relationship (GOOD):
$event = Event::with('kategori', 'tikets')->find(1);
$kategori = $event->kategori;
$tikets = $event->tikets;
```

**Keuntungan:**
- Clean & readable code
- Lazy loading vs eager loading (prevent N+1 problem)
- Natural object-oriented approach
- Less SQL queries

### C. Mengapa DB::transaction() untuk Checkout?

```php
DB::transaction(function () {
    // Validasi stok
    // Create order
    // Create detail order
    // Reduce stok
    // Jika error → ROLLBACK semua
    // Jika success → COMMIT semua
});
```

**Masalah tanpa transaction:**
```
Race Condition:
1. User A beli 10 tiket (stok: 10)
2. User B beli 8 tiket (stok: 10)
3. Keduanya lulus cek stok
4. Keduanya kurangi stok
5. Hasil: stok jadi -8 (INVALID!)

Dengan transaction:
1. User A lock stok, cek, kurangi, commit
2. User B tunggu lock release, cek, kurangi, commit
3. Stok selalu valid
```

**Keuntungan:**
- **Atomicity** - Semua operasi sukses atau semua gagal
- **Consistency** - Stok tidak boleh negatif
- **Isolation** - User A & B tidak interfere
- **Durability** - Jika crash, data tetap konsisten

### D. Mengapa Soft Lock (lockForUpdate)?

```php
$tiket = Tiket::lockForUpdate()->find($id);
// Database lock row ini hingga transaction commit
// User lain tidak bisa baca/write sampai lock release
```

**Alasan:**
- Prevent double-booking
- Ensure data consistency dalam race condition
- Database level protection (lebih aman dari application level)

### E. Mengapa Validasi di Frontend DAN Backend?

**Frontend (JavaScript):**
```javascript
- Validasi qty > 0
- Validasi qty <= stok
- Real-time feedback ke user
- Prevent POST request yang invalid
```

**Backend (Controller):**
```php
- Validasi ulang: items required, exists di DB
- Validasi stok ulang (bisa berubah saat transit)
- Validasi user authenticated
- Security: jangan trust client input
```

**Keuntungan:**
- **UX** - Frontend validasi untuk user feedback cepat
- **Security** - Backend validasi untuk mencegah hacker
- **Defense in depth** - Berlapis proteksi

### F. Mengapa Response JSON (AJAX)?

```javascript
// AJAX POST (Preferred):
fetch('/orders', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({...})
})
// Response: {ok: true, redirect: '/orders'}
// JavaScript redirect: window.location.href = data.redirect
// User experience: smooth, no page flash
```

**vs Tradisional Form Submit:**
```html
<!-- Traditional (Not preferred): -->
<form method="POST" action="/orders">
    <!-- Submit mengakibatkan page reload → blink -->
    <!-- Bad UX: flash, loading terasa lambat -->
</form>
```

**Keuntungan AJAX:**
- Smooth user experience (no page reload)
- Better error handling (bisa show modal error)
- Loading state feedback ("Memproses...")
- Partial page update possible

---

## 7. DEMO SCRIPT (Untuk Presentasi)

### Opening (1-2 menit)
```
"Aplikasi ini adalah Ticketing System yang memungkinkan 
user membeli tiket event online dan admin mengelola event.

Mari saya tunjukkan alurnya:"
```

### Demo 1: Admin Dashboard (2 menit)
```
1. Login sebagai admin
2. Buka dashboard → tunjukkan 3 stat (Event, Kategori, Order)
3. Navigasi ke Event management
4. Tampilkan daftar event yang sudah ada
5. Klik "Edit" event → tampilkan form detail
```

### Demo 2: Buat Event Baru (3 menit)
```
1. Klik "Tambah Event"
2. Fill form:
   - Nama: "Concert Night 2026"
   - Kategori: "Musik"
   - Deskripsi: "..."
   - Tanggal: Jan 30 - Jan 31
   - Banner: upload foto
3. Submit
4. Kembali ke list → event baru muncul
```

### Demo 3: Kelola Tiket (2 menit)
```
1. Klik "Edit Event" atau buka detail event
2. Tampilkan tiket yang ada:
   - VIP: Harga 500k, Stok 50
   - Regular: Harga 250k, Stok 200
3. Bisa edit harga/stok, hapus, atau tambah tipe baru
```

### Demo 4: User Beli Tiket (3 menit)
```
1. Logout dari admin
2. Buka homepage (user view)
3. Klik salah satu event
4. Tampilkan detail event + daftar tiket
5. Pilih qty tiket: 2 VIP + 3 Regular
6. Real-time calculation: total 1.75juta
7. Klik "Checkout"
8. Modal konfirmasi muncul
9. Klik "Konfirmasi"
10. "Memproses..." → berhasil
11. Redirect ke /orders → order baru muncul
```

### Demo 5: Validasi Stok (1 menit)
```
1. Kembali ke event yang sama
2. Tiket VIP stok berkurang 2 (dari 50 → 48)
3. Coba order lebih dari stok yang tersisa
4. Error: "Stok tidak cukup"
```

---

## 8. PENJELASAN TEKNIS (Untuk Q&A)

### Q: Bagaimana mencegah overselling (stok negatif)?
**A:**
```
1. Database LOCK: Tiket::lockForUpdate() 
   → Lock row di database, user lain menunggu

2. Transaction: DB::transaction()
   → Semua operasi atomik, rollback jika error

3. Validation: Check stok sebelum reduce
   → if (stok < qty) throw error

Contoh skenario:
- Stok VIP: 2
- User A & B checkout bersamaan
- User A lock, validasi lalu kurangi → stok 1
- User B lock (tunggu), validasi → stok cukup, kurangi → stok 0
- Result: Valid, tidak ada overselling
```

### Q: Mengapa harus validate di backend jika sudah di frontend?
**A:**
```
Frontend validation:
- Tujuan: UX (feedback cepat ke user)
- Bukan security (user bisa bypass dengan devtools)

Backend validation:
- Tujuan: Security (server-side enforcement)
- User tidak bisa bypass dengan POST langsung ke server

Analogi: Gerbang pabrik punya 2 penjaga
- Penjaga 1 (Frontend): Tanya polite, "stok berapa?"
- Penjaga 2 (Backend): Periksa ketat, "bukti valid?"
- Jika hanya 1 penjaga, orang nakal bisa lewat
```

### Q: Apa bedanya DetailOrder dan Order?
**A:**
```
Order: Header/Master
├─ order_id: 123
├─ user_id: 5
├─ event_id: 10
├─ total_harga: 1.75juta

DetailOrder: Line Item (bisa multiple)
├─ order_id: 123
├─ tiket_id: 1 (VIP)
├─ jumlah: 2
├─ subtotal: 1juta
│
└─ order_id: 123
   ├─ tiket_id: 2 (Regular)
   ├─ jumlah: 3
   └─ subtotal: 750k

Analogi: Receipt di toko
- Order = Struk (total, tanggal, pelanggan)
- DetailOrder = Setiap item di struk (barang A qty 2, barang B qty 3)
```

### Q: Bagaimana jika server crash saat transaction?
**A:**
```
ACID Properties melindungi:

1. Atomicity: Semua berhasil atau semua gagal
   - Jika crash di tengah → Rollback otomatis

2. Consistency: Stok selalu valid
   - Tidak bisa jadi -5 (stok negative)

3. Isolation: Transaction terisolasi
   - User lain tidak lihat data yang belum commit

4. Durability: Jika commit berhasil, aman
   - Walaupun crash setelah, data sudah di disk

Contoh:
- User checkout, lock stok, mulai kurangi
- Server crash saat save detail order
- Database auto-rollback: stok kembali normal
- Order tidak terbuat (konsisten)
```

---

## 9. KEY TAKEAWAY POINTS

Untuk disebutkan di akhir presentasi:

1. **Architecture MVC**
   - Separation of concerns yang jelas
   - Mudah maintain & scale

2. **Relationship Eloquent**
   - Natural object-oriented
   - Prevent N+1 query problem

3. **Database Transaction**
   - Ensure data consistency
   - Prevent race condition & overselling

4. **Validation Berlapis**
   - Frontend: UX feedback
   - Backend: Security enforcement

5. **Soft Lock (lockForUpdate)**
   - Prevent double-booking
   - Database-level protection

6. **AJAX + JSON**
   - Better user experience
   - Smooth interaction

---

## 10. RESOURCES UNTUK REFERENSI

- **Route Definition**: `routes/web.php`
- **Admin Controllers**: `app/Http/Controllers/Admin/`
- **User Controllers**: `app/Http/Controllers/User/`
- **Models**: `app/Models/`
- **Views**: `resources/views/`
- **Database Schema**: `database/migrations/`

---

**Dibuat untuk: Presentasi Ticketing System**
**Tanggal: 16 Januari 2026**
