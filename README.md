# C-MSSQL-Interview-Questions
# Interview Questions — C# və SQL Server

120 müsahibə sualı və qısa cavab.

## C# əsasları

### 1. C# nədir?

.NET üzərində işləyən statik tipli proqramlaşdırma dilidir.

### 2. .NET nədir?

Tətbiqləri hazırlamaq və işlətmək üçün icra mühiti, kitabxanalar və alətlər təqdim edən platformadır.

### 3. CLR nə edir?

Managed kodu icra edir, yaddaşı və istisnaları idarə edir.

### 4. JIT nədir?

İcra zamanı aralıq kodu (IL) maşın koduna çevirən kompilyatordur.

### 5. SDK və runtime necə fərqlənir?

Runtime tətbiqi işlədir. SDK-ya kodu yığmaq və test etmək üçün alətlər də daxildir.

### 6. Value type və reference type necə fərqlənir?

Mənimsətmədə birində dəyər, digərində obyektə istinad kopyalanır.

### 7. Value type həmişə stack-də olur?

Xeyr. Sinifdəki int sahəsi obyektin daxilində saxlanılır.

### 8. `var` və `dynamic` fərqi nədir?

var üçün tip kompilyasiya zamanı müəyyən olunur. dynamic üzvləri icra zamanı yoxlanılır.

### 9. `object` nədir?

Bütün C# tiplərinin ortaq bazası olan System.Object tipinin açar sözüdür.

### 10. Boxing və unboxing nədir?

Boxing dəyər tipini obyektə bükür. Unboxing həmin obyektdən uyğun dəyəri çıxarır.

### 11. `null` və boş sətir eynidirmi?

Null obyektə istinad olmadığını bildirir. Boş sətir uzunluğu sıfır olan sətirdir.

### 12. `int?` nədir?

Həm int dəyərini, həm də null saxlaya bilən Nullable<int> tipidir.

### 13. `?.` və `??` nə edir?

`user?.Name ?? "Qonaq"` ifadəsi istifadəçi və ya adı null olduqda Qonaq qaytarır.

### 14. `const` və `readonly` necə fərqlənir?

const kompilyasiya zamanı məlumdur. readonly sahəsinə uyğun konstruktorda da dəyər vermək olar.

### 15. String niyə immutable adlanır?

Yaradılmış sətir dəyişmir. Replace kimi metodların qaytardığı nəticəni ayrıca istifadə etmək lazımdır.

### 16. StringBuilder nə vaxt faydalıdır?

Dövr daxilində çoxlu mətn hissəsini birləşdirərkən aralıq sətirlərin sayını azalda bilər.

### 17. `decimal` və `double` fərqi nədir?

decimal onluq, double ikilik əsaslıdır. Pul hesablamalarında adətən decimal seçilir.

### 18. `ref`, `out` və `in` nədir?

ref ilkin dəyər tələb edir. out normal qayıdışadək yazılmalıdır. in yalnız oxunan istinad verir.

### 19. `==` və `Equals` həmişə eynidirmi?

Xeyr. Operator ayrıca təyin edilə bilər. Equals virtual metoddur və konkret tip onu əvəz edə bilər.

### 20. Enum nə üçündür?

Ədədi dəyərlərə oxunaqlı adlar verir. Məsələn, Pending, Confirmed, Cancelled.


## OOP və arxitektura

### 21. OOP-nin dörd prinsipi hansılardır?

Encapsulation, abstraction, inheritance və polymorphism.

### 22. Encapsulation nədir?

Daxili vəziyyətə girişi idarə etməkdir. Məsələn, balansı yalnız Deposit və Withdraw dəyişir.

### 23. Abstraction nədir?

Lazım olan əməliyyatları göstərib icra detallarını gizlətməkdir.

### 24. Inheritance nədir?

Törəmə sinfin baza sinfinin üzvlərini miras almasıdır.

### 25. Polymorphism nədir?

Eyni müqavilə ilə çağırılan əməliyyatın konkret tipə görə fərqli işləməsidir.

### 26. Class və object fərqi nədir?

Class tipin təsviridir. Object həmin tipin konkret nümunəsidir.

### 27. Class və struct necə fərqlənir?

Class istinad, struct dəyər tipidir. Struct mənimsədiləndə sahələrinin dəyərləri kopyalanır.

