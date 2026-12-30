# مخطط قاعدة البيانات (ERD) — مشروع رقش (Raqsh)

يوثق هذا الملف البنية الكاملة لقاعدة بيانات منصة **رقش (Raqsh)** (الجداول، الحقول، أنواع البيانات، العلاقات، وقواعد الحذف).

## 1. مخطط العلاقات المرئي (Mermaid ERD)

```mermaid
erDiagram
    users ||--o{ quotes : "1:N (user_id FK)"
    users ||--o{ likes : "has"
    quotes ||--o{ likes : "receives"
    users ||--o{ bookmarks : "has"
    quotes ||--o{ bookmarks : "saved in"

    users {
        bigint id PK
        varchar_255 name "NOT NULL"
        varchar_255 email "UNIQUE, NOT NULL"
        varchar_255 password "NOT NULL"
        timestamp created_at
        timestamp updated_at
    }

    quotes {
        bigint id PK
        bigint user_id FK "NOT NULL, ON DELETE CASCADE"
        varchar_155 content "NOT NULL"
        varchar_100 author "nullable"
        text card_image "nullable"
        timestamp created_at
        timestamp updated_at
    }

    likes {
        bigint id PK
        bigint user_id FK "NOT NULL, ON DELETE CASCADE"
        bigint quote_id FK "NOT NULL, ON DELETE CASCADE"
        timestamp created_at
        timestamp updated_at
    }

    bookmarks {
        bigint id PK
        bigint user_id FK "NOT NULL, ON DELETE CASCADE"
        bigint quote_id FK "NOT NULL, ON DELETE CASCADE"
        timestamp created_at
        timestamp updated_at
    }
