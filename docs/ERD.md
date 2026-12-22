# ERD - Mutastok v0.2

## 1. Batas Database

Versi lokal memakai data outlet per SQLite. Versi antarmuka saat ini menggunakan penyimpanan browser sebagai prototipe:

- `mutastok_ingredients` menyimpan bahan, stok, satuan dasar, konversi, dan mutasi terakhir.
- `mutastok_units` menyimpan satuan global.
- `mutastok_stock_logs` menyimpan log penyesuaian stok.

Pada implementasi desktop, SQLite outlet harus menjadi sumber kebenaran utama. Data pusat tetap terpisah untuk lisensi, outlet, pengguna pusat, dan perangkat.

## 2. ERD SQLite Outlet

```mermaid
erDiagram
    OUTLET ||--o{ USER : employs
    OUTLET ||--o{ CASHIER_SESSION : opens
    OUTLET ||--o{ SALE : records
    OUTLET ||--o{ SUPPLIER : has
    OUTLET ||--o{ PURCHASE : receives
    OUTLET ||--o{ INGREDIENT : stores

    USER ||--o{ CASHIER_SESSION : operates
    USER ||--o{ SALE : creates
    USER ||--o{ PURCHASE : creates
    USER ||--o{ INVENTORY_MUTATION : authorizes

    UNIT ||--o{ UNIT_CONVERSION : defines
    INGREDIENT ||--o{ INGREDIENT_UNIT : has
    UNIT ||--o{ INGREDIENT_UNIT : is_used_by

    INGREDIENT ||--o{ INVENTORY_BALANCE : balances
    INGREDIENT ||--o{ INVENTORY_MUTATION : changes
    INGREDIENT ||--o{ STOCK_ADJUSTMENT : adjusts
    INGREDIENT ||--o{ PRODUCT_RECIPE : used_by

    CATEGORY ||--o{ PRODUCT : contains
    PRODUCT ||--o{ PRODUCT_VARIANT : has
    PRODUCT_VARIANT ||--o{ PRODUCT_RECIPE : consists

    SUPPLIER ||--o{ PURCHASE : supplies
    PURCHASE ||--o{ PURCHASE_ITEM : contains
    PURCHASE ||--o{ PURCHASE_ADJUSTMENT : includes
    INGREDIENT ||--o{ PURCHASE_ITEM : purchased
    UNIT ||--o{ PURCHASE_ITEM : purchased_in

    SALE ||--o{ SALE_ITEM : contains
    SALE ||--o{ PAYMENT : has
    SALE ||--o{ INVENTORY_MUTATION : reverses
    SALE ||--o{ REFUND : has
    PRODUCT_VARIANT ||--o{ SALE_ITEM : sold_as

    UNIT {
        text id PK
        text code UK
        text name
        text dimension
        datetime created_at
    }

    INGREDIENT {
        text id PK
        text sku
        text name
        text base_unit_id FK
        decimal minimum_stock
        text status
        text mutation_snapshot
        datetime created_at
        datetime updated_at
    }

    INGREDIENT_UNIT {
        text id PK
        text ingredient_id FK
        text unit_id FK
        decimal to_base_factor
        boolean is_active
        datetime created_at
        datetime updated_at
    }

    UNIT_CONVERSION {
        text id PK
        text ingredient_id FK
        text unit_id FK
        text base_unit_id FK
        decimal to_base_factor
        datetime updated_at
    }

    INVENTORY_BALANCE {
        text ingredient_id PK_FK
        decimal quantity_base
        datetime updated_at
    }

    SUPPLIER {
        text id PK
        text outlet_id FK
        text name
        text phone
        text address
        text status
    }

    PURCHASE {
        text id PK
        text outlet_id FK
        text supplier_id FK
        text created_by FK
        text purchase_number
        text invoice_number
        date purchase_date
        integer subtotal
        integer line_discount
        integer global_discount
        integer adjustment_before_tax
        integer ppn_rate_basis_points
        integer ppn_amount
        integer adjustment_after_tax
        integer grand_total
        text notes
        text status
        datetime created_at
    }

    PURCHASE_ITEM {
        text id PK
        text purchase_id FK
        text ingredient_id FK
        text purchase_unit_id FK
        decimal quantity
        decimal conversion_factor
        decimal quantity_base
        integer unit_price
        text discount_type
        decimal discount_value
        integer discount_amount
        integer line_total
    }

    PURCHASE_ADJUSTMENT {
        text id PK
        text purchase_id FK
        text name
        text type
        text timing
        text value_type
        decimal value
        integer amount
    }

    INVENTORY_MUTATION {
        text id PK
        text ingredient_id FK
        text unit_id FK
        text authorized_by FK
        text reference_type
        text reference_id
        text mutation_type
        decimal quantity_change_base
        text reason
        datetime created_at
    }

    STOCK_ADJUSTMENT {
        text id PK
        text ingredient_id FK
        text user_id FK
        text reason
        text mode
        decimal balance_before_base
        decimal target_quantity_base
        decimal balance_after_base
        datetime adjusted_at
    }

    CATEGORY {
        text id PK
        text name
        text status
    }

    PRODUCT {
        text id PK
        text category_id FK
        text sku
        text name
        text status
        datetime created_at
    }

    PRODUCT_VARIANT {
        text id PK
        text product_id FK
        text name
        text barcode
        integer price
        text status
    }

    PRODUCT_RECIPE {
        text id PK
        text product_variant_id FK
        text ingredient_id FK
        text unit_id FK
        decimal quantity
        datetime created_at
    }

    SALE {
        text id PK
        text outlet_id FK
        text session_id FK
        text cashier_id FK
        text sale_number
        integer subtotal
        integer discount
        integer tax
        integer total
        text status
        datetime sold_at
    }

    SALE_ITEM {
        text id PK
        text sale_id FK
        text product_variant_id FK
        text name_snapshot
        decimal quantity
        integer unit_price
        integer line_total
    }

    PAYMENT {
        text id PK
        text sale_id FK
        text method
        integer amount
        text reference
        datetime paid_at
    }

    REFUND {
        text id PK
        text sale_id FK
        text authorized_by FK
        text reason
        integer amount
        text status
        datetime refunded_at
    }
```