### 28. Record nədir?

Kompilyatorun dəyər əsaslı bərabərlik kimi üzvlər yaratdığı tipdir. Record class və record struct variantları var.

### 29. Field və property nədir?

Field dəyər saxlayır. Property get, set və ya init vasitəsilə dəyərə giriş verir.

### 30. Constructor nə edir?

Obyekt yaradılarkən onun başlanğıc vəziyyətini qurur.

### 31. Static üzv kimə aiddir?

Tipin özünə aiddir. Onu çağırmaq üçün obyekt yaratmaq lazım deyil.

### 32. Access modifier-lər nədir?

private elan edən tipə, protected həm də törəmələrə, internal eyni assembly-yə, public isə ümumi girişə icazə verir.

### 33. Interface və abstract class fərqi nədir?

Interface müqavilə verir. Abstract class konstruktor və ortaq vəziyyət də saxlaya bilər. Bir sinif bir neçə interface həyata keçirə bilər.

### 34. Overloading və overriding fərqi nədir?

Overloading eyni adla fərqli parametr siyahılarıdır. Overriding baza sinfinin virtual üzvünü yenidən həyata keçirir.

### 35. `virtual`, `override`, `new` nə edir?

virtual yenidən yazılmağa icazə verir, override bunu həyata keçirir, new baza üzvünü gizlədir.

### 36. Sealed nədir?

Sinifdən törəməni və ya sealed override üzvünün növbəti dəfə yenidən yazılmasını qadağan edir.

### 37. Composition nədir?

Bir obyektin daxilində başqa obyekt saxlayıb işin bir hissəsini ona həvalə etməsidir.

### 38. SOLID nədir?

Vahid məsuliyyət, açıq-qapalı prinsip, Liskov əvəzetməsi, interfeyslərin ayrılması və asılılıqların inversiyası.

### 39. Dependency Injection nədir?

Sinfin asılılıqları kənardan, məsələn konstruktor vasitəsilə almasıdır.

### 40. Transient, Scoped və Singleton fərqi nədir?

Transient hər tələb zamanı, Scoped hər scope üçün, Singleton eyni DI konteyneri üçün bir dəfə yaradılır.


## Kolleksiyalar, LINQ və yaddaş

### 41. Generics nə üçün lazımdır?

`List<T>` kimi tipləri tip təhlükəsizliyini saxlayaraq fərqli məlumatlarla istifadə etmək üçün.

### 42. Array və List fərqi nədir?

Massivin uzunluğu sabitdir. List böyüdükcə daxili massivini dəyişə bilər.

### 43. Dictionary necə işləyir?

Hash kodu ilə uyğun yuvanı seçir, bərabərliklə açarı yoxlayır. Axtarış orta hesabla O(1)-dir.

### 44. Equals dəyişəndə niyə GetHashCode da dəyişir?

Bərabər obyektlərin hash kodları eyni olmalıdır. Əks halda kolleksiya açarı tapa bilməyə bilər.

### 45. HashSet nə üçündür?

Unikal elementlər saxlamaq və mövcudluğu tez yoxlamaq üçün.

### 46. Stack və Queue fərqi nədir?

Stack son daxil olanı birinci çıxarır (LIFO). Queue ilk daxil olanı birinci çıxarır (FIFO).

### 47. Delegate nədir?

Müəyyən imzaya uyğun metodlara tip təhlükəsiz istinaddır.

### 48. Func, Action və Predicate nədir?

Func nəticə qaytarır, Action nəticə qaytarmır, Predicate bir arqument alıb bool qaytarır.

### 49. Event nədir?

Abunəçilərə hadisə barədə məlumat vermək mexanizmidir. Kənar siniflər abunə ola və abunəlikdən çıxa bilir.

### 50. Lambda nədir?

`x => x.Price > 0` kimi anonim funksiyadır.

### 51. IEnumerable və IQueryable fərqi nədir?

IEnumerable ardıcıl oxuma verir. IQueryable sorğunu ifadə ağacı ilə provayderə ötürə bilir, məsələn EF Core onu SQL-ə çevirir.

### 52. Deferred execution nədir?

Sorğu nəticələr oxunana qədər icra olunmur. Təkrar oxuma sorğunu təkrar işlədə bilər.

### 53. Select və SelectMany fərqi nədir?

