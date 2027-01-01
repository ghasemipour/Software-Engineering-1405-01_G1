# مدل داده سرویس طراحی مسیر (`S6A`)

این سند بر اساس دستورالعمل فاز ۴ (`SE1_P4`) و سند نیازمندی‌های نرم‌افزار (`srs.md`) برای سرویس طراحی مسیر (`S6A`) تدوین شده است. ساختار جداول و ستون‌ها دقیقاً منطبق بر طراحی دیتابیس تیم است و انواع داده‌ها با تایپ‌های استاندارد **PostgreSQL** و افزونه **PostGIS** تطابق داده شده‌اند.

---

## ۱. تصمیم‌های اصلی

- **استفاده از امکانات ویژه PostgreSQL (PostGIS):** بله؛ این سرویس برای ذخیره و پرس‌وجو روی محدوده جغرافیایی پوشش گراف (`coverage_area` از نوع `geometry(MultiPolygon, 4326)`) به افزونه مکانی **PostGIS** نیاز دارد تا بررسی قرار داشتن نقاط در پوشش گراف (`FR-01.3`) و مدیریت لایه‌های مکانی (`FR-15.1`) با کارایی بالا انجام شود. همچنین برای ذخیره وزن انواع سطح راه در جدول نیمرخ مسیریابی (`surface_weight`) از نوع `JSONB` (معادل بهینه `JSON` در PostgreSQL) استفاده می‌شود.
- **نحوه دسترسی به داده‌های سرویس‌های دیگر:** این سرویس پایگاه داده مستقل PostgreSQL خود را دارد (`NFR-10`). داده‌های سرویس‌های دیگر مانند مکان و اقامتگاه (`C1` از طریق `place_id` در `ROUTE_STAGE`) و اطلاعیه وضعیت راه‌ها (`S4`) بدون کلید خارجی بین‌سرویسی نگهداری یا در زمان درخواست خوانده می‌شوند. همچنین در این طراحی، جدول `user_info` برای نگهداری اطلاعات پایه کاربر/توکن سرویس مرتبط جهت مدیریت مالکیت مسیرها (`US-08`) و اعتبارسنجی دسترسی بین‌سرویسی (`US-12`، `US-13`، `US-16`) در نظر گرفته شده است.
- **سیاست نگهداری و پشتیبان‌گیری:** پشتیبانی از حذف منطقی (`is_deleted`) در جداول اصلی مسیر، گراف و نیمرخ برای حفظ یکپارچگی ارجاعات و بررسی‌های مجدد (`US-10`) پیاده‌سازی شده است. پشتیبان‌گیری دوره‌ای (روزانه از داده‌های تراکنشی مسیرها و هفتگی/پس از هر به‌روزرسانی از نسخه‌های گراف) انجام می‌شود. مطابق سیاست آزمایشی نگهداری (`DE-10` و `NFR-11`)، داده‌های منقضی‌شده ظرف ۲۴ ساعت از پایگاه داده فعال و ظرف ۳۰ روز از نسخه‌های پشتیبان حذف خواهند شد.

---

## ۲. نمودار ER

