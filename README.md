# SITTA - Sistem Informasi Tiras dan Transaksi Bahan Ajar

## Universitas Terbuka (Vue.js Version)

Aplikasi web untuk pemesanan dan tracking bahan ajar di Universitas Terbuka yang digunakan oleh UPBJJ-UT.

---

## 📋 Deskripsi Proyek

Proyek ini adalah implementasi Tugas Praktik 1 mata kuliah **STSI4209 - Pemrograman Internet** menggunakan **Vue.js 3** untuk pengembangan front-end dengan fokus pada reactive data binding dan component-based architecture.

---

## 🎯 Tujuan Pembelajaran

Mahasiswa mampu mengimplementasikan:

1. Struktur HTML yang semantik dan valid
2. Styling dengan CSS (external stylesheet)
3. **Vue.js 3** untuk reactive UI, data binding, event handling, dan DOM manipulation

---

## 🗂️ Struktur Folder

```
SITTA/
│
├── index.html (redirect ke login.html)
├── login.html (Vue.js App)
├── dashboard.html (Vue.js App)
├── tracking.html (Vue.js App)
├── stok.html (Vue.js App)
│
├── css/
│   └── style.css
│
├── js/
│   └── data.js
│
└── README.md
```

---

## ✨ Fitur Aplikasi

### 1. **Halaman Login** (`login.html`)

- Form login dengan Vue.js reactive forms (v-model)
- Modal untuk "Lupa Password" (v-show directive)
- Modal untuk "Daftar Akun Baru"
- Validasi form dengan Vue methods
- Event handling dengan @submit.prevent dan @click.prevent

**Kredensial Login untuk Testing:**

- Email: `admin@ut.ac.id` | Password: `admin123`
- Email: `rina@ut.ac.id` | Password: `rina123`
- Email: `agus@ut.ac.id` | Password: `agus123`
- Email: `siti@ut.ac.id` | Password: `siti123`
- Email: `doni@ut.ac.id` | Password: `doni123`

### 2. **Dashboard Menu** (`dashboard.html`)

- **Greeting dinamis** dengan Vue computed properties
- Real-time clock dengan Vue lifecycle hooks (mounted, setInterval)
- Reactive statistics cards
- Dynamic table rendering dengan v-for
- Conditional rendering dengan v-if
- User info dari sessionStorage

### 3. **Tracking Pengiriman** (`tracking.html`)

- Two-way data binding dengan v-model
- Conditional rendering dengan v-show
- Dynamic progress bar dengan :style binding
- Timeline rendering dengan v-for
- Method untuk format tanggal dan currency

**Nomor DO untuk Testing:**

- `2023001234` - Dalam Perjalanan
- `2023005678` - Dikirim (Selesai)

### 4. **Informasi Stok Bahan Ajar** (`stok.html`)

- CRUD operations dengan Vue reactive data
- Real-time search & filter
- Modal form dengan v-show directive
- Dynamic table dengan v-for
- Computed properties untuk summary
- Array manipulation (push, splice, find, filter)

---

## 🛠️ Teknologi yang Digunakan

### HTML5

- Semantic HTML elements
- Vue template syntax (directives)
- Data attributes untuk Vue binding

### CSS3

- External CSS styling
- CSS Grid dan Flexbox
- Transitions dan animations
- Responsive design

### Vue.js 3 (CDN)

```html
<script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
```

**Vue Features yang Diimplementasikan:**

- ✅ **Reactive Data** - data() method
- ✅ **Two-way Binding** - v-model directive
- ✅ **Event Handling** - @click, @submit, @input
- ✅ **Conditional Rendering** - v-if, v-show
- ✅ **List Rendering** - v-for dengan :key
- ✅ **Computed Properties** - untuk derived state
- ✅ **Methods** - untuk logic dan actions
- ✅ **Lifecycle Hooks** - mounted()
- ✅ **Dynamic Styling** - :class, :style binding
- ✅ **Event Modifiers** - .prevent, .self

---

## 💡 Implementasi Vue.js

### 1. **Reactive Data Binding**

```javascript
data() {
    return {
        loginForm: {
            email: '',
            password: ''
        },
        modals: {
            lupaPassword: false,
            daftar: false
        }
    }
}
```

### 2. **Two-Way Data Binding (v-model)**

```html
<input type="email" v-model="loginForm.email" required />
```

### 3. **Event Handling**

```html
<form @submit.prevent="handleLogin">
  <button @click.prevent="showModal('daftar')"></button>
</form>
```

### 4. **Conditional Rendering**

```html
<div v-show="showResult" class="tracking-result">
  <tr v-if="filteredData.length === 0"></tr>
</div>
```

### 5. **List Rendering**

```html
<tr v-for="(item, index) in filteredData" :key="index">
  <td>{{ item.kodeBarang }}</td>
  <td>{{ item.namaBarang }}</td>
</tr>
```

### 6. **Computed Properties**

```javascript
computed: {
    modalTitle() {
        return this.modalMode === 'add' ? 'Tambah' : 'Edit';
    },
    totalStok() {
        return this.filteredData.reduce((sum, item) => sum + item.stok, 0);
    }
}
```

### 7. **Methods**

```javascript
methods: {
    handleLogin() {
        // Login logic
    },
    formatRupiah(number) {
        // Format currency
    },
    applyFilter() {
        // Filter data
    }
}
```

### 8. **Lifecycle Hooks**

```javascript
mounted() {
    this.updateDateTime();
    setInterval(() => {
        this.updateDateTime();
    }, 60000);
}
```

---

## 🎨 Perbedaan dengan Vanilla JavaScript

### **Vanilla JS:**