Select elementləri çevirir. SelectMany hər elementdən alınan kolleksiyaları bir ardıcıllıqda birləşdirir.

### 54. FirstOrDefault və SingleOrDefault fərqi nədir?

Boş nəticədə hər ikisi default qaytarır. Birdən çox uyğunluqda SingleOrDefault xəta verir.

### 55. Mövcudluğu yoxlamaq üçün niyə Any seçilir?

İlk uyğun elementi tapanda dayana bilər. EF Core onu çox vaxt EXISTS kimi icra edir.

### 56. Garbage Collector nə edir?

Artıq əlçatan olmayan managed obyektlərin yaddaşını geri qaytarır.

### 57. IDisposable və using nə üçündür?

using blokdan çıxarkən Dispose çağırır və fayl, bağlantı kimi resursların vaxtında buraxılmasına kömək edir.

### 58. `throw;` və `throw ex;` fərqi nədir?

catch daxilində throw ilkin stack trace-i saxlayır. throw ex xəta izini yenidən atıldığı yerdən başladır.

### 59. AsNoTracking nə edir?

EF Core nəticələri dəyişiklik izləyicisinə əlavə etmir. Yalnız oxuma sorğularında faydalıdır.

### 60. N+1 problemi nədir?

Bir əsas sorğudan sonra hər nəticə üçün ayrıca sorğu işləyir. Uyğun projection və ya Include bunu azalda bilər.


## SQL Server və sorğular

### 61. SQL və SQL Server fərqi nədir?

SQL sorğu dilidir. SQL Server Microsoft-un T-SQL dəstəkləyən verilənlər bazası sistemidir.

### 62. Primary Key nədir?

Hər sətri unikal müəyyən edən və null qəbul etməyən açardır.

### 63. Foreign Key nədir?

Eyni və ya başqa cədvəldəki unikal açara istinad edərək əlaqə bütövlüyünü qoruyur.

### 64. Primary Key və UNIQUE fərqi nədir?

Cədvəldə bir Primary Key, bir neçə UNIQUE ola bilər. SQL Server-də adi tək sütunlu UNIQUE bir null qəbul edir.

### 65. Composite Key nədir?

Bir neçə sütunun birlikdə yaratdığı açardır. Məsələn, StudentId və CourseId cütü.

### 66. IDENTITY nədir?

Yeni sətrə avtomatik ədədi dəyər verir. Boşluqsuz və ya unikal ardıcıllığa ayrıca zəmanət vermir.

### 67. NULL necə yoxlanılır?

`IS NULL` və `IS NOT NULL` ilə.

### 68. COUNT(*) və COUNT(Price) fərqi nədir?

Birincisi bütün sətirləri, ikincisi Price dəyəri null olmayan sətirləri sayır.

### 69. WHERE və HAVING fərqi nədir?

WHERE qruplaşdırmadan əvvəl sətirləri, HAVING qruplaşdırmadan sonra qrupları süzür.

### 70. Hər tədbirə neçə bilet ayrıldığını necə taparsan?

`SELECT EventId, SUM(TicketCount) FROM Bookings WHERE Status <> 'Cancelled' GROUP BY EventId;`

### 71. ORDER BY olmadan sıra sabitdirmi?

Xeyr. Sabit sıra üçün eyni dəyərləri unikal sütunla ayır, məsələn `ORDER BY Price, Id`.

### 72. INNER JOIN nə qaytarır?

Hər iki tərəfdə şərtə uyğun gələn sətir cütlərini.

### 73. LEFT JOIN nə qaytarır?

Bütün sol sətirləri saxlayır. Uyğunluq yoxdursa sağ tərəfin sütunları null olur.

### 74. LEFT JOIN-dən sonra niyə sətirlər itə bilər?

Sağ cədvələ aid `WHERE b.Status = 'Confirmed'` şərti null sətirləri çıxarır. Sol sətirləri qorumaq üçün filtri ON hissəsinə yaz.

### 75. RIGHT JOIN və FULL OUTER JOIN fərqi nədir?

RIGHT sağ tərəfin bütün sətirlərini, FULL hər iki tərəfin uyğunluğu olmayan sətirlərini də saxlayır.

### 76. CROSS JOIN nədir?

Hər sol sətri hər sağ sətirlə cütləşdirir. 3 və 4 sətirdən 12 nəticə alınır.

