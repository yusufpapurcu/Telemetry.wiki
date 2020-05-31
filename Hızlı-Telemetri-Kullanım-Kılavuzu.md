**Telemtri Wikisine Hoş Geldiniz !**

Bu sayfada depoyu derlemek ve çalıştırmak hakkında bilgiler bulacaksınız.

**Gereksinimler**

Çalıştırmak için ihtiyacınız olan tek şey [Docker](https://www.docker.com/) ve [Git](git-scm.com).

**Kurlum ve Çalıştırma**

İlk önce `git clone https://github.com/yusufpapurcu/Telemetry.git` ile depoyu sisteme indiriyoruz.

İndirdiğimiz klasöre `cd Telemetry` ile giriyoruz.

Ardından `docker build -t telempack . -f Dockerfile` komutu ile telempack isimli docker imajımızı oluşturuyoruz.

Derleme hatasız gerçekleştiyse (Çıktının renklendirilmesi hata olduğu anlamına gelmez) `docker-compose up` ile çalıştırabiliriz.

Bu şekilde veritabanına kadar her şeyi ile bizim sistemimizde çalışan bir telemetri çıkarmış olduk.