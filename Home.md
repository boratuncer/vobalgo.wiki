
## Label Kullanım Senaryosu

Sistemde dört tip "issue" kullanıyoruz, "algo, bug, question, task". Bunların kullanım şekli aşağıdaki gibidir.
* **algo :** Geliştirme yapılan algoritmalar için kullanılıyor
* **question :** Denemesi yapılacak algoritmalar önce bu label ile belirleniyor, kabul görür ve geliştirmesi yapılacaksa "algo" label'ını alıyor
* **bug :** Programda oluşan hataları belirtmek için kullanılıyor
* **task :** Programda yapılması istenen kod güncellemeleri, istekler için kullanılıyor.


Ayrıca yuarıda belirtilen label'lara ek olarak issue tiplerinin durumunu belirtmek için aşağıdaki label'lar var:
* **implemented :** issue tiplerinin kod içinde gerçeklendiğini belirlemek amacıyla kullanılıyor.
* **epic :** Kod içinde gerçeklenemeyen, daha çözüm bulamadığımız algoritmaları belirtmek amacıyla kullanılıyor.


Örneğin yeni bir algoritma için fikrimiz varsa bunun ticket'ını girip önce "**question**" label'ını atıyoruz. Bu fikir gelişip, uygulanabilir bir hale geldiğinde "**algo**" label'ını atıyoruz. Eğer uygulanabilir bir algoritma bulamazsak daha sonra tekrar incelemek için "**epic**" label'ını atıyoruz.

"**algo**" label'ını almış bir issue kod içinde gerçeklendiğinde "**implemented**" label'ını atıyoruz.

## Yararlı Filitreler

Epic'leri listelemek için : (is:issue label:epic)