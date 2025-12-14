# Django Məqalə və Anket Layihəsi

Bu layihə Django REST Framework istifadə edərək məqalə idarəsi, yorum sistemi, beğeni, favori və anket funksionallığı ilə tam bir API təmin edir.

## Xüsusiyyətlər

### Məqalə Sistemi
- **Məqalə Yaratma**: Müəlliflər məqalə yarada bilərlər
- **Yorum Sistemi**: Məqalələrə yorum əlavə etmə imkanı
- **Beğeni (Like)**: Məqalələri beğenmə funksionallığı
- **Favori**: Məqalələri favorilərə əlavə etmə
- **Okunma Sayısı**: Hər məqalənin neçə dəfə oxunduğunu izləmə
- **Hakkında Bölümü**: Məqalə haqqında əlavə məlumat

### Admin Paneli
- Bütün məqalələri, yorumları, beğeniləri və favorilər idarə etmə
- Yorumları təsdiq etmə/rədd etmə
- Məqalə statistikasını görüntüləmə
- Okunma sayısını izləmə

### Anket Sistemi
- **Anket Yaratma**: Yeni anketlər yaratma
- **Seçimlər**: Anketə seçimlər əlavə etmə
- **Seslendirmə**: İstifadəçilər anketə seslendirmə verə bilərlər
- **Nəticələr**: Anketin real-time nəticələrini görüntüləmə
- **Çoxlu Seslendirmə**: Bir istifadəçinin bir neçə seçimə seslendirmə vermə imkanı

## Quraşdırma

### Tələblər
- Python 3.11+
- Django 5.2+
- Django REST Framework
- Pillow (şəkil işləməsi üçün)

### Quraşdırma Addımları

1. **Virtual Environment Yaratma**
```bash
python3.11 -m venv venv
source venv/bin/activate
```

2. **Paketləri Quraşdırma**
```bash
pip install -r requirements.txt
```

3. **Migrasiyanı Tətbiq Etmə**
```bash
python manage.py migrate
```

4. **Superuser Yaratma**
```bash
python manage.py createsuperuser
```

5. **Serveri Başlatma**
```bash
python manage.py runserver
```

Layihə `http://127.0.0.1:8000/` ünvanında işləyəcəkdir.

## API Endpoints

### Məqalə API

| Endpoint | Metod | Təsvir |
|----------|-------|--------|
| `/api/articles/articles/` | GET | Bütün məqalələri al |
| `/api/articles/articles/` | POST | Yeni məqalə yarat |
| `/api/articles/articles/{id}/` | GET | Məqalə detallını al |
| `/api/articles/articles/{id}/` | PUT | Məqalə yenilə |
| `/api/articles/articles/{id}/` | DELETE | Məqalə sil |
| `/api/articles/articles/{id}/like/` | POST | Məqaləni beğən |
| `/api/articles/articles/{id}/favorite/` | POST | Məqaləni favoriyə əlavə et |
| `/api/articles/articles/{id}/increment_read_count/` | POST | Okunma sayısını artır |
| `/api/articles/articles/{id}/add_comment/` | POST | Məqaləyə yorum əlavə et |
| `/api/articles/comments/` | GET | Bütün yorumları al |
| `/api/articles/likes/` | GET | Bütün beğeniləri al |
| `/api/articles/favorites/` | GET | Bütün favorilər al |

### Anket API

| Endpoint | Metod | Təsvir |
|----------|-------|--------|
| `/api/polls/polls/` | GET | Bütün anketləri al |
| `/api/polls/polls/` | POST | Yeni anket yarat |
| `/api/polls/polls/{id}/` | GET | Anket detallını al |
| `/api/polls/polls/{id}/vote/` | POST | Anketə seslendirmə ver |
| `/api/polls/polls/{id}/results/` | GET | Anketin nəticələrini al |
| `/api/polls/choices/` | GET | Bütün seçimləri al |
| `/api/polls/votes/` | GET | Bütün seslendirmələri al |

## Admin Paneli

Admin panelinə `http://127.0.0.1:8000/admin/` ünvanından giriş edə bilərsiniz.

### Admin Funksionallığı

- **Məqalələr**: Məqalə yaratma, redaktə etmə, silmə
- **Yorumlar**: Yorumları təsdiq etmə/rədd etmə, silmə
- **Beğenilər**: Beğeniləri görüntüləmə, silmə
- **Favorilər**: Favorilər görüntüləmə, silmə
- **Anketlər**: Anket yaratma, redaktə etmə, seçimlər əlavə etmə
- **Seslendirmələr**: Seslendirmələri görüntüləmə, silmə

## Modellərin Açıklaması

### Article Modeli
- `title`: Məqalənin başlığı
- `content`: Məqalənin məzmunu
- `author`: Məqalənin müəllifi
- `image`: Məqalə şəkili
- `read_count`: Okunma sayısı
- `about`: Məqalə haqqında məlumat
- `created_at`: Yaradılma tarixi
- `updated_at`: Yenilənmə tarixi

### Comment Modeli
- `article`: Məqalə
- `author`: Yorum müəllifi
- `content`: Yorum məzmunu
- `is_approved`: Yorum təsdiq edilib
- `created_at`: Yaradılma tarixi
- `updated_at`: Yenilənmə tarixi

### Like Modeli
- `article`: Məqalə
- `user`: İstifadəçi
- `created_at`: Yaradılma tarixi

### Favorite Modeli
- `article`: Məqalə
- `user`: İstifadəçi
- `created_at`: Yaradılma tarixi

### Poll Modeli
- `title`: Anketin başlığı
- `description`: Anketin təsviri
- `creator`: Anketin yaradanı
- `is_active`: Anket aktiv
- `allow_multiple_votes`: Çoxlu seslendirməyə izin ver
- `created_at`: Yaradılma tarixi
- `updated_at`: Yenilənmə tarixi

### Choice Modeli
- `poll`: Anket
- `text`: Seçim mətni
- `created_at`: Yaradılma tarixi

### Vote Modeli
- `choice`: Seçim
- `user`: İstifadəçi
- `created_at`: Yaradılma tarixi

## Lisenziya

Bu layihə MIT lisenziyası altında yayımlanır.

## Müəllif

Manus AI - Django Dərsi