```mermaid
erDiagram
    S6A_GRAPH_VERSION {
        bigint id PK "NOT NULL"
        text description "NULL"
        timestamptz created_at "NOT NULL"
        timestamptz modified_at "NOT NULL"
        geometry coverage_area "MultiPolygon, 4326, NOT NULL"
    }

    S6A_NODE {
        bigint id PK "NOT NULL"
        bigint graph_version FK "NOT NULL"
        double_precision x_coordinate "NOT NULL"
        double_precision y_coordinate "NOT NULL"
        real height "NOT NULL"
        varchar title "255, NULL"
        integer degree "NOT NULL, >= 0"
        boolean is_deleted "NOT NULL, DEFAULT false"
    }

    S6A_EDGE {
        bigint id PK "NOT NULL"
        bigint graph_version FK "NOT NULL"
        bigint start_node FK "NOT NULL"
        bigint end_node FK "NOT NULL"
        integer surface "NOT NULL"
        integer shape "NOT NULL"
        real length "NOT NULL, >= 0"
        boolean is_deleted "NOT NULL, DEFAULT false"
    }

    S6A_ROUTING_PROFILE {
        bigint id PK "NOT NULL"
        integer activity_type "NOT NULL"
        integer version "NOT NULL"
        real slope_weight "NOT NULL"
        jsonb surface_weight "NOT NULL"
        real technical_difficulty_weight "NOT NULL"
        timestamptz created_at "NOT NULL"
    }

    S6A_USER_INFO {
        bigint id PK "NOT NULL"
        varchar first_name "100, NULL"
        varchar last_name "100, NULL"
        integer related_service "NOT NULL"
        timestamptz last_login "NOT NULL"
        varchar token "255, NULL"
    }

    S6A_ROUTE_INFO {
        bigint id PK "NOT NULL"
        varchar title "255, NOT NULL"
        timestamptz created_at "NOT NULL"
        timestamptz modified_at "NOT NULL"
        boolean is_deleted "NOT NULL, DEFAULT false"
        bigint start_node FK "NOT NULL -> S6A_NODE.id"
        bigint end_node FK "NOT NULL -> S6A_NODE.id"
        text middle_nodes "NULL, comma-separated node IDs"
        integer difficulty "NOT NULL"
        bigint profile_id FK "NOT NULL -> S6A_ROUTING_PROFILE.id"
        real total_length "NOT NULL, > 0"
        bigint total_time "NOT NULL, > 0"
        integer day_count "NOT NULL, > 0"
        bigint dally_time_limit "NULL"
        real dally_length_limit "NULL"
        bigint user_id FK "NOT NULL -> S6A_USER_INFO.id"
        integer access_level "NOT NULL"
        real total_descent "NOT NULL"
        real total_ascent "NOT NULL"
    }

    S6A_ROUTE_STAGE {
        bigint id PK "NOT NULL"
        bigint route_id FK "NOT NULL -> S6A_ROUTE_INFO.id"
        bigint place_id "NULL"
        bigint next_day_id FK "NULL -> S6A_ROUTE_STAGE.id"
        real length "NOT NULL, > 0"
        bigint time "NOT NULL, > 0"
        boolean is_deleted "NOT NULL, DEFAULT false"
        real ascent "NOT NULL"
        real descent "NOT NULL"
    }

    S6A_ROUTE_NAVIGATION {
        bigint id PK "NOT NULL"
        bigint stage_id FK "NOT NULL -> S6A_ROUTE_STAGE.id"
        bigint current_edge FK "NOT NULL -> S6A_EDGE.id"
        bigint next_navigation_id FK "NULL -> S6A_ROUTE_NAVIGATION.id"
        boolean is_deleted "NOT NULL, DEFAULT false"
    }

    S6A_GRAPH_VERSION ||--o{ S6A_NODE : "contains"
    S6A_GRAPH_VERSION ||--o{ S6A_EDGE : "contains"

    S6A_NODE ||--o{ S6A_EDGE : "starts at (start_node)"
    S6A_NODE ||--o{ S6A_EDGE : "ends at (end_node)"

    S6A_NODE ||--o{ S6A_ROUTE_INFO : "start_node"
    S6A_NODE ||--o{ S6A_ROUTE_INFO : "end_node"
    S6A_ROUTING_PROFILE ||--o{ S6A_ROUTE_INFO : "profile_id"
    S6A_USER_INFO ||--o{ S6A_ROUTE_INFO : "user_id"

    S6A_ROUTE_INFO ||--o{ S6A_ROUTE_STAGE : "route_id"
    S6A_ROUTE_STAGE |o--o| S6A_ROUTE_STAGE : "next_day_id"

    S6A_ROUTE_STAGE ||--o{ S6A_ROUTE_NAVIGATION : "stage_id"
    S6A_EDGE ||--o{ S6A_ROUTE_NAVIGATION : "current_edge"
    S6A_ROUTE_NAVIGATION |o--o| S6A_ROUTE_NAVIGATION : "next_navigation_id"

```

---

