# Развертывание сервера кабинета (РЕД ОС + Samba 4 AD + Gitea)

## Архитектура сети
* **Внешняя сеть (WAN OPNsense):** `192.168.1.60/16` (Шлюз / прокси-сервер: `192.168.0.1`)
* **Локальная подсеть кабинета (LAN):** `10.10.10.0/24`
* **Шлюз кабинета (OPNsense LAN):** `10.10.10.10`
* **Сервер кабинета (РЕД ОС + Samba AD + Gitea):** `10.10.10.1` (статический IP)
* **Домен Active Directory:** `lab7.ket44.ru` (NetBIOS-имя: `LAB7`, FQDN сервера: `dc1.lab7.ket44.ru`)

---

## Шаг 0. Настройка шлюза OPNsense (Dnsmasq DNS & DHCP)

Чтобы компьютеры учеников автоматически находили контроллер домена и открывали `git.lab7.ket44.ru`:

1. Зайдите в веб-интерфейс OPNsense: `https://10.10.10.10`
2. Перейдите в **Services → Dnsmasq DNS & DHCP**:
   * **Вкладка `General`:** убедитесь, что стоит галочка `Enable`, выбран интерфейс `LAN`. В поле `Listen port` укажите `53` (если выключен Unbound) или оставьте `53053`, если Unbound работает на 53 порту. Нажмите **Apply**.
   * **Вкладка `DHCP ranges`:** нажмите **+**, выберите интерфейс `LAN`, задайте диапазон `10.10.10.50` — `10.10.10.200`. Нажмите **Save**.
   * **Вкладка `DHCP options`:** нажмите **+**, выберите `Type: Set`, `Option: dns-server [6]`, `Interface: LAN`, `Value: 10.10.10.1`. Нажмите **Save** и **Apply**.
   * *(Опционально) Вкладка `Domains`:* можно добавить `Domain: lab7.ket44.ru`, `IP: 10.10.10.1`, чтобы сам шлюз OPNsense тоже резолвил внутренние имена.

---

## Шаг 1. Первичная подготовка РЕД ОС

Все дальнейшие действия выполняются от имени пользователя **`root`**.

### 1. Отключение графической оболочки (экономия ресурсов)
```bash
systemctl set-default multi-user.target
```
*(Чтобы вернуть KDE обратно: `systemctl set-default graphical.target`)*

### 2. Перевод SELinux в пассивный режим
```bash
setenforce 0 && sed -i "s/SELINUX=enforcing/SELINUX=permissive/" /etc/selinux/config
```

### 3. Задание имени хоста (FQDN)
```bash
hostnamectl set-hostname dc1.lab7.ket44.ru
```

### 4. Настройка статического IP-адреса (`10.10.10.1`)
Запустите `nmtui` или выполните настройку через консоль (замените `enp0s3` на имя вашего сетевого интерфейса, посмотреть можно через `ip a`):
```bash
nmcli con mod enp0s3 ipv4.method manual \
  ipv4.addresses 10.10.10.1/24 \
  ipv4.gateway 10.10.10.10 \
  ipv4.dns 10.10.10.1
nmcli con up enp0s3
```

### 5. Прописываем локальный резолвинг в `/etc/hosts` и обновляем систему
```bash
echo "10.10.10.1 dc1.lab7.ket44.ru dc1" >> /etc/hosts
dnf makecache && dnf update -y
```

---

## Шаг 2. Установка и развертывание контроллера домена Samba 4

### 1. Установка пакетов
```bash
dnf install samba-dc krb5-workstation bind-utils -y
```

### 2. Инициализация домена
Удалите стандартный конфиг и запустите мастер создания домена:
```bash
rm -f /etc/samba/smb.conf
samba-tool domain provision --use-rfc2307 --interactive
```
**Что вводить при запросах мастера:**
* **Realm:** `LAB7.KET44.RU`
* **Domain:** `LAB7`
* **Server Role:** `dc` (нажать Enter)
* **DNS backend:** `SAMBA_INTERNAL` (нажать Enter)
* **DNS forwarder IP address:** `10.10.10.10` *(IP вашего OPNsense для выхода в интернет!)*
* **Administrator password:** придумайте сложный пароль (минимум 8 символов, заглавные/строчные буквы, цифры).

