# Nginx Sıkılaştırma Kılavuzu

Bu dökümanda Ubuntu bir sistem üzerine kurulmuş Nginx HTTP sunucusunun güvenliğinin sağlanması için gerekli adımları ele alacağız. Repo'daki betiği kullanarak da bu dökümanda anlatılan sıkılaştırma adımlarının betiğin çalıştırıldığı sistemde doğru biçimde uygulanıp uygulanmadığını öğrenebilirsiniz.

Dökümanın yapısı;

1. [[Nginx Kurulumu|nginx-kurulumu]]
2. [[Nginx Sıkılaştırma Adımları|nginx-sikilastirma-adimlari]]
3. [[Test Betiğinin Kullanımı|test-betiginin-kullanimi]]

şeklinde olacaktır.

## 1. Nginx Kurulumu <a href="nginx-kurulumu" />

Kurulumdan önce ve periyodik olarak sistemdeki bütün parçaları güncellemenin her zaman faydalı olacağını aklımızda bulundurarak 

`sudo apt-get update && sudo apt-get upgrade`

komutunu çalıştırarak güncellemeleri yapmış oluyoruz.

Bundan sonra Nginx kurulumumuz gayet basit:

`sudo apt-get install nginx`

Eğer zaten Nginx sisteminizde kuruluysa Nginx'i güncellemek için:

`sudo apt-get upgrade nginx`

komutunu çalıştırıyoruz.

## 2. Nginx Sıkılaştırma Adımları <a href="nginx-sikilastirma-adimlari" />

### 2.1. Nginx `server_tokens` direktifini kapatmak

Sunucunun hakkında detaylı bilgi edinmek her zaman saldırganların işine yarar. Bu yüzden olabildiğince sunucumuz hakkında az bilgi vermek bizim açımızdan faydalıdır. Nginx'in varsayılan yapılandırmasında sürüm ve işletim sistemi hakkında bilgi `Server` HTTP başlığıyla cevapla beraber gönderilmektedir.

Bunu engellemek için `/etc/nginx/nginx.conf` dosyasına aşağıdaki eklemeyi yapmamız gereklidir.

	...
	        server_tokens off;
	...

### 2.2. İstemci hata sayfalarını değiştirmek

İstemcilerden hatalı istek gelmesi halinde cevap olarak gönderilen `Unauthorized 401` veya `Forbidden 403` sayfaları saldırganlara sistem hakkında detaylı bilgiler sağlayabilir.

Bunun önüne geçmek için bütün bu sayfaları kısmen daha az bilgi vermek amacıyla `/etc/nginx/nginx.conf` dosyasında `server` bölümünde `Not Found 404` sayfasıyla aşağıdaki gibi değiştiriyoruz.

	server {
	...
	        error_page 401 403 404 /404.html;
	...

Eğer hatalı istekler hakkında bilgi almak istiyorsanız bunlara dair bilgiyi `/var/log/nginx/error.log` dosyasında görebilirsiniz.

### 2.3. Buffer Overflow saldırılarına karşı önlem almak

Saldırganların yaygın olarak kullandığı yöntemlerden biri olan Buffer Overflow saldırılarına karşı aşağıdaki buffer boyutlarını limitleyici direktiflerin `/etc/nginx/nginx.conf` dosyasına konulması önerilir.

	...
	client_body_buffer_size 1k
	client_header_buffer_size 1k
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

HTTP cevaplarında görülen `X-Frame-Options` başlığı istemci tarayıcılarına sunucumuz tarafından gönderilen sayfanın `<frame>` veya `<iframe>` içerisinde gösterilip gösterilmeyeceğine dair talimat verir. Doğru kullanılması halinde [clickjacking](https://en.wikipedia.org/wiki/Clickjacking) saldırılarına engel olabilir. Bunu sağlamak için `/etc/nginx/nginx.conf` dosyasında `server` bölümüne `add_header X-Frame-Options "SAMEORIGIN";` eklenmesi gereklidir.

	server {
	...
	add_header X-Frame-Options "SAMEORIGIN";
	...

### 2.6. 

## 3. Test Betiğinin Kullanımı <a href="test-betiginin-kullanimi" />


## Referanslar

1. [Nginx server security - hardening Nginx configuration](https://www.acunetix.com/blog/articles/nginx-server-security-hardening-configuration-1/)

2. [How To Secure Nginx on Ubuntu 14.04 | DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-on-ubuntu-14-04)

3. [Pitfalls and Common Mistakes | NGINX](https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/#using-sslv3-with-https)

4. 