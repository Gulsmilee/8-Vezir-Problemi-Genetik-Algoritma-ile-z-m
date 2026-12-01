# 8 Vezir Problemi — Genetik Algoritma Matematiksel Çözüm Dokümanı

Bu belge, 8 x 8'lik bir satranç tahtasında **8 vezirin** birbirini yatay, dikey veya çapraz tehdit etmeyecek şekilde yerleştirilmesini amaçlayan **permütasyon tabanlı Genetik Algoritma (GA)** yaklaşımının adım adım matematiksel modelini ve **çözülmüş bir durum (C(X\*) = 0) üzerinden yapılmış sayısal işlemlerini** sunar.

---

## 1. Kromozom (Permütasyon) Tanımı — Neden Yapılır?

### Neden Bu Yöntem Seçilir?

8 x 8'lik bir satranç tahtasında 64 kare vardır. Her kare için ayrı karar vermek veya rastgele satır/sütun seçmek; aynı satırda ya da aynı sütunda birden fazla vezir bulunması gibi geçersiz durumlar üretir ve arama uzayını gereksiz yere büyütür.

Bunun yerine, her satır ve her sütunda **yalnızca bir vezir** bulunacak şekilde 1'den 8'e kadar olan tam sayıların **tekrarsız** bir dizilimi (permütasyonu) kromozom olarak tanımlanır. Böylece:

- **Yatay çakışma ihtimali sıfırlanır** (her sütunda tek bir satır değeri vardır).
- **Dikey çakışma ihtimali sıfırlanır** (1–8 sayıları tekrarlanmadığı için hiçbir satırda ikinci bir vezir olamaz).

### Kullanılan Matematiksel Gösterim

Bir birey (kromozom) 8 elemanlı bir vektör olarak yazılır:

$$X = [x_0, x_1, x_2, x_3, x_4, x_5, x_6, x_7], \quad x_i \in \{1, 2, 3, 4, 5, 6, 7, 8\}$$

- **İndis (i):** Vezirin bulunduğu **sütun** (0–7, yani a–h sütunlarına karşılık gelir).
- **Değer (x_i):** i. sütundaki vezirin bulunduğu **satır** (1–8).

---

## 2. Çapraz Çakışma Kuralı ve Ceza Fonksiyonu — Hangi Formül Kullanılır?

### Neden Yalnızca Çapraz Kontrol Edilir?

Permütasyon yapısı sayesinde satır ve sütun çakışmaları zaten engellenmiştir. Dolayısıyla iki vezir (i, x_i) ve (j, x_j) (0 <= i < j <= 7) yalnızca **aynı çapraz üzerinde** bulunduklarında birbirini tehdit eder.

### Çapraz Çakışma Formülü

İki kare arasındaki satır farkının mutlak değeri ile sütun farkının mutlak değeri eşitse, bu iki kare aynı çaprazdadır:

$$|i - j| = |x_i - x_j|$$

İki vezir (i, j) arasındaki çakışma göstergesi c\_{ij} şu parçalı fonksiyonla ifade edilir:

$$c_{ij} = \begin{cases} 1, & |i - j| = |x_i - x_j| \text{ ise} \\ 0, & |i - j| \neq |x_i - x_j| \text{ ise} \end{cases}$$

### Toplam Çift Sayısı ve Ceza Fonksiyonu C(X)

8 vezirden seçilebilecek sıralı olmayan tüm ikili çiftlerin sayısı kombinasyon formülüyle bulunur:

$$\binom{8}{2} = \frac{8!}{2!(8-2)!} = \frac{8 \times 7}{2} = 28 \text{ çift}$$

Kromozom X'in **toplam ceza değeri C(X)**, tüm ikili çiftlerin çakışma göstergelerinin toplamıdır:

$$C(X) = \sum_{i=0}^{6} \sum_{j=i+1}^{7} c_{ij}$$

- **Çözülmüş durum koşulu:** Hiçbir vezir birbirini tehdit etmiyorsa tüm c\_{ij} = 0 olur ve C(X) = 0 elde edilir.
- **Uygunluk (fitness) karşılığı (isteğe bağlı):** f(X) = 28 - C(X); tam çözümde f(X) = 28'dir.