### 77. UNION və UNION ALL fərqi nədir?

UNION təkrar sətirləri çıxarır. UNION ALL onları saxlayır.

### 78. EXISTS nəyi yoxlayır?

Alt sorğunun ən azı bir sətir qaytarıb-qaytarmadığını.

### 79. Rezervasiyası olmayan istifadəçiləri necə taparsan?

`SELECT u.Id FROM Users u WHERE NOT EXISTS (SELECT 1 FROM Bookings b WHERE b.UserId = u.Id);`

### 80. DELETE, TRUNCATE və DROP fərqi nədir?

DELETE seçilmiş sətirləri silə bilər. TRUNCATE cədvəli boşaldır və identity sayğacını sıfırlayır. DROP cədvəlin özünü silir.


## SQL Server indeksləri və tranzaksiyalar

### 81. İndeks nədir?

Cədvəldə axtarışı sürətləndirə bilən məlumat strukturudur. Əlavə yer tutur və yazma xərcini artıra bilər.

### 82. Clustered index nədir?

Yarpaq səviyyəsində cədvəlin sətirlərini açar sırası ilə saxlayır. Cədvəldə ən çox bir belə indeks olur.

### 83. Nonclustered index nədir?

Açarları və sətirlərə istinadları ayrıca strukturda saxlayır. Cədvəldə bir neçə belə indeks ola bilər.

### 84. İndeks nəticənin sırasına zəmanət verirmi?

Xeyr. Sıra vacibdirsə, ORDER BY yaz.

### 85. Composite index nədir?

Bir neçə sütundan ibarət indeksdir. (EventId, UserId) indeksi EventId üzrə axtarış üçün də əlverişlidir.

### 86. Covering index nədir?

Konkret sorğunun tələb etdiyi bütün sütunları ehtiva edən indeksdir.

### 87. INCLUDE nə üçündür?

Əlavə sütunları indeksin açarına daxil etmədən yarpaq səviyyəsində saxlayır.

### 88. Index Seek və Scan nə ilə fərqlənir?

Seek açara görə uyğun hissəyə keçir. Scan indeksin bir hissəsini və ya hamısını ardıcıl oxuyur.

### 89. Execution plan nəyi göstərir?

SQL Server-in məlumatı hansı əməliyyatlarla oxuduğunu, birləşdirdiyini və emal etdiyini göstərir.

### 90. ROW_NUMBER və DENSE_RANK fərqi nədir?

ROW_NUMBER hər sətrə ayrı nömrə verir. DENSE_RANK bərabər qiymətlərə eyni sıra verir və nömrə atlamır.

### 91. İkinci ən yüksək fərqli maaşı necə taparsan?

`SELECT MAX(Salary) FROM Employees WHERE Salary < (SELECT MAX(Salary) FROM Employees);`

### 92. Tranzaksiya nədir?

Bir neçə əməliyyatı vahid iş kimi idarə edir. Məsələn, rezervasiya yaratmaq və boş yer sayını azaltmaq birlikdə təsdiqlənir.

### 93. COMMIT və ROLLBACK nə edir?

COMMIT tranzaksiyanı təsdiqləyir. ROLLBACK təsdiqlənməmiş dəyişiklikləri geri qaytarır.

### 94. ACID nə deməkdir?

Atomiklik, ardıcıllıq, izolyasiya və davamlılıq. Bunlar etibarlı tranzaksiyanın dörd xüsusiyyətidir.

### 95. Dirty read nədir?

Başqa tranzaksiyanın hələ təsdiqləmədiyi məlumatı oxumaqdır.

### 96. Non-repeatable read nədir?

Eyni tranzaksiyada bir sətri təkrar oxuyanda başqa tranzaksiyanın dəyişikliklərinə görə fərqli nəticə almaqdır.

### 97. Phantom read nədir?

Eyni tranzaksiyada sorğunu təkrarlayanda şərtə uyğun sətirlər çoxluğunun başqa tranzaksiya üzündən dəyişməsidir.

### 98. İki nəfərin eyni tədbirdə eyni oturacağı tutmasının qarşısını necə alarsan?

Hər sətir aktiv rezervasiyadırsa, (EventId, SeatId) üçün UNIQUE məhdudiyyəti qoyaram. Ləğvlər saxlanırsa, yalnız aktiv sətirlərə unikal indeks yaradaram.

