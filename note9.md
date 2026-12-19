# Müştəri Churn Dashboard-u (Power BI)

Data: `WA\_Fn-UseC\_-Telco-Customer-Churn.csv`, 7043 sətir, 21 sütun.

## Power Query

Bütün təmizləmə Power Query-də edildi. Applied steps ardıcıllıqla:

1. **Source:** CSV faylı import edildi.
2. **Promoted Headers:** ilk sətir sütun adlarına çevrildi.
3. **Changed Type:** hər sütunun tipini təyin etdim. `SeniorCitizen` və `tenure` Whole Number, qalan mətn sütunları Text oldu.
4. **Changed Type with Locale (MonthlyCharges):** sütun Decimal Number edildi, locale English (United States) seçildi.
5. **Changed Type with Locale1 (TotalCharges):** sütun Decimal Number edildi, locale English (United States) seçildi.
6. **Replaced Null TotalCharges:** `TotalCharges` boş (null) olan dəyərlər 0 ilə əvəz edildi.
7. **Added TenureBand:** `tenure` əsasında conditional column: 0-12, 13-24, 25-48, 49+.
8. **Added ChargeBand:** `MonthlyCharges` kvartillərinə (25%, 50%, 75%) görə custom column.
9. **Added ChurnFlag:** conditional column, `Churn = Yes` -> 1, `No` -> 0.
10. **Changed Type:** yeni sütunların tipi təyin edildi (TenureBand və ChargeBand Text, ChurnFlag Whole Number).

**Locale niyə dəyişdi:** kompüterimin Azərbaycan region ayarında nöqtə min ayırıcısıdır, vergül isə ondalıq ayırıcıdır. CSV faylında isə ondalıq ayırıcı nöqtədir. Ona görə adi çevirmədə `29.85` dəyəri `2985` kimi oxunurdu. English (United States) seçəndə dəyərlər düzgün oxundu.

**Null dəyərlər niyə 0 ilə əvəz edildi:** `TotalCharges` text kimi import olunur və `tenure = 0` olan 11 müştəridə boşdur. Bunlar yeni müştərilərdir, hələ ödəniş etməyiblər, ona görə ümumi ödənişin 0 olması düzgündür. Sətirləri silmədim, çünki data itərdi və müştəri sayı 7043-dən 7032-yə düşərdi.

## DAX measure-lar

```
Total Customers = COUNTROWS(Telco)
Churned Customers = CALCULATE(\[Total Customers], Telco\[Churn] = "Yes")
Churn Rate % = DIVIDE(\[Churned Customers], \[Total Customers])
Avg Monthly Charges = AVERAGE(Telco\[MonthlyCharges])
Monthly Revenue at Risk = CALCULATE(SUM(Telco\[MonthlyCharges]), Telco\[Churn] = "Yes")
```

`/` əvəzinə `DIVIDE` işlətdim, çünki məxrəc 0 olanda `/` xəta qaytarır, `DIVIDE` isə boş qaytarır.

Churn rate measure-dır, sütun deyil. Ona görə hər bar, slicer seçimi və matrix xanası üçün ayrıca hesablanır və filtrləndikdə də düzgün qalır.

## Report səhifəsi

* **4 KPI card:** Total Customers, Churn Rate %, Monthly Revenue at Risk, Avg Monthly Charges.
* **4 chart (Churn Rate %):** Contract, InternetService, TenureBand (band sırası ilə), PaymentMethod.
* **3 slicer:** Contract, InternetService, TenureBand. Slicer seçəndə card-lar və chart-lar dəyişir, yəni cross-filtering işləyir.

**Bonus (2 dənə):**

1. **Conditional formatting:** churn rate-i ümumi ortalamadan (26,54%) yüksək olan bar-lar qırmızı görünür.

```
Churn Color = IF(\[Churn Rate %] > 0.2654, "#D64550", "#176B87")
```

2. **Matrix:** Contract x InternetService, xanalarda churn rate.

## Analiz

Ümumi churn rate 26,54%-dir. Seqmentləri (Contract x InternetService) churn rate-ə görə sıraladım və hər birinin müştəri sayına baxdım. Churn rate-i ən yüksək və müştəri sayı əhəmiyyətli olan iki seqment:

|Seqment|Churn rate|Müştəri sayı|
|-|-|-|
|Month-to-month + Fiber optic|54,61%|2128|
|Month-to-month + DSL|32,22%|1223|

İkisi də ortalamadan yüksəkdir və minlərlə müştəridən ibarətdir, yəni nəticə təsadüfi deyil.

**Kiçik seqment niyə əməli deyil:** məsələn 3 müştərisi olan seqmentdə churn 100% ola bilər, amma bu rəqəm təsadüfi ola bilər. 3 nəfər üçün retention proqramı qurmağa dəyməz və itirilən gəlir də çox kiçikdir. Ona görə seqment seçəndə yalnız rate-ə yox, müştəri sayına da baxdım.

## Tövsiyələr

Prioriteti churn rate-ə və qrupun ölçüsünə görə (neçə müştərinin getdiyinə görə) verdim.

**1. Aylıq (Month-to-month) müqaviləli müştərilər: 1-2 illik müqaviləyə keçirmək.**
Bu qrupda churn 42,71%-dir (təxminən 4000 müştəri). 1 illik müqavilədə 11,27%, 2 illikdə isə 2,83%-dir. Ən çox itki buradadır, ən riskli hissə Fiber optic müştərilərdir (54,61%). Müqavilə müştərini saxlayır, ona görə onlara endirim kimi stimul təklif etmək lazımdır.

**2. İlk 12 ay: yeni müştərilərə dəstək.**
İlk 12 ayda churn 47,44%-dir (təxminən 2000 müştəri), 49+ ayda isə 9,51%. Müştərilər əsasən ilk ildə gedir. İlk aylarda müştəri ilə əlaqə saxlamaq və problemi tez həll etmək lazımdır.

**3. Electronic check ödəniş edənlər: avtomatik ödənişə keçirmək.**
Electronic check-də churn 45,29%-dir, digər ödəniş metodlarında isə 15-19%.Müştərilərə avtomatik ödənişə keçmək təklif edilməlidir.

## Nəticə

Churn əsasən aylıq (Month-to-month) müqaviləsi olan, fiber internet istifadə edən və ilk 12 ayda olan müştərilərdə cəmləşib. Ən riskli kombinasiya Month-to-month + Fiber optic-dir (54,61%, 2128 müştəri). Electronic check ödəniş metodunda da churn yüksəkdir (45,29%). Müqavilə müddəti uzandıqca churn kəskin azalır (Two year-da 2,83%). Aylıq risk altındakı gəlir $139,13K-dır. Buna görə retention səyini əvvəlcə aylıq müqaviləli müştəriləri uzunmüddətli müqaviləyə keçirməyə və ilk ildəki müştəriləri saxlamağa yönəltmək lazımdır.