## ۳. توضیح جدول‌ها

### ۳.۱. جدول `S6A_graph_version`

- **توضیح کلی:** نگهداری نسخه‌های مختلف گراف راه‌ها (ساخته‌شده از داده باز `OSM` و `DEM`) همراه با محدوده جغرافیایی تحت پوشش. این جدول هسته نسخه‌بندی گراف، جایگزینی بدون توقف و بازبینی مسیرها را پشتیبانی می‌کند.
- **ارتباط با نیازمندی‌ها:** `US-01`، `US-06`، `US-07`، `US-10` | `FR-01.3`، `FR-01.6`، `FR-01.15`، `FR-10.1`، `FR-10.2`، `FR-10.3`، `FR-10.8` | `NFR-09`، `NFR-12`، `NFR-13`.

| ستون | نوع (PostgreSQL) | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | `PRIMARY KEY`, `NOT NULL` | شناسه یکتای نسخه گراف |
| `description` | `TEXT` | `NULL` | توضیحات مربوط به نسخه گراف و منبع داده (تطابق از `nvarchar`) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | زمان ایجاد نسخه گراف (تطابق از `TIMESTAMPZ`) |
| `modified_at` | `TIMESTAMPTZ` | `NOT NULL` | زمان آخرین تغییر یا اعتبارسنجی نسخه گراف |
| `coverage_area` | `geometry(MultiPolygon, 4326)` | `NOT NULL` | محدوده جغرافیایی پوشش گراف برای بررسی معتبر بودن نقاط (`FR-01.3`) |

**داده نمونه:**

| id | description | created_at | modified_at | coverage_area |
| --- | --- | --- | --- | --- |
| `1` | گراف اولیه منطقه دماوند (OSM + DEM) | `2027-01-01T08:00:00+03:30` | `2027-01-01T08:30:00+03:30` | `MULTIPOLYGON(((52.0 35.8, ...)))` |
| `2` | به‌روزرسانی گراف پس از بسته‌شدن محور شمالی | `2027-01-05T10:15:00+03:30` | `2027-01-05T10:45:00+03:30` | `MULTIPOLYGON(((52.0 35.8, ...)))` |

---

### ۳.۲. جدول `S6A_node`

- **توضیح کلی:** گره‌های (نقاط) تشکیل‌دهنده گراف مسیر در هر نسخه مشخص. شامل مختصات جغرافیایی، ارتفاع نسبت به سطح دریا (`DEM`)، عنوان اختیاری و درجه گره است.
- **ارتباط با نیازمندی‌ها:** `US-01`، `US-03`، `US-10`، `US-14` | `FR-01.5`، `FR-01.15`، `FR-03.1`، `FR-14.2` | `NFR-04`، `NFR-09`.

| ستون | نوع (PostgreSQL) | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | `PRIMARY KEY`, `NOT NULL` | شناسه یکتای گره |
| `graph_version` | `BIGINT` | `FOREIGN KEY` (`graph_version.id`), `NOT NULL` | نسخه گراف مربوط به این گره |
| `x_coordinate` | `REAL` | `NOT NULL` | طول جغرافیایی (longitude) گره |
| `y_coordinate` | `REAL` | `NOT NULL` | عرض جغرافیایی (latitude) گره |
| `height` | `REAL` | `NOT NULL` | ارتفاع نسبت به سطح دریا بر حسب متر (مستخرج از `DEM`) |
| `title` | `VARCHAR(255)` | `NULL` | عنوان اختیاری نقطه (در صورت وجود) (تطابق از `NVARCHAR`) |
| `degree` | `INTEGER` | `NOT NULL`, `CHECK (degree >= 0)` | تعداد یال‌های متصل به گره |
| `is_deleted` | `BOOLEAN` | `NOT NULL` | نشانگر حذف منطقی گره |

**داده نمونه:**

| id | graph_version | x_coordinate | y_coordinate | height | title | degree | is_deleted |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `101` | `1` | `52.109` | `35.951` | `1850.5` | پارکینگ مبدا | `2` | `false` |
| `102` | `1` | `52.115` | `35.958` | `2040.0` | دوراهی چشمه | `3` | `false` |

