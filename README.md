# 📄 Ansible Hardening сервера: автоматическое укрепление безопасности Ubuntu

![Ansible](https://img.shields.io/badge/Ansible-Automation-red?logo=ansible)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%20%7C%2024.04-orange?logo=ubuntu)
![Security](https://img.shields.io/badge/Security-Hardening-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 Описание

Проект автоматизирует **усиление безопасности Ubuntu серверов** с помощью Ansible.

Он превращает чистый VPS в **защищённую систему production-уровня** за несколько минут.

---

## 🧱 Архитектура

```
Control Node (Ansible)
        |
        | SSH
        v
Ubuntu Server (Hardened)
 - SSH locked
 - UFW firewall
 - Fail2Ban
 - Auditd
 - AIDE
```

---

## 📁 Структура проекта

```
ansible-hardening/
├── inventory/
│   └── hosts.yml
├── playbook.yml
├── templates/
│   └── sshd_config.j2
└── README.md
```

---

## 🔐 Что делает плейбук

- Обновляет систему
- Создаёт пользователя secadmin
- Отключает root login
- Включает SSH-only authentication
- Переносит SSH на кастомный порт
- Настраивает UFW firewall
- Включает Fail2Ban
- Настраивает sysctl hardening
- Включает Auditd
- Инициализирует AIDE

---

## ⚙️ Требования

- Ubuntu 22.04 / 24.04
- Ansible 2.14+
- SSH root доступ (только первый запуск)
- Python 3

---

## 🚀 Установка

### 1. Клонирование

```bash
git clone https://github.com/yourrepo/ansible-hardening.git
cd ansible-hardening
```

### 2. SSH ключ

```bash
ssh-keygen -t ed25519
```

### 3. Inventory

```yaml
all:
  hosts:
    server:
      ansible_host: 1.2.3.4
      ansible_user: root
      ansible_port: 22
```

### 4. Запуск

```bash
ansible-playbook -i inventory/hosts.yml playbook.yml
```

---

## 🔑 Подключение после настройки

```bash
ssh -i ~/.ssh/id_ed25519 secadmin@1.2.3.4 -p 2222
```

---

## 🔥 SSH конфигурация (hardening)

```conf
Port 2222
PermitRootLogin no
PasswordAuthentication no
X11Forwarding no
AllowTcpForwarding no
ClientAliveInterval 300
ClientAliveCountMax 2
```

---

## 🛡 Механизмы защиты

- Fail2Ban → защита от brute-force
- UFW → firewall
- sysctl → защита ядра
- Auditd → аудит действий
- AIDE → контроль целостности

---

## 📊 Pipeline выполнения

```
Check SSH key
      ↓
Update system
      ↓
Create user
      ↓
Configure SSH
      ↓
Enable firewall
      ↓
Enable security tools
      ↓
Hardened server ready
```

---

## ⚠️ Важно

- Первый запуск = root SSH доступ обязателен
- Ошибка SSH конфигурации может заблокировать доступ
- Рекомендуется тестировать на чистом VPS
-(ДЛЯ БЕЗОПАСНОСТИ ЛУЧШЕ ИМЕТЬ ЗАПАСНОГО ЗАРАНЕЕ НАСТРОЕНОГО ЮЗЕРА НА СЕРВЕРЕ С КЛЮЧОМ ДОСТУПА А НЕ ПАРОЛЕМ ЧТОБ В СЛУЧАЕ ВАШЕЙ ОШИБКИ НЕ ПОТЕРЯТЬ ДОСТУП К СЕРВЕРУ)

---

## 🏁 Результат

После выполнения:

- 🔐 SSH только по ключу
- 🚫 root отключён
- 🔥 firewall включён
- 🛡 brute-force защита
- 🧠 kernel hardening
- 📊 аудит системы
