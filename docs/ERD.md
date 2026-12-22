# ERD - Mutastok v0.1

## 1. Batas Database

Versi 0.1 memakai dua database terpisah:

1. **SQLite outlet** untuk POS, resep, stok, transaksi, dan mutasi.
2. **Database pusat** untuk akun pemilik, lisensi, outlet, perangkat, dan update.

Database pusat tidak menyimpan saldo stok operasional outlet secara utama pada v0.1.

## 2. ERD SQLite Outlet

```mermaid
erDiagram
    OUTLET ||--o{ USER : employs
    OUTLET ||--o{ CASHIER_SESSION : opens
    OUTLET ||--o{ SALE : records

    USER ||--o{ CASHIER_SESSION : operates
    USER ||--o{ SALE : creates
    USER ||--o{ INVENTORY_MUTATION : authorizes
    USER ||--o{ INVENTORY_ADJUSTMENT : creates

    CATEGORY ||--o{ PRODUCT : contains
    PRODUCT ||--o{ PRODUCT_VARIANT : has
    PRODUCT ||--o{ PRODUCT_RECIPE : consists
    INGREDIENT ||--o{ PRODUCT_RECIPE : used_by
    INGREDIENT ||--o{ INVENTORY_BALANCE : balances
    UNIT ||--o{ INGREDIENT : measures
    UNIT ||--o{ PRODUCT_RECIPE : measures
    UNIT ||--o{ INVENTORY_MUTATION : measures

    SALE ||--o{ SALE_ITEM : contains
    SALE ||--o{ PAYMENT : has
    SALE ||--o{ INVENTORY_MUTATION : reverses
    SALE ||--o{ REFUND : has

    PRODUCT_VARIANT ||--o{ SALE_ITEM : sold_as
    INGREDIENT ||--o{ INVENTORY_MUTATION : changes
    INGREDIENT ||--o{ INVENTORY_ADJUSTMENT : adjusts

    OUTLET {
        text id PK
        text name
        text address
        text currency
        text timezone
        text status
        datetime created_at
    }

    USER {
        text id PK
        text outlet_id FK
        text name
        text email
        text password_hash
        text role
        text status
        datetime created_at
    }

    CATEGORY {
        text id PK
        text name
        text status
    }

    UNIT {
        text id PK
        text code
        text name
        text base_unit_code
        decimal to_base_factor
        text dimension
    }

    INGREDIENT {
        text id PK
        text sku
        text name
        text unit_id FK
        decimal minimum_stock
        text status
        datetime created_at
    }

    INVENTORY_BALANCE {
        text ingredient_id PK_FK
        decimal quantity
        text unit_id FK
        datetime updated_at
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

    CASHIER_SESSION {
        text id PK
        text outlet_id FK
        text user_id FK
        integer opening_cash
        integer closing_cash
        text status
        datetime opened_at
        datetime closed_at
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
        integer quantity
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

    INVENTORY_MUTATION {
        text id PK
        text ingredient_id FK
        text unit_id FK
        text authorized_by FK
        text reference_type
        text reference_id
        text mutation_type
        decimal quantity_change
        text reason
        datetime created_at
    }

    INVENTORY_ADJUSTMENT {
        text id PK
        text ingredient_id FK
        text unit_id FK
        text user_id FK
        decimal previous_quantity
        decimal new_quantity
        text reason
        datetime adjusted_at
    }
```

## 3. ERD Database Pusat

```mermaid
erDiagram
    OWNER ||--o{ ORGANIZATION_MEMBER : has
    OWNER ||--o{ LICENSE : owns
    OWNER ||--o{ OUTLET_LICENSE : registers

    LICENSE ||--o{ LICENSE_OUTLET : limits
    LICENSE ||--o{ DEVICE : activates
    OUTLET_LICENSE ||--o{ DEVICE : contains

    OWNER {
        text id PK
        text name
        text email
        text password_hash
        text status
        datetime created_at
    }

    ORGANIZATION_MEMBER {
        text id PK
        text owner_id FK
        text name
        text email
        text role
        text status
    }

    LICENSE {
        text id PK
        text owner_id FK
        text license_key_hash
        text plan
        integer max_outlets
        integer max_devices
        text status
        datetime valid_from
        datetime expires_at
        datetime created_at
    }

    OUTLET_LICENSE {
        text id PK
        text owner_id FK
        text license_id FK
        text outlet_code
        text name
        text status
        datetime created_at
    }

    LICENSE_OUTLET {
        text id PK
        text license_id FK
        text outlet_license_id FK
        datetime assigned_at
    }

    DEVICE {
        text id PK
        text license_id FK
        text outlet_license_id FK
        text device_fingerprint
        text name
        text status
        datetime activated_at
        datetime last_seen_at
    }

    UPDATE_RELEASE {
        text id PK
        text app_id
        text version
        text channel
        text download_url
        text checksum
        text signature
        text release_notes
        datetime published_at
    }

    LICENSE_EVENT {
        text id PK
        text license_id FK
        text device_id FK
        text event_type
        text result
        text ip_hash
        datetime created_at
    }
```

## 4. Aturan Konsistensi Utama

### Penjualan

```text
BEGIN
1. Validasi sale item dan status produk
2. Validasi resep setiap item
3. Konversi kuantitas resep ke satuan bahan
4. Periksa stok
5. Simpan SALE dan SALE_ITEM
6. Simpan PAYMENT
7. Buat INVENTORY_MUTATION bertipe SALE
8. Perbarui INVENTORY_BALANCE
COMMIT
```

Jangan menghitung ulang stok hanya dari laporan.

### Refund/void

```text
BEGIN
1. Validasi status sale
2. Buat REFUND
3. Buat INVENTORY_MUTATION bertipe SALE_REVERSAL
4. Perbarui INVENTORY_BALANCE
5. Ubah status sale
COMMIT
```

### Konversi satuan

```text
quantity_base =
    quantity_resep * ingredient.unit_factor
    / recipe.unit_factor
```

## 5. Indeks Minimum

SQLite outlet:

```sql
CREATE INDEX idx_sale_sold_at ON sale(sold_at);
CREATE INDEX idx_sale_status ON sale(status);
CREATE INDEX idx_sale_item_sale ON sale_item(sale_id);
CREATE INDEX idx_mutation_ingredient ON inventory_mutation(ingredient_id);
CREATE INDEX idx_mutation_created ON inventory_mutation(created_at);
CREATE INDEX idx_mutation_reference ON inventory_mutation(reference_type, reference_id);
CREATE INDEX idx_recipe_variant ON product_recipe(product_variant_id);
CREATE INDEX idx_balance_ingredient ON inventory_balance(ingredient_id);
```

Database pusat:

```sql
CREATE INDEX idx_license_owner ON license(owner_id);
CREATE INDEX idx_license_status ON license(status);
CREATE INDEX idx_device_license ON device(license_id);
CREATE INDEX idx_device_fingerprint ON device(device_fingerprint);
CREATE INDEX idx_license_event_license ON license_event(license_id);
```
