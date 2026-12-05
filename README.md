# BLP105 - Veritabanı Yönetim Sistemleri (Ödev 02)

**Öğrenci:** Muhammet Günal  
**Öğrenci No:** 202607131022  
**Program:** Yapay Zeka Operatörlüğü / Robotik ve YZ  

---

## ERD Tasarımı ve Normalizasyon Kararları (2NF / 3NF)

Projeye ait varlık-ilişki (ERD) tasarımında en kritik karar, tarlalar (`TARLALAR`) ile ekilen ürünler (`URUNLER`) arasındaki **çoktan-çoğa (M-N)** ilişkiyi modellemek olmuştur:

* **Neden Köprü Tablo Kullanıldı?** Bir tarlaya farklı dönemlerde birden fazla ürün ekilebilmesi ve aynı ürünün farklı tarlalarda yetiştirilebilmesi nedeniyle tüm ekim geçmişini tek bir geniş tabloda tutmak veri tekrarına (*redundancy*) ve güncelleme/silme anomalilerine yol açacaktı.
* **Normalizasyon Yapısı (2NF & 3NF):** Bu anomalileri önlemek amacıyla araya `EKIM_KAYITLARI` köprü (ara) tablosu eklenmiştir. Köprü tabloda tekil birincil anahtar (`kayit_id PK`) ile yabancı anahtarlar (`tarla_id FK`, `urun_id FK`) tanımlanmış; her ekim olayına ait ekim tarihi ve yağış miktarı gibi olaya özgü nitelikler bu tabloda saklanarak **2NF ve 3NF** normalizasyon kuralları sağlanmıştır.

### Varlık-İlişki Diyagramı (Mermaid ERD)

```mermaid
erDiagram
    TARLALAR ||--o{ EKIM_KAYITLARI : "ekilir"
    URUNLER ||--o{ EKIM_KAYITLARI : "kullanilir"

    TARLALAR {
        int tarla_id PK
        varchar tarla_adi
        numeric alan_donum
    }

    URUNLER {
        int urun_id PK
        varchar urun_adi
        varchar kategori
    }

    EKIM_KAYITLARI {
        int kayit_id PK
        int tarla_id FK
        int urun_id FK
        date ekim_tarihi
        numeric yagis_mm
    }