---

## 3. Çözülmüş Durum Üzerinden Adım Adım Matematiksel Hesaplama

Çözülmüş kromozom olarak şu dizilimi ele alalım:

$$X^* = [4, 2, 7, 3, 6, 8, 1, 5]$$

### Adım 3.1: Vezir Koordinatlarının Çıkarılması (i, x_i)

- i = 0 -> (0, 4)
- i = 1 -> (1, 2)
- i = 2 -> (2, 7)
- i = 3 -> (3, 3)
- i = 4 -> (4, 6)
- i = 5 -> (5, 8)
- i = 6 -> (6, 1)
- i = 7 -> (7, 5)

### Adım 3.2: Tüm 28 Çift İçin Çapraz Kontrolü

Her (i, j) çifti için |i - j| ve |x_i - x_j| hesaplanır:

- **i = 0 için (0, 4):**
  - j = 1 (1, 2): |0 - 1| = 1, |4 - 2| = 2 -> 1 != 2 -> c\_{0,1} = 0
  - j = 2 (2, 7): |0 - 2| = 2, |4 - 7| = 3 -> 2 != 3 -> c\_{0,2} = 0
  - j = 3 (3, 3): |0 - 3| = 3, |4 - 3| = 1 -> 3 != 1 -> c\_{0,3} = 0
  - j = 4 (4, 6): |0 - 4| = 4, |4 - 6| = 2 -> 4 != 2 -> c\_{0,4} = 0
  - j = 5 (5, 8): |0 - 5| = 5, |4 - 8| = 4 -> 5 != 4 -> c\_{0,5} = 0
  - j = 6 (6, 1): |0 - 6| = 6, |4 - 1| = 3 -> 6 != 3 -> c\_{0,6} = 0
  - j = 7 (7, 5): |0 - 7| = 7, |4 - 5| = 1 -> 7 != 1 -> c\_{0,7} = 0

- **i = 1 için (1, 2):**
  - j = 2 (2, 7): |1 - 2| = 1, |2 - 7| = 5 -> 1 != 5 -> c\_{1,2} = 0
  - j = 3 (3, 3): |1 - 3| = 2, |2 - 3| = 1 -> 2 != 1 -> c\_{1,3} = 0
  - j = 4 (4, 6): |1 - 4| = 3, |2 - 6| = 4 -> 3 != 4 -> c\_{1,4} = 0
  - j = 5 (5, 8): |1 - 5| = 4, |2 - 8| = 6 -> 4 != 6 -> c\_{1,5} = 0
  - j = 6 (6, 1): |1 - 6| = 5, |2 - 1| = 1 -> 5 != 1 -> c\_{1,6} = 0
  - j = 7 (7, 5): |1 - 7| = 6, |2 - 5| = 3 -> 6 != 3 -> c\_{1,7} = 0

- **i = 2 için (2, 7):**
  - j = 3 (3, 3): |2 - 3| = 1, |7 - 3| = 4 -> 1 != 4 -> c\_{2,3} = 0
  - j = 4 (4, 6): |2 - 4| = 2, |7 - 6| = 1 -> 2 != 1 -> c\_{2,4} = 0
  - j = 5 (5, 8): |2 - 5| = 3, |7 - 8| = 1 -> 3 != 1 -> c\_{2,5} = 0
  - j = 6 (6, 1): |2 - 6| = 4, |7 - 1| = 6 -> 4 != 6 -> c\_{2,6} = 0
  - j = 7 (7, 5): |2 - 7| = 5, |7 - 5| = 2 -> 5 != 2 -> c\_{2,7} = 0

- **i = 3 için (3, 3):**
  - j = 4 (4, 6): |3 - 4| = 1, |3 - 6| = 3 -> 1 != 3 -> c\_{3,4} = 0
  - j = 5 (5, 8): |3 - 5| = 2, |3 - 8| = 5 -> 2 != 5 -> c\_{3,5} = 0
  - j = 6 (6, 1): |3 - 6| = 3, |3 - 1| = 2 -> 3 != 2 -> c\_{3,6} = 0
  - j = 7 (7, 5): |3 - 7| = 4, |3 - 5| = 2 -> 4 != 2 -> c\_{3,7} = 0

