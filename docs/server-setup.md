# Настройка и развёртывание сервера через Ansible (ПР № 11)

## Обзор архитектуры
* **Control node:** WSL (Ubuntu) с установленным `ansible` и `sshpass`.
* **Managed node:** VM `devops-vm` (`192.168.56.101`, Ubuntu Server 24.04 amd64).
* **Сценарий переключения доступа:**
  1. Первичный прогон (`bootstrap.ini`) подключается под пользователем `student` по паролю, устанавливает Docker, создаёт пользователя `devops`, добавляет публичный SSH-ключ, настраивает `NOPASSWD` sudo, отключает вход по паролю в SSH и включает UFW (порты `22`, `80`).
  2. Последующие прогоны (`prod.ini`, используется по умолчанию в `ansible.cfg`) подключаются без пароля под пользователем `devops` по ключу `~/.ssh/devops_vm`.

## Развёртывание приложения
* **Образ:** `ghcr.io/lta1gh/devops-ci-app:4cf6553d73e67c6146a8f77b1dbb50c0ce5e40c6`
* **Изоляция порта:** контейнер публикует порт строго на `127.0.0.1:5000` (недоступен извне VM).
* **Reverse proxy:** Nginx слушает внешний порт `80` и проксирует запросы на `http://127.0.0.1:5000`.
* **Проверка работоспособности:** выполняется через `GET /health` (`HTTP 200`, `{"status": "ok"}`).

## Основные команды запуска
```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
# Первичная настройка (bootstrap):
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass
# Штатное обновление и проверка идемпотентности (prod):
ansible-playbook site.yml
ansible-playbook site.yml --check --diff
```

## Снимки виртуальной машины
* `01-clean-install` — базовая чистая установка Ubuntu Server 24.04.
* `02-ansible-configured` — состояние VM после успешного выполнения плейбука `ansible/site.yml` и проверки безопасности.
