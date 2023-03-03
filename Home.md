# Python öğrenirken karşılaştığım sorunlar ve çözümleri

Merhaba,

https://www.btkakademi.gov.tr/ üzerinden Python öğrenmeye başladım.

Kurs sırasında takıldığım yerler için hem kendime bir not, hem de sizlere bir not olması için buradan karşılaştığım sorunları paylaşıyorum.

Bu arada Python için bilgisayara kurduğum editör Visual Studio Code.

https://code.visualstudio.com/ adresinden indirebilirsiniz.

## ModuleNotFoundError: No module named ‘requests Hatası

**Python öğrenirken requests modülünü yüklediğim halde modül bulunamadı hatası alıyordum.**

Normal de Terminal penceresinde pip install requests dediğimizde modülün çalışması gerekiyor ama bende öyle olmadı.

Eğer sizde ModuleNotFoundError: No module named ‘requests’ hatası alıyorsanız sırasıyla request modülünü böyle yükleyin.

sırasıyla terminal penceresinde

* **pip install requests**
* **pip3 install requests**
* **python -m pip install requests**
* **python3 -m pip install requests**

**yazıp tek tek install yaptığınızda sorun çözülüyor.**

## Beautiful Soup ve bs4 hatası

Beautiful Soup’ta ve bs4′ te de aynı benzer hata ile karşılaştım. 
Yine bunu da kurarken Terminal penceresine sırasıyla;

* **pip install beautifulsoup4**
* **pip install bs4**
* **python3 -m pip install beautifulsoup4**
* **python3 -m pip install bs4**

yazıp tek tek install yaptığınızda sorun çözülüyor.
**Bundan dolayı ben artık tüm install'ları bu şekilde yapıyorum. Yoksa hepsinde aynı sorun oluyor.**

# **## Find Element yeni API kullanımı**

Sadık bey kursta eski API ile Find Element kullanımını anlatmış. 
O nedenle hiçbir örnek çalışmıyor.
Kodların çalışması için yeni API yazılım formatında yazılması gerekiyor.
Aşağıdaki tabloda eski ve yeni API yazılım şekilleri gösteriliyor.

![image](https://user-images.githubusercontent.com/126769998/222397806-1f54bc77-8cfd-49d1-bd8d-c89c5f943f70.png)

Kaynak : https://pythoninoffice.com/fixing-attributeerror-webdriver-object-has-no-attribute-find_element_by_xpath/



Örneğin:
Yeni API formatında;
**emailInput = self.browser.find_element(By.NAME, “username”)** şeklinde yazıyormuşuz.

Böyle yazdım ama kodu çalıştırınca yine hata mesajı aldım. 

**By kelimesini bir türlü tanımıyordu.**

Bunu tam 2 gün araştırdım da bulabildim.

Yeni API kullanımının çalışması için **mutlaka, "By"'ın da import edilmesi gerekliymiş.**


# from selenium.webdriver.common.by import By

bu satırı yukarı eklemezseniz Find Element yeni API kesinlikle çalışmıyor.

***
## **Authentication plugin 'caching_sha2_password' is not supported HATASI**

![image](https://user-images.githubusercontent.com/126769998/222655594-1149ba34-bb36-41bb-ae1a-e25a6a226ebc.png)

SQL SERVER kurulumu yaparken hocamız, bu aşamada üstteki resimdeki RECOMMENDED seçeneği ile server kurulumunu yaptırdı.
Ama örnekteki gibi kodlama yapıp çalıştırdığımda bir türlü server bağlantısı kuramadım. 

Devamlı,

### **Authentication plugin 'caching_sha2_password' is not supported**

hatası aldım. 
Araştırınca bu hatanın giderilmesi için kurulum sırasında alttaki seçeneğin işaretlenerek kurulması ile ve bağlantı için yazılan kısıma
    **auth_plugin="mysql_native_password"**
yazılması ile bağlantı sağlayabildim.
Eğer sizlerde bağlantı kuramıyorsanız bu yöntemi deneyin. Connection bağlantısını aşağıdaki şekilde yazın.

***

**connection = mysql.connector.connect(**
      **host="localhost",**
      **user="root",**
      **password="yazığınız parola",**
      **database="database ismi",**
      **auth_plugin="mysql_native_password"**
  **)**

***

Bu çözümü de bu videodan buldum. İzleyerek sizde kurulumu tekrar yapabilirsiniz.
Kaynak video : https://www.youtube.com/watch?v=O6Vd-Q3SEbg



Yine bir hata ile karşılatıkça buradan çözümünü ve nasıl bulduğumu paylaşmaya çalışacağım...

Kolay gelsin... 

(Son Güncelleme 03.03.2023 11:12)