### 3. Запуск служб и настройка Kerberos
```bash
cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
systemctl disable --now smb nmb winbind
systemctl unmask samba
systemctl enable --now samba
```

### 4. Открытие портов в Firewalld
```bash
systemctl enable --now firewalld

firewall-cmd --permanent \
  --add-port=53/tcp --add-port=53/udp \
  --add-port=88/tcp --add-port=88/udp \
  --add-port=123/udp \
  --add-port=135/tcp \
  --add-port=139/tcp \
  --add-port=389/tcp --add-port=389/udp \
  --add-port=445/tcp \
  --add-port=464/tcp --add-port=464/udp \
  --add-port=636/tcp \
  --add-port=3268/tcp \
  --add-port=3269/tcp \
  --add-port=49152-65535/tcp

firewall-cmd --reload
```

### 5. Проверка работы контроллера домена
```bash
host -t SRV _ldap._tcp.lab7.ket44.ru
kinit administrator
```
*(Если `kinit` попросил пароль и принял его без ошибок — домен работает).*

Отключаем истечение срока действия пароля администратора (чтобы не сбросился через 42 дня):
```bash
samba-tool user setexpiry administrator --noexpiry
```

---

## Шаг 3. Развертывание Gitea в Docker

### 1. Установка Docker
```bash
dnf install docker-ce docker-compose-plugin -y
systemctl enable --now docker
```

### 2. Создание `docker-compose.yml`
```bash
mkdir -p /opt/gitea && cd /opt/gitea

cat << 'EOF' > docker-compose.yml
services:
  server:
    image: gitea/gitea:latest
    container_name: gitea
    environment:
      - USER_UID=1000
      - USER_GID=1000
    restart: always
    volumes:
      - ./gitea:/data
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    ports:
      - "3000:3000"
      - "2222:22"
EOF
```

### 3. Запуск контейнера и открытие портов
```bash
firewall-cmd --permanent --add-port=3000/tcp --add-port=2222/tcp
firewall-cmd --reload
docker compose up -d
```

---

## Шаг 4. Настройка красивого домена `git.lab7.ket44.ru` через Nginx

### 1. Добавление DNS-записи в Samba 4
```bash
samba-tool dns add 127.0.0.1 lab7.ket44.ru git A 10.10.10.1 -U administrator
```

### 2. Установка и настройка Nginx
```bash
dnf install nginx -y
firewall-cmd --permanent --add-service=http
firewall-cmd --reload

cat << 'EOF' > /etc/nginx/conf.d/gitea.conf
server {
    listen 80;
    server_name git.lab7.ket44.ru;

    client_max_body_size 100M;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF

setsebool -P httpd_can_network_connect 1
systemctl enable --now nginx
```

### 3. Первичная веб-установка Gitea и привязка домена
1. Откройте с любого ПК в кабинете `http://git.lab7.ket44.ru` (или `http://10.10.10.1:3000`).
2. Пройдите быструю установку (базу данных можно оставить SQLite3, в поле **Домен сервера** укажите `git.lab7.ket44.ru`, в **Базовый URL** — `http://git.lab7.ket44.ru/`).
3. Если нужно поправить конфиг вручную после установки:
```bash
APP_INI=$(find /opt/gitea -name "app.ini" | head -n 1)
sed -i 's|ROOT_URL = .*|ROOT_URL = http://git.lab7.ket44.ru/|' "$APP_INI"
sed -i 's|SSH_DOMAIN = .*|SSH_DOMAIN = git.lab7.ket44.ru|' "$APP_INI"
cd /opt/gitea && docker compose restart
```

---

## Шаг 5. Интеграция Gitea с доменом Samba AD (LDAP)

