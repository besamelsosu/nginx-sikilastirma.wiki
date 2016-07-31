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

Bunu engellemek için `/etc/nginx/nginx.conf` dosyasında `http` bölümüne `server_tokens off` direktifinin aşağıdaki gibi eklenmesi gereklidir.

	http {
	        ##
	        # Basic Settings
	        ##
	        server_tokens off;
	...

### 2.2. İstemci hata sayfalarını değiştirmek

İstemcilerden hatalı istek gelmesi halinde cevap olarak gönderilen `Unauthorized 401` veya `Forbidden 403` sayfaları saldırganlara sistem hakkında detaylı bilgiler sağlayabilir.

Bunun önüne geçmek için bütün bu sayfaları kısmen daha az bilgi vermek amacıyla `/etc/nginx/nginx.conf` dosyasında `server` bölümünde `Not Found 404` sayfasıyla aşağıdaki gibi değiştiriyoruz.

	server {
	...
	        error_page 401 403 404 /404.html;
	...

## 3. Test Betiğinin Kullanımı <a href="test-betiginin-kullanimi" />


## Referanslar

1. [Nginx server security - hardening Nginx configuration](https://www.acunetix.com/blog/articles/nginx-server-security-hardening-configuration-1/)

2. [How To Secure Nginx on Ubuntu 14.04 | DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-on-ubuntu-14-04)