---

### ۳.۳. جدول `S6A_edge`

- **توضیح کلی:** یال‌های (راه‌های) متصل‌کننده گره‌ها در هر نسخه گراف همراه با ویژگی‌های مسیرپذیری شامل جنس سطح راه، شکل راه و طول.
- **ارتباط با نیازمندی‌ها:** `US-01`، `US-02`، `US-05`، `US-06`، `US-10` | `FR-01.4`، `FR-01.5`، `FR-02.1`، `FR-05.1`، `FR-05.3` | `NFR-09`، `NFR-12`.

| ستون | نوع (PostgreSQL) | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | `PRIMARY KEY`, `NOT NULL` | شناسه یکتای یال |
| `graph_version` | `BIGINT` | `FOREIGN KEY` (`graph_version.id`), `NOT NULL` | نسخه گراف مربوط به یال |
| `start_node` | `BIGINT` | `FOREIGN KEY` (`node.id`), `NOT NULL` | گره ابتدای یال |
| `end_node` | `BIGINT` | `FOREIGN KEY` (`node.id`), `NOT NULL` | گره انتهای یال |
| `surface` | `INTEGER` | `NOT NULL` | نوع سطح جاده (کد عددی از انواع مشخص تعریف‌شده مثل آسفالت، خاکی، سنگلاخ و نامشخص) |
| `shape` | `INTEGER` | `NOT NULL` | شکل جاده (کد عددی از تایپ‌های مشخص تعریف‌شده) |
| `length` | `REAL` | `NOT NULL`, `CHECK (length >= 0)` | طول یال بر حسب کیلومتر |
| `is_deleted` | `BOOLEAN` | `NOT NULL` | نشانگر حذف منطقی یال |

**داده نمونه:**

| id | graph_version | start_node | end_node | surface | shape | length | is_deleted |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `501` | `1` | `101` | `102` | `1` (آسفالت) | `1` | `1.8` | `false` |
| `502` | `1` | `102` | `103` | `2` (خاکی) | `2` | `2.4` | `false` |

---

### ۳.۴. جدول `S6A_user_info`

- **توضیح کلی:** نگهداری اطلاعات پایه کاربر یا سرویس مصرف‌کننده جهت مدیریت مالکیت مسیرها، آخرین ورود و توکن مرتبط با سرویس برای اعتبارسنجی دسترسی.
- **ارتباط با نیازمندی‌ها:** `US-08`، `US-09`، `US-12`، `US-13`، `US-14`، `US-16` | `FR-08.1`، `FR-08.5`، `FR-08.8`، `FR-12.1`، `FR-14.5` | `NFR-07`.

| ستون | نوع (PostgreSQL) | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | `PRIMARY KEY`, `NOT NULL` | شناسه یکتای کاربر/سرویس |
| `first_name` | `VARCHAR(100)` | `NULL` | نام (تطابق از `nvarchar`) |
| `last_name` | `VARCHAR(100)` | `NULL` | نام خانوادگی (تطابق از `nvarchar`) |
| `related_service` | `INTEGER` | `NOT NULL` | نوع سرویسی که توکن متعلق به آن است |
| `last_login` | `TIMESTAMPTZ` | `NOT NULL` | زمان آخرین ورود (تطابق از `Timestampz`) |
| `token` | `VARCHAR(512)` | `NOT NULL` | توکن احراز هویت/دسترسی سرویس مرتبط |

**داده نمونه:**

| id | first_name | last_name | related_service | last_login | token |
| --- | --- | --- | --- | --- | --- |
| `10` | علی | رضایی | `1` (هسته کاربری) | `2027-01-01T09:00:00+03:30` | `tok_user_10_sample` |
| `20` | سارا | محمدی | `2` (سرویس `S2`) | `2027-01-01T10:15:00+03:30` | `tok_svc_s2_sample` |

---

### ۳.۵. جدول `S6A_ROUTING_PROFILE`

