# Demonstration commands (Azerbaijani)

Extracted from the original command explanation document. Line breaks follow the source.

```text
Slayd 3
UBUNTU
sudo tail -f /var/tmp/opencanary.log | jq .
OpenCanary-nin qeydə aldığı hadisələri real vaxtda oxunaqlı JSON formatında göstərir.

KALI
curl -s -o /dev/null -w "%{http_code}\n" http://10.10.10.4/index.html
OpenCanary-nin HTTP xidmətinə sorğu göndərir və yalnız HTTP cavab kodunu göstərir.

KALI
ftp 10.10.10.4
Ubuntu serverindəki FTP xidmətinə qoşularaq OpenCanary-nin FTP hadisələrini qeydə almasını test
etməyə imkan verir.


Slayd 4
UBUNTU — birbaşa konsol
cat /etc/fail2ban/jail.d/sshd.local
Fail2Ban-in SSH üçün təyin edilmiş bloklama qaydalarını və parametrlərini göstərir.

UBUNTU
sudo fail2ban-client status sshd
SSH qoruma qaydasının cari vəziyyətini, uğursuz giriş cəhdlərini və bloklanmış IP ünvanlarını göstərir.

KALI
ssh vboxuser@10.10.10.4
Kali-dən Ubuntu serverinə vboxuser hesabı ilə SSH bağlantısı yaratmağa çalışır.

UBUNTU
sudo fail2ban-client status sshd
Uğursuz SSH giriş cəhdlərindən sonra Kali-nin IP ünvanının bloklanıb-bloklanmadığını göstərir.

UBUNTU — birbaşa konsol
sudo fail2ban-client set sshd unbanip 10.10.10.3
Kali-nin 10.10.10.3 IP ünvanını Fail2Ban-in SSH bloklama siyahısından çıxarır.

UBUNTU
sudo fail2ban-client status sshd
SSH bloklama siyahısını yenidən göstərərək Kali-nin blokdan çıxarıldığını yoxlamağa imkan verir.

Slayd 5
UBUNTU
sudo grep '^hardening_index=' ~/lynis-before.dat
İlkin Lynis auditinin saxlanmış hesabatından təhlükəsizlik sərtləşdirmə balını göstərir.

UBUNTU
sudo grep '^warning' ~/lynis-before.dat
İlkin Lynis auditində aşkarlanmış təhlükəsizlik xəbərdarlıqlarını göstərir.

UBUNTU
sudo ufw status verbose
UFW firewall-un vəziyyətini, standart siyasətlərini və aktiv şəbəkə qaydalarını göstərir.

UBUNTU
cat /etc/ssh/sshd_config.d/00-hardening.conf
SSH xidmətinin əlavə təhlükəsizlik konfiqurasiyasını göstərir.

UBUNTU
grep -E '^(minlen|dcredit|ucredit|lcredit|ocredit)' /etc/security/pwquality.conf
Şifrənin minimum uzunluğu və simvol tərkibi üçün konfiqurasiya edilmiş tələbləri göstərir.

UBUNTU
sudo systemctl is-active auditd
Auditd təhlükəsizlik hadisələrinin qeydiyyatı servisinin aktiv olub-olmadığını göstərir.


Slayd 6
UBUNTU
sudo grep '^hardening_index=' /var/log/lynis-report.dat
Son Lynis auditinin hesabatından cari Hardening Index balını göstərir.

UBUNTU
sudo grep '^warning' /var/log/lynis-report.dat
Son Lynis auditində aşkarlanmış xəbərdarlıqları göstərir.

UBUNTU
sudo ss -tulnp
Dinləmədə olan TCP və UDP portlarını, onlara aid prosesləri və IP ünvanlarını göstərir.

UBUNTU
sudo systemctl is-active opencanary fail2ban ssh auditd
OpenCanary, Fail2Ban, SSH və Auditd servislərinin aktiv olub-olmadığını yoxlayır.

UBUNTU
sudo systemctl is-enabled opencanary
OpenCanary servisinin sistem açılarkən avtomatik başladılmaq üçün aktivləşdirilib-aktivləşdirilmədiyini
göstərir.
```
