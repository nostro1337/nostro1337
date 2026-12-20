<div align="center">

  <p align="center">
    <img src="./assets/banner.svg" width="100%" alt="Egor Sotnikov — System Administrator" />
  </p>

  <p align="center">
    <a href="https://t.me/nostro1337" target="_blank"><img src="https://img.shields.io/badge/Telegram-21262D?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
    &nbsp;&nbsp;
    <a href="mailto:nostro.work@gmail.com" target="_blank"><img src="https://img.shields.io/badge/Email-21262D?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
    &nbsp;&nbsp;
    <a href="https://www.linkedin.com/in/egor-sotnikov-806306437" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-21262D?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  </p>

</div>

---

### Привет, я Егор

Системный администратор. Интересуюсь сетями, Linux/Windows-инфраструктурой и автоматизацией — стараюсь разбираться в том, как всё работает на практике, и постоянно расширять технический кругозор.

- **Основной фокус:** поддержка и развитие ИТ-инфраструктуры, сетевые технологии, администрирование Windows Server и Ubuntu Linux.
- **Практический подход:** поднимаю собственные стенды и VPS, тестирую сетевые сценарии и диагностирую реальные сбои (DNS, маршрутизация, Active Directory, TLS).
- **Современные инструменты и ИИ:** не позиционирую себя как программиста — свои pet-проекты и утилиты собираю в связке с современными ИИ-агентами, беря на себя инфраструктуру, постановку системных требований, проверку логики и тестирование на живых машинах.

---

### С чем работаю и что изучаю

| Направление | Стек и практика |
| :--- | :--- |
| **Windows и корпоративная сеть** | Windows 10/11, Windows Server (Active Directory, GPO, DNS, DHCP, Hyper-V), офисная ЛВС, СКС, PowerShell / WMI |
| **Linux и сети (VPS / Home Lab)** | Ubuntu Linux, SSH (Ed25519), `systemd`, `Nginx`, `iptables` / NAT, `sysctl`, Let's Encrypt (`acme.sh`), TCP/IP, Split-DNS |
| **Автоматизация и кругозор** | PowerShell-скрипты диагностики, Git/GitHub, практическое применение ИИ-ассистентов для сборки внутренних утилит и разбора сетевых инцидентов |

---

### Ключевой pet-проект

**[Exilium Switch](https://github.com/nostro1337/Exilium-Switch)** — личная утилита для Windows 10/11 в связке с собственным Ubuntu Linux VPS (`sing-box` / `Wintun`).

- **Серверная часть (моя настройка):** Ubuntu VPS, тюнинг `sysctl` (`BBR + FQ`), `Nginx` TLS reverse proxy, `iptables` NAT Port Hopping, автопродление Let's Encrypt с бесшовным `systemd reload`, SSH Ed25519 и `Fail2ban`.
- **Клиентские задачи (требования и тесты):** режим «Офис» со Split-Tunneling для сетей Active Directory (прямой доступ к контроллерам домена, локальному DNS и SMB-шарам), failsafe-сброс «залипшего» DNS после сбоев и диагностика 12 параметров рабочей станции.
- **Формат сборки:** десктопный код клиента написан с помощью ИИ-ассистентов по моим спецификациям и результатам ручного тестирования.