- **توضیح کلی:** نگهداری قواعد نسخه‌دار نیمرخ مسیریابی برای چهار نوع فعالیت (پیاده‌روی شهری، کوهپیمایی، دوچرخه‌سواری جاده‌ای و دوچرخه‌سواری کوهستان) شامل وزن شیب، وزن انواع سطح راه و وزن دشواری فنی.
- **ارتباط با نیازمندی‌ها:** `US-01`، `US-06`، `US-07` | `FR-01.8` | `NFR-16`.

| ستون | نوع (PostgreSQL) | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | `PRIMARY KEY`, `NOT NULL` | شناسه یکتای نیمرخ مسیریابی |
| `activity_type` | `INTEGER` | `NOT NULL` | نوع فعالیت (کد عددی از فعالیت‌های مشخص تعریف‌شده) |
| `version` | `INTEGER` | `NOT NULL` | شماره نسخه نیمرخ |
| `slope_weight` | `REAL` | `NOT NULL` | ضریب وزن شیب در محاسبه هزینه مسیر |
| `surface_weight` | `JSONB` | `NOT NULL` | وزن انواع سطح راه در قالب کلید-مقدار JSON (تطابق بهینه از `JSON`) |
| `technical_difficulty_weight` | `REAL` | `NOT NULL` | ضریب وزن دشواری فنی یال‌ها |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | زمان ایجاد نسخه نیمرخ (تطابق از `TIMESTAMP` برای یکدستی زمانی طبق `SE1_P4`) |
| `is_deleted` | `BOOLEAN` | `NOT NULL` | نشانگر حذف منطقی نیمرخ |

**داده نمونه:**

| id | activity_type | version | slope_weight | surface_weight | technical_difficulty_weight | created_at | is_deleted |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `1` | `1` (کوهپیمایی) | `1` | `1.5` | `{"asphalt": 1.0, "dirt": 1.1, "rock": 1.4}` | `1.3` | `2027-01-01T00:00:00+03:30` | `false` |
| `2` | `2` (دوچرخه جاده) | `1` | `2.0` | `{"asphalt": 1.0, "dirt": 2.5, "rock": 5.0}` | `1.8` | `2027-01-01T00:00:00+03:30` | `false` |

---

### ۳.۶. جدول `S6A_ROUTE_INFO`

- **توضیح کلی:** جدول اصلی اطلاعات مسیرهای طراحی‌شده و ذخیره‌شده؛ شامل عنوان، نقاط ابتدا و انتها، نقاط میانی، سطح دشواری، نیمرخ استفاده‌شده، مسافت و زمان کل، تنظیمات چندروزه، مالک، سطح دسترسی و مجموع صعود و فرود کل.
- **ارتباط با نیازمندی‌ها:** `US-01` تا `US-10`، `US-12`، `US-13`، `US-15`، `US-16` | `FR-02.1`، `FR-02.2`، `FR-03.3`، `FR-03.4`، `FR-04.1`، `FR-07.1`، `FR-08.1`، `FR-08.4`، `FR-12.2`، `FR-13.1`، `FR-15.1`، `FR-16.1`.

