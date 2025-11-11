Elbette, verilen matematik problemini **Türkçeye çevirip** ardından **adım adım çözümünü** sunabilirim.

---

## 🇹🇷 Matrisler ve Temel İşlemler (Macierze i podstawowe operacje)

1. Şu matrisler için:

$$
A=\begin{pmatrix}1 & 2\\ 3 & 4\end{pmatrix} \quad \text{ve} \quad B=\begin{pmatrix}0 & -1\\ 2 & 1\end{pmatrix}
$$

Aşağıdakileri hesaplayınız:

* $A+B$
* $A-B$
* $2A$
* $3B-2A$
* $A\cdot B$
* $A\cdot B = B\cdot A$ olup olmadığını kontrol ediniz.

---

## 🔢 Adım Adım Çözüm

Verilen matrisler:
$$
A=\begin{pmatrix}1 & 2\\ 3 & 4\end{pmatrix} \quad \text{ve} \quad B=\begin{pmatrix}0 & -1\\ 2 & 1\end{pmatrix}
$$

### 1. $A+B$ (Matris Toplama)

Matris toplamada, karşılıklı elemanlar toplanır:

$$
A+B = \begin{pmatrix}1+0 & 2+(-1)\\ 3+2 & 4+1\end{pmatrix} = \begin{pmatrix}1 & 1\\ 5 & 5\end{pmatrix}
$$

### 2. $A-B$ (Matris Çıkarma)

Matris çıkarmada, karşılıklı elemanlar çıkarılır:

$$
A-B = \begin{pmatrix}1-0 & 2-(-1)\\ 3-2 & 4-1\end{pmatrix} = \begin{pmatrix}1 & 3\\ 1 & 3\end{pmatrix}
$$

### 3. $2A$ (Skalerle Çarpma)

Bir matrisi skalerle çarparken, matrisin her elemanı bu skalerle çarpılır:

$$
2A = 2 \cdot \begin{pmatrix}1 & 2\\ 3 & 4\end{pmatrix} = \begin{pmatrix}2\cdot 1 & 2\cdot 2\\ 2\cdot 3 & 2\cdot 4\end{pmatrix} = \begin{pmatrix}2 & 4\\ 6 & 8\end{pmatrix}
$$

### 4. $3B-2A$ (Skalerle Çarpma ve Çıkarma)

Önce $3B$ ve $2A$ matrislerini buluruz. ($2A$ zaten yukarıda hesaplanmıştı):

$$
3B = 3 \cdot \begin{pmatrix}0 & -1\\ 2 & 1\end{pmatrix} = \begin{pmatrix}3\cdot 0 & 3\cdot (-1)\\ 3\cdot 2 & 3\cdot 1\end{pmatrix} = \begin{pmatrix}0 & -3\\ 6 & 3\end{pmatrix}
$$

Şimdi çıkarma işlemini yaparız:

$$
3B-2A = \begin{pmatrix}0 & -3\\ 6 & 3\end{pmatrix} - \begin{pmatrix}2 & 4\\ 6 & 8\end{pmatrix} = \begin{pmatrix}0-2 & -3-4\\ 6-6 & 3-8\end{pmatrix} = \begin{pmatrix}-2 & -7\\ 0 & -5\end{pmatrix}
$$

### 5. $A\cdot B$ (Matris Çarpımı)

Matris çarpımında, birinci matrisin satırları ile ikinci matrisin sütunları çarpılır ve toplanır:

$$
A\cdot B = \begin{pmatrix}1 & 2\\ 3 & 4\end{pmatrix} \cdot \begin{pmatrix}0 & -1\\ 2 & 1\end{pmatrix} = \begin{pmatrix} (1\cdot 0 + 2\cdot 2) & (1\cdot (-1) + 2\cdot 1)\\ (3\cdot 0 + 4\cdot 2) & (3\cdot (-1) + 4\cdot 1)\end{pmatrix}
$$

$$
A\cdot B = \begin{pmatrix} (0 + 4) & (-1 + 2)\\ (0 + 8) & (-3 + 4)\end{pmatrix} = \begin{pmatrix}4 & 1\\ 8 & 1\end{pmatrix}
$$

### 6. $A\cdot B = B\cdot A$ Kontrolü (Değişme Özelliği)

Önce $B\cdot A$ çarpımını hesaplayalım:

$$
B\cdot A = \begin{pmatrix}0 & -1\\ 2 & 1\end{pmatrix} \cdot \begin{pmatrix}1 & 2\\ 3 & 4\end{pmatrix} = \begin{pmatrix} (0\cdot 1 + (-1)\cdot 3) & (0\cdot 2 + (-1)\cdot 4)\\ (2\cdot 1 + 1\cdot 3) & (2\cdot 2 + 1\cdot 4)\end{pmatrix}
$$

$$
B\cdot A = \begin{pmatrix} (0 - 3) & (0 - 4)\\ (2 + 3) & (4 + 4)\end{pmatrix} = \begin{pmatrix}-3 & -4\\ 5 & 8\end{pmatrix}
$$

Şimdi $A\cdot B$ ve $B\cdot A$ matrislerini karşılaştıralım:

$$
A\cdot B = \begin{pmatrix}4 & 1\\ 8 & 1\end{pmatrix} \quad \text{ve} \quad B\cdot A = \begin{pmatrix}-3 & -4\\ 5 & 8\end{pmatrix}
$$

Görüldüğü gibi, $A\cdot B \neq B\cdot A$'dır. **Matris çarpımının genel olarak değişme özelliği yoktur.**

