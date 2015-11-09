## Настройка 2FA для SSH с помощью OpenOTP virtual appliance.

Скачиваем с сайта производителя http://www.rcdevs.com/downloads/  
OpenOTP Virtual Appliance (OpenLDAP - OVF) для VirtualBox. Разворачиваем его у себя на машине. (при первом запуске происходит инициализация)  
Заходим администратором (admin) https://myadress/admin/index.php  
Создаем тестового пользователя testuser.

![](http://www.pictureshack.ru/images/19167_image001.png)
![](http://www.pictureshack.ru/images/63837_image003.png)  
Добавляем ему OTP токен
 
![](http://www.pictureshack.ru/images/93514_image005.png)
![](http://www.pictureshack.ru/images/98865_image007.png) 
 
  Полученный SecretKey и Pin вводим в дальнейшем в мобильное приложение для получения одноразового пароля (к примеру Droid OTP)  
  Разворачиваем еще одну виртуальную машину (CentOS7.1). На нее устанавливается с сайта производителя http://www.rcdevs.com/downloads/ libopenotp-1.0.11 и pam_openotp-1.0.11  с учетом особенностей описанных в INSTALL.  
  Настраиваем PAM и OpenSSH server согласно документации OpenSSH.howto

> В /etc/pam.d/sshd прописываем auth       sufficient   pam_openotp.so server_url="http://myadress:8080/openotp/" client_id="SSH" вместо auth       substack     password-auth
> в /etc/ssh/sshd_config включаем
> "ChallengeResponseAuthentication yes", "PasswordAuthentication yes", "UsePAM yes"`
> Теперь после после обращения по ssh к данной машине тестовым пользователем будет использоваться 2FA.