| ستون | نوع (PostgreSQL) | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | `PRIMARY KEY`, `NOT NULL` | شناسه یکتای مسیر |
| `title` | `VARCHAR(255)` | `NOT NULL` | نام مسیر (تطابق از `NVARCHAR`) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | زمان ایجاد مسیر |
| `modified_at` | `TIMESTAMPTZ` | `NOT NULL` | زمان آخرین ویرایش یا بازطراحی |
| `is_deleted` | `BOOLEAN` | `NOT NULL` | نشانگر حذف منطقی مسیر |
| `start_node` | `BIGINT` | `FOREIGN KEY` (`node.id`), `NOT NULL` | گره مبدا مسیر |
| `end_node` | `BIGINT` | `FOREIGN KEY` (`node.id`), `NOT NULL` | گره مقصد مسیر |
| `middle_nodes` | `VARCHAR(1024)` | `NULL` | شناسه نقاط میانی به ترتیب و جدا شده با کاما |
| `difficulty` | `INTEGER` | `NOT NULL` | نوع سطح دشواری (کد عددی: آسان، متوسط، دشوار یا نامشخص) |
| `profile_id` | `BIGINT` | `FOREIGN KEY` (`ROUTING_PROFILE.id`), `NOT NULL` | نیمرخ مسیریابی استفاده‌شده |
| `total_length` | `REAL` | `NOT NULL`, `CHECK (total_length > 0)` | مسافت کل مسیر بر حسب کیلومتر |
| `total_time` | `BIGINT` | `NOT NULL`, `CHECK (total_time > 0)` | زمان تقریبی کل پیمایش بر حسب دقیقه |
| `day_count` | `INTEGER` | `NOT NULL`, `CHECK (day_count > 0)` | تعداد روزها/مراحل مسیر |
| `daily_time_limit` | `BIGINT` | `NULL` | سقف زمانی روزانه بر حسب دقیقه (در حالت چندروزه) |
| `daily_length_limit` | `REAL` | `NULL` | سقف مسافتی روزانه بر حسب کیلومتر (در حالت چندروزه) |
| `user_id` | `BIGINT` | `FOREIGN KEY` (`user_info.id`), `NOT NULL` | مالک مسیر |
| `access_level` | `INTEGER` | `NOT NULL` | سطح دسترسی مسیر (خصوصی / عمومی) |
| `total_descent` | `REAL` | `NOT NULL` | مجموع کل فرود بر حسب متر |
| `total_ascent` | `REAL` | `NOT NULL` | مجموع کل صعود بر حسب متر |

**داده نمونه:**

| id | title | start_node | end_node | middle_nodes | difficulty | profile_id | total_length | total_time | day_count | user_id | access_level | total_descent | total_ascent |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `1001` | پیمایش قله توچال | `101` | `105` | `102,103` | `2` (متوسط) | `1` | `12.5` | `240` | `1` | `10` | `1` (خصوصی) | `200.0` | `650.0` |
| `1002` | رکاب‌زنی جاده لواسان | `201` | `201` | `204,208` | `1` (آسان) | `2` | `25.0` | `110` | `1` | `10` | `2` (عمومی) | `150.0` | `150.0` |

---

### ۳.۷. جدول `S6A_ROUTE_STAGE`

- **توضیح کلی:** نگهداری مراحل روزانه یک مسیر (به‌ویژه در مسیرهای چندروزه `US-07`) شامل اقامتگاه مرجع پایان مرحله، ترتیب روزها (لیست پیوندی)، مسافت، زمان و صعود/فرود هر مرحله.
- **ارتباط با نیازمندی‌ها:** `US-07`، `US-03` | `FR-07.3`، `FR-07.4`، `FR-07.5`.

| ستون | نوع (PostgreSQL) | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | `PRIMARY KEY`, `NOT NULL` | شناسه یکتای مرحله |
| `route_id` | `BIGINT` | `FOREIGN KEY` (`ROUTE_INFO.id`), `NOT NULL` | مسیر اصلی متعلق به این مرحله |
| `place_id` | `BIGINT` | `NULL` | شناسه اقامتگاه/مکان مرجع در سرویس مالک (`C1`)، بدون کلید خارجی |
| `next_day_id` | `BIGINT` | `NULL` | اشاره‌گر به شناسه مرحله روز بعد (`ROUTE_STAGE.id`) |
| `length` | `REAL` | `NOT NULL`, `CHECK (length > 0)` | طول این مرحله بر حسب کیلومتر |
| `time` | `BIGINT` | `NOT NULL`, `CHECK (time > 0)` | زمان تقریبی پیمایش این مرحله بر حسب دقیقه |
| `is_deleted` | `BOOLEAN` | `NOT NULL` | نشانگر حذف منطقی مرحله |
| `ascent` | `REAL` | `NOT NULL` | مجموع صعود این مرحله بر حسب متر |
| `descent` | `REAL` | `NOT NULL` | مجموع فرود این مرحله بر حسب متر |

**داده نمونه:**