```javascript
// Manual DOM manipulation
document.getElementById("email").value = "";
document.querySelector(".modal").style.display = "block";

// Manual event listener
document.getElementById("form").addEventListener("submit", function (e) {
  e.preventDefault();
  // handle submit
});

// Manual data update
let items = [];
items.push(newItem);
renderTable(items); // manual re-render
```

### **Vue.js:**

```javascript
// Reactive data binding
this.email = '';
this.showModal = true;

// Declarative event handling
<form @submit.prevent="handleSubmit">

// Reactive updates
this.items.push(newItem); // auto re-render
```

**Keuntungan Vue.js:**

- ✅ Less boilerplate code
- ✅ Reactive & automatic UI updates
- ✅ Declarative programming
- ✅ Better code organization
- ✅ Easier state management

---

## 📝 Cara Penggunaan

### Setup Awal

1. Extract semua file ke folder proyek
2. Pastikan struktur folder sesuai
3. Buka `login.html` di browser modern (Chrome/Firefox/Edge)
4. **Tidak perlu npm install** karena Vue.js dimuat via CDN

### Flow Aplikasi

1. **Login** → Input kredensial valid
2. **Dashboard** → Lihat statistik dan greeting dinamis
3. **Stok Bahan Ajar** → CRUD operations dengan real-time update
4. **Tracking** → Cari nomor DO dan lihat timeline
5. **Logout** → Kembali ke login

---

## ✅ Checklist Kriteria Penilaian

### 1. Struktur HTML Semantik (15 Poin) ✅

- ✅ Semantic HTML5 tags
- ✅ Valid structure dengan Vue directives
- ✅ Complete document structure
- ✅ Accessibility

### 2. Desain CSS (15 Poin) ✅

- ✅ External CSS file
- ✅ Modern gradient design
- ✅ Responsive layout
- ✅ Animations & transitions
- ✅ Dynamic styling dengan Vue

### 3. Vue.js DOM Manipulation (25 Poin) ✅

- ✅ Reactive data binding (v-model)
- ✅ Event handling (@click, @submit)
- ✅ Conditional rendering (v-if, v-show)
- ✅ List rendering (v-for)
- ✅ Computed properties
- ✅ Methods untuk logic
- ✅ Lifecycle hooks
- ✅ CRUD operations

### 4. Validasi Form & Alert (15 Poin) ✅

- ✅ Email format validation
- ✅ Password validation
- ✅ Empty field validation
- ✅ Alert messages
- ✅ Error handling dengan Vue methods

### 5. Modularitas File (5 Poin) ✅

- ✅ Separated HTML, CSS, JS
- ✅ Clean file structure
- ✅ Organized code
- ✅ Vue CDN integration

### 6. Kreativitas (10 Poin) ✅

- ✅ Vue.js framework implementation
- ✅ Reactive UI updates
- ✅ Modern component structure
- ✅ Progress bar & timeline
- ✅ Real-time search & filter
- ✅ Dynamic greeting

### 7. Video Penjelasan (15 Poin) 📹

- Jelaskan Vue.js implementation
- Demo reactive features
- Explain data flow
- Show CRUD operations

---

## 🎯 Vue.js Specific Features

### **Reactive Data Flow:**

```
User Input → v-model → Vue Data → Auto Update UI
```

### **Event Flow:**

```
User Click → @click → Vue Method → Data Change → UI Update
```

### **Computed Properties:**

```
Dependent Data → Computed → Cached Result → UI
```

### **List Rendering:**

```
Array Data → v-for → Generate Elements → Render UI
```

---

## 🔍 Vue.js Best Practices Implemented

1. ✅ **Reactive Data** - All data in data() method
2. ✅ **Computed Properties** - For derived state
3. ✅ **Methods** - For actions and logic
4. ✅ **v-model** - Two-way binding for forms
5. ✅ **Event Modifiers** - .prevent untuk prevent default
6. ✅ **Conditional Rendering** - v-if vs v-show
7. ✅ **List Keys** - :key untuk v-for
8. ✅ **Lifecycle Hooks** - mounted() untuk initialization

---

## 📚 Vue.js Learning Points

### **Directives:**

- `v-model` - Two-way data binding
- `v-show` - Toggle visibility (CSS display)
- `v-if` - Conditional rendering (DOM)
- `v-for` - List rendering
- `@click` - Click event (shorthand for v-on:click)
- `@submit` - Submit event
- `.prevent` - preventDefault()
- `.self` - Self target only
- `:class` - Dynamic class binding
- `:style` - Dynamic style binding

### **Options API:**

- `data()` - Reactive state
- `computed` - Computed properties
- `methods` - Instance methods
- `mounted()` - Lifecycle hook

---

## 🚀 Advantages Over Vanilla JS

| Feature          | Vanilla JS       | Vue.js           |
| ---------------- | ---------------- | ---------------- |
| DOM Updates      | Manual           | Automatic        |
| Data Binding     | One-way          | Two-way          |
| Event Handling   | addEventListener | @event directive |
| State Management | Manual tracking  | Reactive         |
| Code Length      | Longer           | Shorter          |
| Maintainability  | Lower            | Higher           |

---

## 💻 Browser Support

- Chrome (recommended)
- Firefox
- Edge
- Safari
- **Vue.js 3 via CDN** - No build step required

---

## 📞 Contact & Support

Jika ada pertanyaan tentang implementasi Vue.js:

- Mata Kuliah: STSI4209 - Pemrograman Internet
- Framework: Vue.js 3 (Options API)
- Universitas Terbuka

---

## 📄 License

Proyek ini dibuat untuk keperluan akademik Tugas Praktik 1 - STSI4209.

---

**© 2024 SITTA - Universitas Terbuka. Vue.js Implementation.**
