# DSCP Traffic Marking

Инструкция по маркировке сетевого трафика приложений с помощью **DSCP** (Differentiated Services Code Point).

DSCP позволяет присваивать трафику определённые метки, по которым маршрутизатор может распознавать приложения и применять к ним нужные правила маршрутизации, QoS или приоритизации.

## Windows

### 1. Создание правил DSCP

Запустите **PowerShell от имени администратора** и выполните команды:

```powershell
New-NetQosPolicy -Name "firc-1" -AppPathNameMatchCondition "iRacingUI.exe" -DSCPAction 1 -NetworkProfile All

New-NetQosPolicy -Name "firc-2" -AppPathNameMatchCondition "iRacingLauncher64.exe" -DSCPAction 2 -NetworkProfile All

New-NetQosPolicy -Name "firc-3" -AppPathNameMatchCondition "iRacingSim64DX11.exe" -DSCPAction 3 -NetworkProfile All

New-NetQosPolicy -Name "firc-4" -AppPathNameMatchCondition "Le Mans Ultimate.exe" -DSCPAction 4 -NetworkProfile All

New-NetQosPolicy -Name "firc-5" -AppPathNameMatchCondition "Rennsport-Win64-Shipping.exe" -DSCPAction 5 -NetworkProfile All
```

### 2. Дополнительная настройка Windows

На домашнем компьютере необходимо выполнить следующую команду в PowerShell или CMD от имени администратора:

```cmd
reg add "HKLM\SYSTEM\CurrentControlSet\Services\Tcpip\QoS" /v "Do not use NLA" /t REG_SZ /d 1 /f
```

**После выполнения команды перезагрузите компьютер.**

### 3. Проверка созданных правил

Чтобы посмотреть список созданных политик DSCP, выполните:

```powershell
Get-NetQosPolicy -PolicyStore ActiveStore
```

## Linux / macOS

В Linux и macOS некоторые торрент-клиенты позволяют самостоятельно задавать DSCP-метку для исходящего трафика.

Если клиент поддерживает настройку **ToS (Type of Service)**, укажите значение:

```text
4
```

Значение ToS должно быть в 4 раза больше требуемой DSCP-метки.

Например:

| DSCP | ToS |
|---:|---:|
| 1 | 4 |
| 2 | 8 |
| 3 | 12 |
| 4 | 16 |
| 5 | 20 |

> Обратите внимание: это представление DSCP в поле ToS/Traffic Class. Не путайте значение DSCP со значением ToS.

## Важные замечания

- **Перезапуск приложений.** Уже установленные соединения продолжают работать со старыми параметрами. После создания правил перезапустите соответствующую программу.
- **Wi-Fi.** Некоторые беспроводные адаптеры и точки доступа могут изменять или сбрасывать DSCP-метки. Если маркировка не работает, проверьте соединение по Ethernet.
- **Права администратора.** Создание политик и изменение параметров реестра Windows требуют повышенных привилегий.
- **Маршрутизация.** Наличие DSCP-метки само по себе не меняет маршрут. Для использования меток маршрутизатор должен поддерживать соответствующие правила обработки трафика.

---

**Назначение:** маркировка трафика отдельных приложений для последующей идентификации и обработки на сетевом оборудовании.