- **i = 4 için (4, 6):**
  - j = 5 (5, 8): |4 - 5| = 1, |6 - 8| = 2 -> 1 != 2 -> c\_{4,5} = 0
  - j = 6 (6, 1): |4 - 6| = 2, |6 - 1| = 5 -> 2 != 5 -> c\_{4,6} = 0
  - j = 7 (7, 5): |4 - 7| = 3, |6 - 5| = 1 -> 3 != 1 -> c\_{4,7} = 0

- **i = 5 için (5, 8):**
  - j = 6 (6, 1): |5 - 6| = 1, |8 - 1| = 7 -> 1 != 7 -> c\_{5,6} = 0
  - j = 7 (7, 5): |5 - 7| = 2, |8 - 5| = 3 -> 2 != 3 -> c\_{5,7} = 0

- **i = 6 için (6, 1):**
  - j = 7 (7, 5): |6 - 7| = 1, |1 - 5| = 4 -> 1 != 4 -> c\_{6,7} = 0

### Adım 3.3: Toplam Ceza ve Çözüm Doğrulaması

$$C(X^*) = \sum_{i=0}^{6} \sum_{j=i+1}^{7} c_{ij} = 0$$

- Toplam çakışma sayısı **0** olduğu için X\* = [4, 2, 7, 3, 6, 8, 1, 5] **geçerli ve çözülmüş bir durumdur**.

---

## 4. Genetik Operatörlerin Matematiksel İşleyişi — Neden ve Nasıl Kullanılır?

### 4.1. Çaprazlama — Order Crossover (OX1)

- **Neden kullanılır?** İki permütasyon dizisi klasik yöntemle kesilip birleştirilirse bazı sayılar tekrarlanır, bazıları eksilir ve geçersiz bir dizilim oluşur. **OX1**, seçilen alt diziyi koruyup kalan elemanları diğer ebeveynden sırayla alarak tekrarsızlık özelliğini korur.
- **İşleyiş:**
  1. İki kesim noktası a ve b seçilir (0 <= a < b <= 7).
  2. P_1'in [a:b) aralığındaki elemanlar çocuğa aynı konumlarda aktarılır.
  3. P_2'deki elemanlar soldan sağa taranır; çocukta henüz yer almayanlar boşluklara sırayla yazılır.

**Sayısal örnek (a = 2, b = 5):**

- P_1 = [1, 3, 5, 7, 2, 4, 6, 8]
- P_2 = [8, 6, 4, 2, 7, 5, 3, 1]
- Sabitlenen kısım: [_, _, 5, 7, 2, _, _, _]
- P_2'den kalan sıradaki elemanlar (5, 7, 2 atlanır): [8, 6, 4, 3, 1]
- Elde edilen çocuk:

$$\text{Çocuk} = [8, 6, 5, 7, 2, 4, 3, 1]$$

### 4.2. Mutasyon (swap ve insert)

- **Neden kullanılır?** Popülasyonun belirli dizilimlere takılı kalmasını (yerel minimum) önlemek ve yeni permütasyon kombinasyonları üreterek çözümü (C(X) = 0) aramaya devam etmek için uygulanır.
- **İşleyiş:**
  - **Yer değiştirme (swap):** Rastgele seçilen iki indis i ve j için x_i ile x_j değerleri yer değiştirir.
  - **Araya ekleme (insert):** i. indisteki eleman çıkarılır ve j. konuma yerleştirilir.

### 4.3. Elitist Yer Değiştirme Kuralı

- **Neden kullanılır?** Bulunan iyi dizilimlerin rastgele işlemlerle kaybolmasını engellemek için yeni çocuk yalnızca popülasyondaki en kötü bireye eşit veya ondan daha düşük cezaya sahipse kabul edilir:

$$C(\text{Çocuk}) \le C(X_{\text{kötü}}) \implies X_{\text{kötü}} \leftarrow \text{Çocuk}$$
