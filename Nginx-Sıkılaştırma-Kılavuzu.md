Bu dökümanda Ubuntu bir sistem üzerine kurulmuş Nginx HTTP sunucusunun güvenliğinin sağlanması için gerekli adımları ele alacağız. Repo'daki betiği kullanarak da bu dökümanda anlatılan sıkılaştırma adımlarının betiğin çalıştırıldığı sistemde doğru biçimde uygulanıp uygulanmadığını öğrenebilirsiniz.

Dökümanın yapısı;

1. [Nginx Kurulumu](#1-nginx-kurulumu)
2. [Nginx Sıkılaştırma Adımları](#2-nginx-s%C4%B1k%C4%B1la%C5%9Ft%C4%B1rma-ad%C4%B1mlar%C4%B1)
3. [Test Betiğinin Kullanımı](#3-test-beti%C4%9Finin-kullan%C4%B1m%C4%B1)

şeklindedir.

## 1. Nginx Kurulumu

Kurulumdan önce ve periyodik olarak sistemdeki bütün parçaları güncellemenin her zaman faydalı olacağını aklımızda bulundurarak 

`sudo apt-get update && sudo apt-get upgrade`

komutunu çalıştırarak güncellemeleri yapmış oluyoruz.

Bundan sonra Nginx kurulumumuz gayet basit:

`sudo apt-get install nginx`

Eğer zaten Nginx sisteminizde kuruluysa Nginx'i güncellemek için:

`sudo apt-get upgrade nginx`

komutunu çalıştırıyoruz.

## 2. Nginx Sıkılaştırma Adımları

### 2.1. Nginx `server_tokens` direktifini kapatmak

Sunucunun hakkında detaylı bilgi edinmek her zaman saldırganların işine yarar. Bu yüzden olabildiğince sunucumuz hakkında az bilgi vermek bizim açımızdan faydalıdır. Nginx'in varsayılan yapılandırmasında sürüm ve işletim sistemi hakkında bilgi `Server` HTTP başlığıyla cevapla beraber gönderilmektedir.

Bunu engellemek için `/etc/nginx/nginx.conf` dosyasına aşağıdaki eklemeyi yapmamız gereklidir.

	http {
	...
		server_tokens off;
	...

### 2.2. İstemci hata sayfalarını değiştirmek

İstemcilerden hatalı istek gelmesi halinde cevap olarak gönderilen `Unauthorized 401` veya `Forbidden 403` sayfaları saldırganlara sistem hakkında detaylı bilgiler sağlayabilir.

Bunun önüne geçmek için bütün bu sayfaları kısmen daha az bilgi vermek amacıyla `/etc/nginx/nginx.conf` dosyasında `Not Found 404` sayfasıyla aşağıdaki gibi değiştiriyoruz.

	http {
	...
		error_page 401 403 404 /404.html;
	...

Eğer hatalı istekler hakkında bilgi almak istiyorsanız bunlara dair bilgiyi `/var/log/nginx/error.log` dosyasında görebilirsiniz.

### 2.3. Buffer Overflow saldırılarına karşı önlem almak

Saldırganların yaygın olarak kullandığı yöntemlerden biri olan Buffer Overflow saldırılarına karşı aşağıdaki buffer boyutlarını limitleyici direktiflerin `/etc/nginx/nginx.conf` dosyasına konulması önerilir.

	http {
	...
		client_body_buffer_size 1k;
		client_header_buffer_size 1k;
	...

`client_body_buffer_size` istemciden gelecek isteklerin gövde kısmını tutacak olan buffer boyutunu kısıtlar, önerilen boyut 1 kilobyte'dır. Yalnızca ihtiyaca bağlı olarak artırılması gerekir.
`client_header_buffer_size` istemciden gelecek isteklerin başlık kısmını tutacak olan buffer boyutunu kısıtlar, önerilen boyut 1 kilobyte'dır. Yalnızca ihtiyaca bağlı olarak artırılması gerekir.

### 2.4. İhtiyaç duyulmayan HTTP metodlarını kapatmak

Sunucuya saldırganlarca gönderilebilecek çeşitli HTTP metodlarını (örn. HTTP DELETE veya HTTP TRACE) barındıran isteklerin engellenmesi için `/etc/nginx/nginx.conf` dosyasında `location /` bölümüne `limit_except` direktifini `GET`, `POST` ve `HEAD` metodlarına izin verecek şekilde ekliyoruz.

	location / {
	...
		limit_except GET HEAD POST {
			deny all;
		}
	...

Bir çok senaryoda bu üç metod ihtiyaçları karşılamaya yeterlidir, elbette yeterli olmadığı senaryolarda ihtiyaç duyulan metodların bu listeye eklenmesi gereklidir.

### 2.5. Nginx yapılandırmasına X-Frame-Options başlığı eklemek

HTTP cevaplarında görülen `X-Frame-Options` başlığı istemci tarayıcılarına sunucumuz tarafından gönderilen sayfanın `<frame>` veya `<iframe>` içerisinde gösterilip gösterilmeyeceğine dair talimat verir. Doğru kullanılması halinde [Clickjacking](https://en.wikipedia.org/wiki/Clickjacking) saldırılarına engel olabilir. Bunu sağlamak için `/etc/nginx/nginx.conf` dosyasında `server` bölümüne `add_header X-Frame-Options "SAMEORIGIN";` eklenmesi gereklidir.

	http {
	...
		add_header X-Frame-Options "SAMEORIGIN";
	...

### 2.6. Nginx yapılandırmasına X-XSS-Protection başlığı eklemek

HTTP cevaplarında görülen `X-XSS-Protection` başlığı modern istemci tarayıcılarında bulunan [Cross-site scripting](https://tr.wikipedia.org/wiki/Cross_site_scripting) filtrelerini aktif kılar. Doğru biçimde gönderilmesini sağlamak için `/etc/nginx/nginx.conf` dosyasına aşağıdaki düzenleme yapılmalıdır.

	http {
	...
		add_header X-XSS-Protection "1; mode=block";
	...

### 2.7. Nginx yapılandırmasına Content-Security-Policy başlığı eklemek

HTTP cevaplarında görülen `Content-Security-Policy` başlığı istemci tarayıcısına sunulan içeriğiniz üzerinde hangi eylemlere izin verilip verileyeceğine dair bilgi verir. Hayli karmaşık ve ihtiyaca göre değişken olabileceği için aşağıda sitenin yalnızca kendisiyle etkileşimine izin verecek şekilde olan bir örnek sunulmuştur.

	http {
	...
		add_header Content-Security-Policy "default-src 'self'; script-src 'self'; object-src 'self'; style-src 'self'; img-src 'self'; media-src 'self'; frame-src 'self'; font-src 'self'; connect-src 'self'";
	...

İhtiyaçlarınıza göre özelleştirilmiş halini [cspisawesome](http://cspisawesome.com/) üzerinden yapabilir ve konu hakkında detaylı bilgiye [buradan](http://www.html5rocks.com/en/tutorials/security/content-security-policy/) ulaşabilirsiniz.

### 2.8. SSL/TLS kurulumunu doğru yapmak

SSL/TLS güvenlik için ne kadar önemliyse doğru biçimde uygulanması da bir o kadar önemli. O yüzden bu kısımda özellikle doğru biçime dair sıkılaştırma yöntemlerini ele alıp, sertifika oluşturulması ve sertifika dosyalarının yapılandırmaya eklenmesi gibi adımları işlemeyeceğiz.

Öncelikle yeterli uzunluğa (belki yeterliden de biraz fazla) sahip Diffie-Hellman parametrelerinin üretilmesi için sırasıyla

	sudo mkdir /etc/nginx/ssl/
	sudo openssl dhparam -out /etc/nginx/ssl/dhparam.pem 4096

komutlarını çalıştırıyoruz.

Aşağıda açıklanan bütün düzenlemeler `/etc/nginx/nginx.conf` dosyasında SSL/TLS sunucu yapılandırmasının olduğu `server` bölümünde yapılmalıdır.

Hazırladığımız yeterli uzunluğa sahip Diffie-Hellman parametrelerinin kullanımı için

	ssl_dhparam /etc/nginx/ssl/dhparam.pem;

[BEAST](https://en.wikipedia.org/wiki/Transport_Layer_Security#BEAST_attack) ve benzeri saldırılara karşı önlem almak amacıyla yalnızca sunucunun tercih ettiği şifrelemelerin kullanılmasını sağlamak için

	ssl_prefer_server_ciphers on;

TLS'in diğer sürümlerine göre çok daha güvenliksiz olan SSLv3'ün kullanılmamasını sağlamak için

	ssl_protocols TLSv1 TLSv1.1 TLSv1.2;

[Forward Secrecy](https://en.wikipedia.org/wiki/Forward_secrecy) özelliğini sağlayabilen şifrelemelerin kullanılması için;

	ssl_ciphers ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-AES256-SHA:ECDHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES128-SHA256:DHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES256-GCM-SHA384:AES128-GCM-SHA256:AES256-SHA256:AES128-SHA256:AES256-SHA:AES128-SHA:DES-CBC3-SHA:HIGH:!aNULL:!eNULL:!EXPORT:!DES:!MD5:!PSK:!RC4;

[SSL Stripping](https://en.wikipedia.org/wiki/Moxie_Marlinspike#SSL_stripping) saldırılarına karşı korunmak amacıyla [HSTS](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security) özelliğini etkin kılmak için

	add_header Strict-Transport-Security "max-age=31536000; includeSubdomains;";

## 3. Test Betiğinin Kullanımı

Betiğimizde yapılandırma dosyalarının okunmasında yardımcı olacak kütüphanenin kurulumu için

	pip install git+https://github.com/fatiherikli/nginxparser.git

komutunu çalıştırıyoruz. Bundan sonra sadece betiğin kendisini çalıştırmamız ve çıkarttığı raporu okumamız yeterli.

	./nginx-sikilastirma-rapor.py

Hazırdaki haliyle [2.4](#24-%C4%B0htiya%C3%A7-duyulmayan-http-metodlar%C4%B1n%C4%B1-kapatmak), [2.6](#26-nginx-yap%C4%B1land%C4%B1rmas%C4%B1na-x-xss-protection-ba%C5%9Fl%C4%B1%C4%9F%C4%B1-eklemek), [2.7](#27-nginx-yap%C4%B1land%C4%B1rmas%C4%B1na-content-security-policy-ba%C5%9Fl%C4%B1%C4%9F%C4%B1-eklemek) numaralı maddelerin ve [2.8](#28-ssltls-kurulumunu-do%C4%9Fru-yapmak) numaralı maddedeki HSTS kontrolünün yapılamadığını belirtmek gerekir.

## 4. Referanslar

1. [Nginx server security - hardening Nginx configuration](https://www.acunetix.com/blog/articles/nginx-server-security-hardening-configuration-1/)

2. [How To Secure Nginx on Ubuntu 14.04 | DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-on-ubuntu-14-04)

3. [Pitfalls and Common Mistakes | NGINX](https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/#using-sslv3-with-https)

4. [Best nginx configuration for improved security(and performance)](https://gist.github.com/plentz/6737338)