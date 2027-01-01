# comp_maniya

**A Linux networking utility for configuring NAT-based traffic forwarding and VPN/proxy cascades.**

`comp_maniya` is a Bash-based, interactive administration script for Linux VPS environments. It helps an administrator configure forwarding rules between an entry server and an upstream server, and manage selected network settings from a terminal menu.

[Русская версия](#русская-версия) · [English](#english)

> **Status:** Community-maintained project. Review the script and understand every system change before running it on a production server.

## English

### What it is

The project is intended for administrators who operate Linux servers and need a straightforward way to configure network forwarding for VPN and proxy services.

### Current capabilities documented by the project

- TCP and UDP forwarding scenarios for VPN/proxy infrastructure.
- NAT-based forwarding using Linux networking tools.
- Interactive terminal menu for managing configured rules.
- Optional system networking adjustments, including IPv4 forwarding and TCP BBR settings.
- Persistence support through `iptables-persistent` / `netfilter-persistent`.
- Utility actions for inspecting server and connection state.

Supported use cases and protocol compatibility depend on the selected forwarding mode and the host's network configuration. The project does not replace the VPN or proxy server itself.

### Requirements

- A Debian- or Ubuntu-based Linux VPS (the installer uses `apt-get` and `dpkg`).
- Root privileges.
- An upstream server and a reachable destination service.
- A basic understanding of IP addresses, ports, routing, and firewall rules.

### Installation

Connect to the VPS and inspect the installer before executing it:

```bash
curl -fsSLO https://raw.githubusercontent.com/dorofeev200/comp_maniya/main/install.sh
less install.sh
```

If you have reviewed the script and accept the changes it makes, run:

```bash
chmod +x install.sh
sudo ./install.sh
```

The installer may install system packages, change kernel networking settings, enable IP forwarding, and modify firewall/NAT rules. Take a backup and ensure you have console or out-of-band access before making network changes on a remote server.

### Security and operational notes

- Run only on servers you own or are authorized to administer.
- Do not expose management interfaces or forwarding ports unintentionally.
- Review firewall rules after installation and after every configuration change.
- Keep an alternate access path available; incorrect firewall or routing changes can interrupt SSH connectivity.
- Never paste private keys, passwords, access tokens, or server credentials into public issues.
- This project is provided without a warranty. Test changes in a non-production environment first.

### Contributing

Bug reports, reproducible examples, and focused pull requests are welcome. When reporting an issue, include the Linux distribution/version, relevant command output with secrets and public IPs redacted, the selected forwarding mode, and the expected versus actual behavior.

### Maintainer

Maintained by [@dorofeev200](https://github.com/dorofeev200).

Project discussions and community updates:
- Telegram: https://t.me/computerchik
- YouTube: https://www.youtube.com/@comp_maniya

---

## Русская версия

### О проекте

**comp_maniya** — интерактивный Bash-инструмент для администрирования Linux-серверов и настройки переадресации сетевого трафика, NAT и каскадных соединений для VPN- и proxy-инфраструктуры.

Проект предназначен для администраторов VPS, которым нужно настраивать передачу TCP/UDP-трафика между входным сервером и вышестоящим сервером.

### Возможности

- Настройка сценариев переадресации TCP и UDP.
- Использование NAT и штатных сетевых инструментов Linux.
- Интерактивное меню управления правилами.
- Настройка отдельных системных параметров, включая IPv4 forwarding и TCP BBR.
- Сохранение правил с помощью `iptables-persistent` / `netfilter-persistent`.
- Просмотр состояния сервера и сетевых подключений.

Фактическая совместимость зависит от выбранного режима, конфигурации сервера и используемого VPN/proxy-протокола. Скрипт не заменяет сам VPN- или proxy-сервер.

### Требования

- VPS на базе Debian или Ubuntu (установщик использует `apt-get` и `dpkg`).
- Права root.
- Вышестоящий сервер и доступная целевая служба.
- Базовые знания IP-адресов, портов, маршрутизации и правил firewall.

### Установка

Подключитесь к VPS и сначала изучите установочный скрипт:

```bash
curl -fsSLO https://raw.githubusercontent.com/dorofeev200/comp_maniya/main/install.sh
less install.sh
```

После проверки скрипта и понимания вносимых изменений выполните:

```bash
chmod +x install.sh
sudo ./install.sh
```

Установщик может устанавливать системные пакеты, менять сетевые параметры ядра, включать IP forwarding и изменять правила firewall/NAT. Перед запуском сделайте резервную копию конфигурации и убедитесь, что у вас есть альтернативный доступ к серверу. Ошибки в правилах firewall или маршрутизации могут прервать SSH-подключение.

### Безопасность

- Используйте скрипт только на серверах, которыми вы владеете или которые уполномочены администрировать.
- Не открывайте лишние порты и интерфейсы управления.
- Проверяйте правила firewall после установки и каждого изменения.
- Не публикуйте в Issues и обсуждениях пароли, приватные ключи, токены и данные доступа.
- Перед применением на рабочем сервере проверьте изменения в тестовой среде.
- Проект предоставляется без гарантий.

### Участие в разработке

Приветствуются сообщения об ошибках, воспроизводимые примеры и небольшие целевые pull request. В сообщении об ошибке укажите дистрибутив и его версию, выбранный режим, ожидаемое и фактическое поведение. Перед публикацией удалите секреты и чувствительные данные из журналов.

### Автор и связь

Основной сопровождающий: [@dorofeev200](https://github.com/dorofeev200).

- Telegram: https://t.me/computerchik
- YouTube: https://www.youtube.com/@comp_maniya

---

## License

A license file is not currently present in this repository. Until the maintainer adds an explicit license, do not assume that the code is available for unrestricted reuse, modification, or redistribution.