1. Разрешите простые LDAP-запросы внутри локальной сети в конфиге Samba:
   Откройте `/etc/samba/smb.conf` и в секцию `[global]` добавьте строку:
   ```ini
   ldap server require strong auth = no
   ```
   Перезапустите Samba:
   ```bash
   systemctl restart samba
   ```

2. В веб-интерфейсе Gitea перейдите: **Иконка профиля → Панель управления (Site Administration) → Источники аутентификации (Authentication Sources) → Добавить источник**.
3. Заполните параметры (обратите внимание на 3 уровня `DC=` в пути):
   * **Тип аутентификации:** `LDAP (via BindDN)`
   * **Название:** `Samba AD (LAB7.KET44.RU)`
   * **Протокол безопасности:** `Unencrypted`
   * **Хост:** `10.10.10.1`
   * **Порт:** `389`
   * **Bind DN:** `CN=Administrator,CN=Users,DC=lab7,DC=ket44,DC=ru`
   * **Пароль Bind:** пароль администратора домена
   * **База поиска пользователей (User Search Base):** `CN=Users,DC=lab7,DC=ket44,DC=ru`
   * **Фильтр пользователей:** `(&(objectCategory=Person)(objectClass=user)(sAMAccountName=%s))`
   * **Атрибут имени пользователя:** `sAMAccountName`
   * **Атрибут имени:** `givenName`
   * **Атрибут фамилии:** `sn`
   * **Атрибут E-mail:** `mail`
4. Поставьте галочку **Включить синхронизацию пользователей** и сохраните.

---

## Шаг 6. Массовое создание учеников из CSV

### 1. Создайте файл `students.csv`
```bash
cat << 'EOF' > students.csv
ivanov_ii;Pass1234!;Иван;Иванов
petrov_pp;Pass5678!;Петр;Петров
sidorova_aa;Pass9012!;Анна;Сидорова
EOF
```

### 2. Создайте и запустите скрипт `create_students.sh`
```bash
cat << 'EOF' > create_students.sh
#!/bin/bash

CSV_FILE="students.csv"
DOMAIN="lab7.ket44.ru"
GROUP_NAME="Students"

if [ ! -f "$CSV_FILE" ]; then
    echo "Файл $CSV_FILE не найден!"
    exit 1
fi

samba-tool group show "$GROUP_NAME" >/dev/null 2>&1 || samba-tool group add "$GROUP_NAME"

while IFS=';' read -r username password firstname lastname || [ -n "$username" ]; do
    username=$(echo "$username" | tr -d '\r' | xargs)
    password=$(echo "$password" | tr -d '\r' | xargs)
    firstname=$(echo "$firstname" | tr -d '\r' | xargs)
    lastname=$(echo "$lastname" | tr -d '\r' | xargs)

    [ -z "$username" ] && continue

    echo "Создаю пользователя: $username ($firstname $lastname)..."
    
    samba-tool user create "$username" "$password" \
        --given-name="$firstname" \
        --surname="$lastname" \
        --mail-address="${username}@${DOMAIN}"

    if [ $? -eq 0 ]; then
        samba-tool user setexpiry "$username" --noexpiry
        samba-tool group addmembers "$GROUP_NAME" "$username"
        echo "OK: $username добавлен в $GROUP_NAME."
    else
        echo "ОШИБКА при создании $username!"
    fi
done < "$CSV_FILE"
EOF

chmod +x create_students.sh
./create_students.sh
```

---

## Шпаргалка по устранению неполадок (DNS и порт 53)

Если при проверке `host -t SRV _ldap._tcp.lab7.ket44.ru` возникает ошибка или порт 53 занят:

1. **Отключите `systemd-resolved` и зафиксируйте `/etc/resolv.conf`:**
```bash
systemctl disable --now systemd-resolved
rm -f /etc/resolv.conf

cat << 'EOF' > /etc/resolv.conf
search lab7.ket44.ru
nameserver 10.10.10.1
EOF
```
2. **Перезапустите службы и проверьте снова:**
```bash
systemctl restart NetworkManager && systemctl restart samba
host -t SRV _ldap._tcp.lab7.ket44.ru
```