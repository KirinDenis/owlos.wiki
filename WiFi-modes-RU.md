# Режимы работы WiFi модуля ESP8266
![Режимы WiFi](https://github.com/KirinDenis/owlos/blob/master/OWLOSResource/images/owlos_scheme_WIFIModes.jpg)

WiFi модуль ESP8266 может работает в четырех режимах: 
- [WiFi точки доступа (WiFi AP - Access Point)](#Access-Point)
- [WiFi станции (WiFi STA - Station)](#Station)
- [WiFi точки доступа и WiFi станции одновременно (WiFi AP и WiFi STA)](#Access-Point-Station)
- [WiFi модуль выключен](#WiFi-disable)

[Настройка WiFi режимов в UI](#WiFiUI)

### Access Point
## Режим WiFi точки доступа 
Позволяет ESP8266 создавать свою собственную WiFi сеть и подключать к нему другие устройства (STA) - например ваш телефон, ноутбук или другой ESP8266 в режиме STA. 
- ESP8266 WiFi AP поддерживает подключение до 4 станций (это значение можно менять). 
- по умолчанию IP адрес WiFi AP 192.168.4.1 (его можно изменить).
- OWLOS при первом запуске указывает имя точки доступа ESP8266 (SSID) как "owlnodeNNN" где "NNN" значение ID чипа ESP8266 (ESP8266 chipID). Пароль по умолчанию "1122334455". Когда вы впервые запустите OWLOS на вашем ESP8266, возьмите мобильный телефон или ноутбук и просканируйте доступные WiFi сети, вы должны увидеть примерно следующее:
  - HomeWifi12
  - RTG_Free
  - owlnode777452
  - Lexx
- где owlnode777452 точка доступа вашего ESP8266, соединитесь с ней и введите пароль "1122334455", если соединение успешно - вы все сделали правильно. Перед началом использования новой копии OWLOS мы настоятельно рекомендуем изменить эти значения. 

### Station 
## Режим WiFi станции
Позволяет ESP8266 подключаться к WiFi сети (созданной вашим роутером или другим ESP8266 в режиме AP). 

### Access Point-Station 
## Режим WiFi точки доступа и WiFi станции
Самый интересный и универсальный. В этом режимы ESP8266 делает возможным использовать преимущество обоих режимов и строить по настоящему гибкие и универсальные системы. 
- вы можете строить сети с разветвленной топологией используя ESP8266 "связанные" друг с другом режимами AP-STA-STA-AP. ESP8266 в режиме станции и подключенная к другой ESP8266 в режиме точки доступа, может является точкой доступа для другой ESP8266.
- ESP8266 в режиме точки доступа может использоваться как "аварийный" канал связи. Например если вы используете множество ESP8266 в вашем IoT проекте подключенные через роутер. В случае сбоя роутера или локальной сети - у вас остается канал связи с каждой ESP8266 и вы не потеряете контроль над системой в целом. 

# WiFi-disable
## WiFi выключен
На самом деле этот режим вполне не лишен смысла. Дело в том что вы можете настроить драйвера устройств OWLOS и управляющий скрипт, после чего отключить модуль WiFi вовсе. Это дает определенный ряд преимуществ:
- вы разгружаете CPU ESP8266, нет необходимости обрабатывать стек сетевых протоколов и обслуживать канал связи. 
- ваше устройство более не доступно по сети, не как точка доступа, ни как станция. 
Да, вы теряете возможность управления OWLOS через сеть и вам необходимо придумать способ включения WiFi модуля, это можно сделать:
- при помощи встроенного скрипта, например через определенный временной интервал или по нажатию на физическую кнопку подключенную к ESP8266.
- можно изменить файл настроек OWLOS, загрузить его через USB или RX/TX в устройство и перезагрузить его. 

# WiFiUI
## Настройка WiFi режимов в UI
_Примечания:_ 
_- UI способно одновременно управлять несколькими OWLOS. При этом настройки WiFi доступны для каждой подключенной узла._

_- Это само собой разумеется, но отметим - OWLOS доступна для UI только если находится в одной сети. Когда вы меняете настройки WiFi есть риск потерять связь с OWLOS а значит и управление - будьте осторожны. _

_- Рекомендуем перезагрузить узел, после изменения параметров WiFi, в этом случае они быстрее вступят в силу. Используйте кнопку "Reset" в панеле "Свойства узла"_


### Панель настройки режимов WiFi
Настройки WiFi в UI находятся в разделе меню "Настройки/[имя_узла]/Свойства узла/Свойства WiFi узла" (Settings/[Node name]/Node properties/node WiFi properties)
![OWLOS UI настройки WiFi режимов](https://github.com/KirinDenis/owlos/blob/master/OWLOSResource/images/sc_wifi_settings.jpg)

1. Переключатель, включает или выключает использование WiFi в режиме точки доступа. 
2. Настройки SSID и пароля WiFi точки доступа. После изменения значения необходимо нажать кнопку "Set" (Установить), что приведет к передаче параметра на ноду OWLOS. При этом, в момент передачи кнопка станет не доступа, в случае успеха надпись станет зеленого цвета, в случае неудачи красного. 
3. Переключатель, включает или выключает использование WiFi в режиме станции. 
4. Настройки SSID, пароля и IP адреса для подключения к WiFi точке доступа - роутеру или другому ESP8266. 
- если UI подключено к OWLOS через одну и туже точку доступа и ошибится в этих настройках или ввести другую точку - связь с OWLOS для UI будет утеряна. 
- то же самое произойдет если отключить точку доступа. 
- IP адрес будет выдан WiFi точкой доступа автоматически, вы можете попытатся изменить его, возможность это сделать зависит от точки доступа и ее настроек
5. Уровень WiFi сигнала точки доступа, если этот режим включен. 



[OWLOS UI панель индикаторов состояния сети](https://github.com/KirinDenis/owlos/blob/master/OWLOSResource/images/sc_network_indicators.jpg)

### Панель индикаторов состояния сети
При выборе в UI меню "Настройки" определенного OWLOS узла, в правом верхнем углу отображается панель индикаторов состояния сети
1. Индикатор Online/Offline - отображает доступность узла для работы с ним
- зеленый - узел доступен
- синий - в данный момент узел опрашивается по сети
- серый - узел недоступен в данный момент. 
2. Индикатор WiFi AP - состояние WiFi точки доступа (Access Point) режима для данного узла
- зеленый - WiFi в режиме точки доступа
- красный - WiFi в режиме точки доступа но произошел сбой
- серый - WiFi в не режиме точки доступа
3. Индикатор WiFi ST - состояние WiFi станции (Station) режима для данного узла
- зеленый - WiFi в режиме станции
- красный - WiFi в режиме станции но произошел сбой
- серый - WiFi в не режиме станции
_индикаторы 2 и 3 зеленые - узел в смешанном режиме WiFi, доступен и как WiFi точка доступа и WiFi как станция
4,5,6. Индикаторы состояния RESTful, MQTT, ОТА их описание смотрите в соответствующих разделах (их состояние, в частности, зависит от сотояния индикаторов 1,2,3 - в случае сбоя сначала проверьте доступность WiFi и его режимов)

### Source Code
Реализация панели настройки WiFi и панели индикаторов состояния сети находится в файле [settingsui.js (function onDeviceLoaded(..)] (https://github.com/KirinDenis/owlos/blob/master/OWLOS/data/settingsui.js#L784)

### RESTful 
## RESTful API для управления режимами WiFi модуля



| RESTful API | Описание |
| --- | --- |
| [host]/getdeviceproperty?id=wifi&property=wifiaccesspointavailable | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=wifiaccesspointavailable&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=wifiaccesspointssid	 | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=wifiaccesspointssid&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=wifiaccesspointpassword  | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=wifiaccesspointpassword&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=wifiaccesspointip  | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=wifiaccesspointip&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=wifiavailable  | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=wifiavailable&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=wifissid  | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=wifissid&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=wifipassword  | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=wifipassword&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=wifiip  | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=wifiip&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=wifiisconnected  | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=wifiisconnected&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=connectedwifissid | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=connectedwifissid&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=wifirssi | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=wifirssi&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=wifimode | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=wifimode&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=allwifimodes | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=allwifimodes&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=wifistatus | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=wifistatus&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=wifistatustostring | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=wifistatustostring&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=allwifistatuses | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=allwifistatuses&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=wifinetworkscount | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=wifinetworkscount&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

| [host]/getdeviceproperty?id=wifi&property=allwifiencryptiontypes | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=allwifiencryptiontypes&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |

|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

### Source Code
На стороне OWLOS узла, режимами WiFi модуля управляет драйвер WiFi, файл [UnitProperties.cpp] (https://github.com/KirinDenis/owlos/blob/master/OWLOS/UnitProperties.cpp)
В UI свойства драйвера WiFi каждого узла находятся в "Настройки/[имя_узла]/Драйверы/WiFi" (Settings/[Node name]/Drivers/WiFi) файлы: 
- [settingsui.js] (https://github.com/KirinDenis/owlos/blob/master/OWLOS/data/settingsui.js) реализует выборку и отображение таблицы (tablewidget) со свойствами драйвера
- [devicescore.js] (https://github.com/KirinDenis/owlos/blob/master/OWLOS/data/devicescore.js) реализует получение данных о состоянии драйверов с OWLOS узла 
- [tablewidget.js] (https://github.com/KirinDenis/owlos/blob/master/OWLOS/data/tablewidget.js) виджет таблицы, в частности используется для визуализации свойств драйверов

Как управлять свойствами драйвера в UI смотрире здесь!ССЫЛКА 