### 99. Son boş yeri iki sorğu eyni anda istəsə, nə edərsən?

`UPDATE Events SET Seats = Seats - 1 WHERE Id = @id AND Seats > 0;` Yalnız bir sətir dəyişibsə, eyni tranzaksiyada rezervasiya yaradaram.

### 100. SQL Server deadlock zamanı nə edir?

Tranzaksiyalardan birini seçib geri qaytarır və 1205 xətası verir. Təhlükəsizdirsə, tətbiq qısa fasilədən sonra bütün tranzaksiyanı yenidən sınaya bilər.


## C# ilə asinxron proqramlaşdırma və sinxronizasiya

### 101. Thread nədir?

Proses daxilində əmrləri icra edən axındır.

### 102. Task nədir?

Əməliyyatın tamamlanmasını, nəticəsini və ya xətasını təmsil edir. Hər Task üçün ayrıca thread yaranmır.

### 103. async və await necə işləyir?

async metodda await işlətməyə imkan verir. Gözlənilən əməliyyat bitməyibsə, await axını bloklamadan idarəni çağıran koda qaytarır.

### 104. Thread.Sleep və Task.Delay fərqi nədir?

Thread.Sleep axını bloklayır. await Task.Delay gözləmə müddətində axını sərbəst buraxır.

### 105. Task.WhenAll nə edir?

Verilən bütün tapşırıqlar başa çatanda tamamlanan bir Task qaytarır.

### 106. CancellationToken nə üçündür?

Ləğv istəyini əməliyyata ötürür. Əməliyyat həmin siqnala reaksiya verməlidir.

### 107. Race condition nədir?

Nəticənin paralel əməliyyatların icra ardıcıllığından asılı olmasıdır.

### 108. Niyə count++ zamanı artım itə bilər?

İki axın eyni köhnə dəyəri oxuyub eyni nəticəni yaza bilər. Məsələn, 5 iki dəfə artırılsa da 6 qala bilər.

### 109. Interlocked nə üçündür?

`Interlocked.Increment(ref count);` sayğacı atomik artırır.

### 110. Kritik bölmə nədir?

Ortaq resursla işləyən və eyni vaxtda girişə nəzarət tələb edən kod hissəsidir.

### 111. lock necə işləyir?

Eyni kilid obyektindən istifadə edən axınlardan yalnız biri həmin anda qorunan bölməyə daxil olur.

### 112. Monitor nədir?

Obyekt üzərində qarşılıqlı istisna və axınlar arasında siqnallaşma təmin edən .NET sinfidir.

### 113. Monitor.Enter çağırışından sonra niyə finally lazımdır?

Kilid alınıbsa, xəta baş verdikdə də Monitor.Exit ilə onu buraxmaq üçün.

### 114. Monitor.Wait və Pulse nə edir?

Wait kilidi buraxıb gözləyir. Pulse bir gözləyən axına siqnal verir. Həmin axın davam etmək üçün kilidi yenidən almalıdır.

### 115. Semaphore nədir?

Eyni anda resursa daxil ola bilən əməliyyatların sayını icazələrlə məhdudlaşdırır.

### 116. SemaphoreSlim nə zaman uyğundur?

Bir tətbiq daxilində paralel əməliyyatların sayını məhdudlaşdıranda. WaitAsync ilə asinxron gözləməni dəstəkləyir.

### 117. Eyni anda ən çox üç sorğuya necə icazə verərsən?

Ortaq `new SemaphoreSlim(3, 3)` yaradaram. `await gate.WaitAsync();` uğurla bitdikdən sonra işi try daxilində görüb finally blokunda `gate.Release();` çağıraram.

### 118. lock daxilində await yazmaq olarmı?

Xeyr. Asinxron kritik bölmə üçün bir icazəli SemaphoreSlim istifadə etmək olar.

### 119. Deadlock necə yaranır?

Birinci axın A kilidini saxlayıb B-ni gözləyir. İkinci axın B-ni saxlayıb A-nı gözləyir. Heç biri davam edə bilmir.

### 120. Bu deadlock-un qarşısını necə alarsan?

Bütün axınlarda kilidləri eyni ardıcıllıqla alaram. Məsələn, hər axın əvvəl A-nı, sonra B-ni alarsa, dairəvi gözləmə yaranmaz.

