# Домашнее задание «Suricata и Fail2Ban» — Мешков Сергей

---

## Подготовка стенда

### Защищаемая система (Ubuntu)
- ОС: Ubuntu 24.04 в VirtualBox
- IP внутренней сети: 192.168.100.30
- Установлены: Suricata 7.0.3, Fail2Ban

### Система злоумышленника (Kali Linux)
- ОС: Kali Linux 2026.2 в VirtualBox
- IP внутренней сети: 192.168.100.20
- Установлены: nmap 7.99, Hydra 9.7

### Схема сети
Обе ВМ подключены к внутренней сети VirtualBox `keepalived-net` (192.168.100.0/24).

![Схема сети](img/network-topology.png)

### Установка и запуск Suricata

```bash
sudo apt update && sudo apt install suricata -y
sudo suricata-update
sudo systemctl enable suricata
```

### Настройка Suricata

Основные изменения в `/etc/suricata/suricata.yaml`:

```yaml
HOME_NET: "[192.168.0.0/16,10.0.0.0/8,172.16.0.0/12]"
EXTERNAL_NET: "any"

af-packet:
  - interface: enp0s8

default-rule-path: /var/lib/suricata/rules
rule-files:
  - suricata.rules
```

### Установка и настройка Fail2Ban

```bash
sudo apt install fail2ban -y
```

В `/etc/fail2ban/jail.conf` секция `[sshd]`:

```ini
[sshd]
enabled = true
port    = ssh
logpath = %(sshd_log)s
backend = %(sshd_backend)s
maxretry = 3
bantime  = 60
findtime = 60
```

### Статус служб перед тестированием

![Статус Suricata и Fail2Ban](img/suricata-fail2ban-status.png)

---

## Задание 1. Разведка системы (nmap)

### ACK-сканирование (-sA)

```bash
sudo nmap -sA 192.168.100.30
```

![nmap -sA](img/nmap-sA-scan.png)

**Результат:** все порты в состоянии `unfiltered`. Suricata не зафиксировала алертов — ACK-сканирование не устанавливает соединений и не триггерит базовые правила.

### TCP Connect-сканирование (-sT)

```bash
sudo nmap -sT 192.168.100.30
```

![nmap -sT](img/nmap-sT-scan.png)

**Открытые порты:** 22 (SSH), 80 (HTTP), 888, 8080, 8081, 8088.

![Suricata fast.log после -sT](img/suricata-log-sT.png)

**События Suricata:** зафиксированы алерты `ET SCAN Suspicious inbound to mySQL port 3306`, `ET SCAN Potential VNC Scan 5800-5820` и другие — IDS обнаружила сканирование характерных портов СУБД.

### SYN Stealth-сканирование (-sS)

```bash
sudo nmap -sS 192.168.100.30
```

![nmap -sS](img/nmap-sS-scan.png)

![Suricata fast.log после -sS](img/suricata-log-sS.png)

**События Suricata:** аналогичные алерты на сканирование портов. SYN-сканирование также детектируется, так как отправляет SYN-пакеты на разные порты.

### Сканирование версий служб (-sV)

```bash
sudo nmap -sV 192.168.100.30
```

![nmap -sV](img/nmap-sV-scan.png)

![Suricata fast.log после -sV](img/suricata-log-sV.png)

**События Suricata:** помимо алертов на сканирование, зафиксирована активность на портах 80 и 8080 — попытки определения версий HTTP-сервера.

### Вывод по заданию 1

Suricata с загруженными правилами Emerging Threats успешно детектирует все виды TCP-сканирования. Наиболее информативны алерты для -sT и -sS. Fail2Ban на данном этапе не реагирует, так как не было попыток авторизации SSH.

---

## Задание 2. Атака на подбор пароля SSH (Hydra + Fail2Ban)

### Подготовка словарей

Файлы `users.txt` и `pass.txt` на Kali:

![Содержимое словарей](img/hydra-users-pass.png)

### Статус Fail2Ban до атаки

![Fail2Ban до атаки](img/fail2ban-before.png)

Бан-лист пуст.

### Запуск Hydra

```bash
sudo hydra -L users.txt -P pass.txt 192.168.100.30 ssh
```

### Результат подбора

![Hydra успешный подбор](img/hydra-success.png)

Hydra успешно подобрала учётные данные.

### События Suricata

![Suricata fast.log после Hydra](img/suricata-log-hydra.png)

Зафиксированы множественные соединения на порт 22 — характерный признак брутфорса SSH.

### События Fail2Ban

![Fail2Ban после атаки](img/fail2ban-banned.png)

IP-адрес `192.168.100.20` (Kali) забанен после превышения `maxretry = 3`.

![Лог Fail2Ban](img/fail2ban-log.png)

В логах видна последовательность:
- `Found` — Fail2Ban обнаружил неудачные попытки
- `Ban` — IP добавлен в бан-лист
- `Unban` — по истечении `bantime = 60` сек IP разбанен

### Вывод по заданию 2

Fail2Ban успешно блокирует IP после трёх неудачных попыток входа за 60 секунд. Suricata фиксирует аномальную активность на порту 22. Hydra при этом находит валидную пару логин/пароль до того, как срабатывает бан (если успевает), что подчёркивает важность использования сложных паролей.

---

## Итоги

| Инструмент | Детектирует | Реакция |
|------------|-------------|---------|
| Suricata | Сканирование портов, аномальная сетевая активность | Запись в fast.log / eve.json |
| Fail2Ban | Неудачные попытки входа в SSH | Бан IP на заданное время |

**Ключевые выводы:**
1. Suricata требует актуальных правил для эффективной работы
2. Fail2Ban защищает от брутфорса, но не от разведки
3. Комбинация IDS + Fail2Ban даёт эшелонированную защиту: Suricata обнаруживает разведку, Fail2Ban блокирует атаку

---

## Автор
- **Студент**: Мешков Сергей
- **Курс**: Netology, DevOps
- **Дата выполнения**: Июль 2026