## 3. Aturan Konsistensi

### Satuan dasar

Setiap bahan memiliki satu satuan dasar. Semua stok dihitung dan disimpan dalam satuan dasar.

```text
stok_masuk_dasar = jumlah_dibeli * faktor_ke_satuan_dasar
```

Contoh:

```text
Teh:
1 sachet = 0.005 kg
1 pack = 0.05 kg

2 pack = 0.10 kg
15 gram = 0.015 kg
```

Faktor konversi disimpan per bahan dan dapat diedit. Penghapusan konversi diperbolehkan untuk satuan yang tidak lagi digunakan.

### Pembelian multi-bahan

Satu pembelian dapat berisi beberapa bahan, serta setiap bahan dapat memilih bahan lama atau membuat bahan baru.

Urutan ringkasan:

```text
Subtotal
- diskon per bahan
- diskon pembelian
+ potongan/tambahan sebelum PPN
= dasar PPN
+ PPN (persentase)
+/- potongan/tambahan sesudah PPN
= grand total
```

PPN memakai persentase yang dapat dikonfigurasi. Nilai PPN adalah hasil perhitungan, bukan input nominal manual.

### Penyesuaian stok

UI penyesuaian menerima satu atau beberapa baris satuan sebagai **stok tujuan**. Sistem membandingkan stok tujuan dengan saldo sebelum:

```text
selisih = stok_tujuan_dasar - stok_sekarang_dasar

selisih > 0 => mutasi penambahan
selisih < 0 => mutasi pengurangan
```

Setiap penyesuaian wajib menyimpan alasan, total perubahan, saldo sebelum, saldo sesudah, dan detail setiap satuan.

### Pembelian barang

```text
BEGIN
1. Validasi pembelian, supplier, dan seluruh item.
2. Validasi satuan dan faktor konversi.
3. Hitung PPN dan seluruh adjustment.
4. Simpan PURCHASE dan PURCHASE_ITEM.
5. Tambahkan quantity_base ke INVENTORY_BALANCE.
6. Simpan INVENTORY_MUTATION bertipe PURCHASE.
COMMIT
```

## 4. Indeks Minimum

```sql
CREATE INDEX idx_ingredient_name ON ingredient(name);
CREATE INDEX idx_ingredient_unit ON ingredient_unit(ingredient_id, unit_id);
CREATE INDEX idx_purchase_supplier ON purchase(supplier_id);
CREATE INDEX idx_purchase_date ON purchase(purchase_date);
CREATE INDEX idx_purchase_item_purchase ON purchase_item(purchase_id);
CREATE INDEX idx_mutation_ingredient ON inventory_mutation(ingredient_id);
CREATE INDEX idx_mutation_created ON inventory_mutation(created_at);
CREATE INDEX idx_mutation_reference ON inventory_mutation(reference_type, reference_id);
CREATE INDEX idx_stock_adjustment_ingredient ON stock_adjustment(ingredient_id);
CREATE INDEX idx_stock_adjustment_date ON stock_adjustment(adjusted_at);
CREATE INDEX idx_balance_ingredient ON inventory_balance(ingredient_id);
CREATE INDEX idx_recipe_variant ON product_recipe(product_variant_id);
```
