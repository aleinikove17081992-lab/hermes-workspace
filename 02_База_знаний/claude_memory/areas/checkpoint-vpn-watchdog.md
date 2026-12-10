---
name: "checkpoint-vpn-watchdog"
description: "Настройка VPN-watchdog Check Point с защитой Happ — статус и ограничения"
---

- Настроены route-pin корпоративного шлюза мимо Happ и watchdog с интервалом 45 секунд
- Check Point, корпоративный DNS и Happ Plus одновременно проверены как Connected
- Happ VPN не трогать; ограничивать изменения корпоративным Check Point; проверять, что Happ остаётся Connected
- Reboot/смена сети полностью не проверялись
- Статус: основная конфигурация проверена; reboot-сценарии не тестировались