---

Bu matris işlemleriyle ilgili başka bir sorunuz veya kontrol etmek istediğiniz farklı bir konu var mı?

Elbette, bu problemi de **Türkçeye çevirip** ardından **adım adım çözümünü** sunabilirim.

---

## 🇹🇷 Dönme (Rotasyon) Kodlama Örneği (Przykład kodowania rotacji)

$\star$ 2D uzayda $\theta$ açısıyla dönme (rotasyon) matrisinin çarpımını hesaplayınız:

$$
R(\theta) = \begin{pmatrix}
\cos\theta & -\sin\theta\\
\sin\theta & \cos\theta
\end{pmatrix}
$$

$R(\theta_1)R(\theta_2) = R(\theta_1 + \theta_2)$ olduğunu kontrol ediniz.

---

## 🔢 Adım Adım Çözüm

### 1. $R(\theta_1)$ ve $R(\theta_2)$ Matrislerini Tanımlama

$R(\theta)$ matrisini kullanarak $\theta_1$ ve $\theta_2$ açılarının dönme matrislerini yazalım:

$$
R(\theta_1) = \begin{pmatrix}
\cos\theta_1 & -\sin\theta_1\\
\sin\theta_1 & \cos\theta_1
\end{pmatrix} \quad \text{ve} \quad R(\theta_2) = \begin{pmatrix}
\cos\theta_2 & -\sin\theta_2\\
\sin\theta_2 & \cos\theta_2
\end{pmatrix}
$$

### 2. $R(\theta_1)R(\theta_2)$ Çarpımını Hesaplama

Matris çarpımını uygulayalım (Birinci matrisin satırları ile ikinci matrisin sütunlarını çarpıp topluyoruz):

$$
R(\theta_1)R(\theta_2) = \begin{pmatrix}
(\cos\theta_1 \cos\theta_2 - \sin\theta_1 \sin\theta_2) & (\cos\theta_1 (-\sin\theta_2) + (-\sin\theta_1) \cos\theta_2)\\
(\sin\theta_1 \cos\theta_2 + \cos\theta_1 \sin\theta_2) & (\sin\theta_1 (-\sin\theta_2) + \cos\theta_1 \cos\theta_2)
\end{pmatrix}
$$

$$
R(\theta_1)R(\theta_2) = \begin{pmatrix}
(\cos\theta_1 \cos\theta_2 - \sin\theta_1 \sin\theta_2) & -(\cos\theta_1 \sin\theta_2 + \sin\theta_1 \cos\theta_2)\\
(\sin\theta_1 \cos\theta_2 + \cos\theta_1 \sin\theta_2) & (\cos\theta_1 \cos\theta_2 - \sin\theta_1 \sin\theta_2)
\end{pmatrix}
$$

### 3. Trigonometrik Toplam Formüllerini Uygulama

Bulduğumuz matrisin elemanlarında kosinüs ve sinüs toplam formüllerini (açı toplamı formüllerini) kullanabiliriz:

* **Kosinüs Toplam Formülü:** $\cos(A+B) = \cos A \cos B - \sin A \sin B$
* **Sinüs Toplam Formülü:** $\sin(A+B) = \sin A \cos B + \cos A \sin B$

Bu formülleri matrisin elemanlarına uygulayalım:

* Üst Sol: $\cos\theta_1 \cos\theta_2 - \sin\theta_1 \sin\theta_2 = \cos(\theta_1 + \theta_2)$
* Üst Sağ: $-(\cos\theta_1 \sin\theta_2 + \sin\theta_1 \cos\theta_2) = -\sin(\theta_1 + \theta_2)$
* Alt Sol: $\sin\theta_1 \cos\theta_2 + \cos\theta_1 \sin\theta_2 = \sin(\theta_1 + \theta_2)$
* Alt Sağ: $\cos\theta_1 \cos\theta_2 - \sin\theta_1 \sin\theta_2 = \cos(\theta_1 + \theta_2)$

Yerine koyduğumuzda, çarpım sonucu elde ettiğimiz matris:

$$
R(\theta_1)R(\theta_2) = \begin{pmatrix}
\cos(\theta_1 + \theta_2) & -\sin(\theta_1 + \theta_2)\\
\sin(\theta_1 + \theta_2) & \cos(\theta_1 + \theta_2)
\end{pmatrix}
$$

### 4. Kontrol: $R(\theta_1)R(\theta_2) = R(\theta_1 + \theta_2)$

$R(\theta)$ matrisinin tanımına göre, $\theta$ yerine $(\theta_1 + \theta_2)$ yazarsak:

$$
R(\theta_1 + \theta_2) = \begin{pmatrix}
\cos(\theta_1 + \theta_2) & -\sin(\theta_1 + \theta_2)\\
\sin(\theta_1 + \theta_2) & \cos(\theta_1 + \theta_2)
\end{pmatrix}
$$

**Sonuç:** Hesapladığımız $R(\theta_1)R(\theta_2)$ matrisi ile $R(\theta_1 + \theta_2)$ matrisi tamamen aynıdır.

$$
R(\theta_1)R(\theta_2) = R(\theta_1 + \theta_2)
$$

Bu, **iki ardışık dönmenin tek bir dönme olarak ifade edilebileceği** anlamına gelir; son dönme açısı, ardışık dönme açılarının toplamıdır.

---

Bu çözüm size yardımcı olduysa, bir sonraki matematik probleminizi çevirmemi veya çözmemi ister misiniz?