| id | route_id | place_id | next_day_id | length | time | is_deleted | ascent | descent |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `2001` | `1001` | `901` | `NULL` | `12.5` | `240` | `false` | `650.0` | `200.0` |
| `2002` | `1002` | `NULL` | `NULL` | `25.0` | `110` | `false` | `150.0` | `150.0` |

---

### ۳.۸. جدول `S6A_ROUTE_NAVIGATION`

- **توضیح کلی:** نگهداری دنباله مرتب یال‌های تشکیل‌دهنده هر مرحله از مسیر به‌صورت لیست پیوندی جهت بازسازی هندسه دقیق مسیر، تولید فایل `GPX` و بررسی تاثیر بسته‌شدن یال‌ها.
- **ارتباط با نیازمندی‌ها:** `US-01`، `US-09`، `US-10`، `US-12`، `US-13`، `US-15`، `US-16` | `FR-01.9`، `FR-09.1`، `FR-10.4` | `NFR-08`.

| ستون | نوع (PostgreSQL) | قید | توضیح |
| --- | --- | --- | --- |
| `id` | `BIGINT` | `PRIMARY KEY`, `NOT NULL` | شناسه یکتای ردیف ناوبری |
| `stage_id` | `BIGINT` | `FOREIGN KEY` (`ROUTE_STAGE.id`), `NOT NULL` | مرحله مربوط به این یال |
| `current_edge` | `BIGINT` | `FOREIGN KEY` (`edge.id`), `NOT NULL` | یال فعلی در مسیر |
| `next_navigation_id` | `BIGINT` | `NULL` | اشاره‌گر به یال بعدی در `ROUTE_NAVIGATION` |
| `is_deleted` | `BOOLEAN` | `NOT NULL` | نشانگر حذف منطقی |

**داده نمونه:**

| id | stage_id | current_edge | next_navigation_id | is_deleted |
| --- | --- | --- | --- | --- |
| `3001` | `2001` | `501` | `3002` | `false` |
| `3002` | `2001` | `502` | `NULL` | `false` |

---

## ۴. قرارداد و داده

این بخش منبع هر فیلد از پاسخ‌های قرارداد بین‌سرویسی (`openapi.yaml`) را در جدول‌های پایگاه داده نشان می‌دهد. پس از نهایی شدن نسخه قرارداد در پوشه `contracts/s6a/`، جزئیات دقیق مسیرها و فیلدها به‌روزرسانی می‌شود.

| سرویس مصرف‌کننده / نیاز | عملیات پیشنهادی قرارداد | فیلد پاسخ قرارداد | منبع در پایگاه داده |
| --- | --- | --- | --- |
| `S2` (`N-06` / `US-12`) | `getRouteForTrip` | `id`, `title`, `total_length`, `total_time`, `modified_at` | `ROUTE_INFO` |
| `S2` (`N-06` / `US-12`) | `getRouteForTrip` | `activity_type` | `ROUTING_PROFILE.activity_type` |
| `S2` (`N-06` / `US-12`) | `getRouteForTrip` | `geometry` | بازسازی مرتب از `ROUTE_STAGE` + `ROUTE_NAVIGATION` + `edge` + `node` |
| `S4` (`N-07` / `US-13`) | `getRouteForSafetyPlan` | `start_node`, `end_node`, `total_length`, `total_time` | `ROUTE_INFO` (+ مختصات از `node`) |
| `S4` (`N-08` / `US-14`) | `getReferenceElevation` | `elevation`, `quality` | استخراج از `DEM` (و در صورت انطباق با گره‌ها، `node.height`) |
| `S1` (`N-09` / `US-15`) | `listPublicRoutes` | `id`, `title`, `access_level`, `activity_type`, `geometry` | `ROUTE_INFO` (فقط `access_level = عمومی` و `is_deleted = false`) + `ROUTING_PROFILE` + `ROUTE_NAVIGATION` |
| `S8` (`N-10` / `US-16`) | `getRouteForStory` | `id`, `title`, `start_node`, `end_node`, `middle_nodes`, `geometry` | `ROUTE_INFO` + `ROUTE_NAVIGATION` + `edge` + `node` |
