# Режимы работы WiFi модуля ESP8266
![Режимы WiFi](https://github.com/KirinDenis/owlos/blob/master/OWLOSResource/images/owlos_scheme_WIFIModes.jpg)

Режимы работы WiFi: 
- [Модуль WiFi в режиме точки доступа (WiFi AP - Access Point)](#Access-Point)
- [Модуль WiFi в режиме станции (WiFi STA - Station)](#Station)
- [Модуль WiFi в режимах точки доступа и WiFi станции одновременно (WiFi AP и WiFi STA)](#Access-Point-Station)
- [Модуль WiFi выключен](#WiFi-disable)

[Настройка режимов WiFi модуля из UI](#WiFiUI)
[RESTful API для управления режимами WiFi модуля](#RESTful)
[OWLOS Source Code управляющие WiFi модулем](#Source-Code)

### Access Point
## Модуль WiFi в режиме точки доступа (WiFi AP - Access Point)
Позволяет создать собственную WiFi сеть на основе ESP8266 и подключать к ней другие WiFi станции - например ваш телефон, ноутбук или другой ESP8266. 
По умолчанию:
- поддерживает подключение до 4 станций (это значение можно менять). 
- IP адрес точки доступа для собственной сети 192.168.4.1 (его можно изменить).
- OWLOS назначает имя точки доступа (SSID) как "owlnodeNNN" (где "NNN" значение ID чипа ESP8266 chipID) и пароль "1122334455". При первом запуске OWLOS, возьмите телефон или ноутбук и просканируйте доступные WiFi сети, вы должны увидеть примерно следующее:
  - Monty_Python
  - Brazil
  - owlnode777452
  - The_Meaning_of_Life
- где owlnode777452 точка доступа созданная OWLOS - соединитесь с ней и введите пароль "1122334455". Если соединение успешно - вы все сделали правильно. 
*Перед началом использования новой копии OWLOS мы настоятельно рекомендуем изменить имя точки доступа и пароль по умолчанию.* 

### Station 
## Модуль WiFi в режиме станции (WiFi STA - Station)
Позволяет ESP8266 подключаться к WiFi точке доступа сети (например: созданной вашим роутером или другим ESP8266 в режиме точки доступа). 

### Access Point-Station 
## Модуль WiFi в режимах точки доступа и WiFi станции одновременно (WiFi AP и WiFi STA)
Позволяет использовать преимущество обоих режимов, строить по настоящему гибкие системы. 
- вы можете создавать сети с разветвленной топологией используя множество ESP8266 "связанные" друг с другом в режимах AP-STA-STA-AP. 
- режим точки доступа может использоваться как "аварийный" канал связи. Например, когда множество OWLOS узлов соединены через WiFi роутеры, то в случае сбоя - у вас будет канал связи с каждым OWLOS узлом и вы не потеряете контроль над системой. 

### WiFi-disable
## Модуль WiFi выключен
На самом деле такой режим WiFi модуля так же применим. Дело в том, что вы можете настроить драйвера устройств OWLOS и управляющий скрипт, после чего отключить модуль WiFi. Что дает следующие преимущества:
- вы разгружаете CPU ESP8266, нет необходимости обрабатывать стек сетевых протоколов и обслуживать канал связи. 
- ваше устройство более не доступно в сети, не как точка доступа, ни как станция - что безопасно. 
Да, вы теряете возможность управления OWLOS по сети, поэтому  вам нужно продумать способы включения WiFi модуля, например:
- при помощи встроенного скрипта, через определенный временной интервал или по нажатию на кнопку подключенную к ESP8266.
- можно изменить файл конфигурации WiFi OWLOS, загрузить его в SPIFFS ESP8266 и нажать "Сброс".

### WiFiUI
## Настройка режимов WiFi модуля из UI
_Примечания:_ 
_- UI способно одновременно управлять несколькими OWLOS узлами. При этом доступны настройки WiFi каждого узла._

_- Очевидно что OWLOS узлы доступны для UI только если находится в одной сети. **Когда вы меняете настройки WiFi есть риск потерять связь с OWLOS, а значит и управление - будьте осторожны.**_

_- Рекомендуем перезагружать OWLSOS узел, после изменения настроек WiFi, в этом случае изменения быстрее вступят в силу. Используйте кнопку "Reset" в панеле "Свойства узла"_

### Панель настройки режимов WiFi
Настройки WiFi в UI находятся в разделе меню "Настройки/[имя_узла]/Свойства/Свойства WiFi узла" (Settings/[Node name]/Properties/node WiFi properties)
![OWLOS UI настройки WiFi режимов](https://github.com/KirinDenis/owlos/blob/master/OWLOSResource/images/sc_wifi_settings.jpg)

На рисунке панель "Свойства WiFi узла". 
_После изменения параметра, необходимо нажать кнопку "Set" (Установить), что приведет к передаче значения параметра OWLOS узлу. При этом, в момент передачи кнопка "Set" станет не доступа, а в случае успеха надпись снова будет зеленой, при неудаче красной._

1. Переключатель, включает или выключает использование WiFi в режиме точки доступа. 
2. Настройки SSID и пароля WiFi точки доступа. 
3. Переключатель, включает или выключает использование WiFi в режиме станции. 
4. Настройки SSID, пароля и IP адреса для подключения к WiFi точке доступа - роутеру или другому ESP8266. 
- если UI подключено к OWLOS через одну и туже точку доступа и ошибиться в этих настройках или ввести другую точку доступа - связь с OWLOS для UI будет утеряна. 
- то же самое произойдет если отключить режим станции. 
- IP адрес будет выдан WiFi точкой доступа автоматически, вы можете изменить его, но возможность это сделать зависит от точки доступа и ее настроек.
- если вы используете в качестве точки доступа роутер с возможностью привязки IP адресов к MAC адресам - сделайте такую привязку для всех ваших OWLOS узлов, это поможет избежать путаницы с адресацией и добавить больше порядка в вашу сеть. 
5. Уровень WiFi сигнала точки доступа, если этот режим включен (точки доступа к которой подключена OWLOS как станция).

### Панель индикаторов состояния сети
![OWLOS UI панель индикаторов состояния сети](https://raw.githubusercontent.com/KirinDenis/owlos/master/OWLOSResource/images/sc_network_indicators.jpg)

При выборе в UI меню "Настройки" определенного OWLOS узла, в правом верхнем углу UI будет отображается панель индикаторов состояния сети
1. Индикатор Online/Offline - доступность OWLOS узла по сети
- зеленый - узел доступен
- синий - в данный момент узел опрашивается по сети
- серый - узел недоступен 
2. Индикатор WiFi AP - состояние WiFi точки доступа (Access Point) режима для данного узла
- зеленый - WiFi в режиме точки доступа
- красный - WiFi в режиме точки доступа но произошел сбой
- серый - WiFi в не режиме точки доступа
3. Индикатор WiFi ST - состояние WiFi станции (Station) режима для данного узла
- зеленый - WiFi в режиме станции
- красный - WiFi в режиме станции но произошел сбой (часто - не удалось подключится к точке доступа)
- серый - WiFi в не режиме станции
_индикаторы 2 и 3 зеленые - узел в смешанном режиме WiFi, доступен и как WiFi точка доступа и WiFi как станция
4,5,6. Индикаторы состояния RESTful, MQTT, ОТА их описание смотрите в соответствующих разделах. Их состояние, зависит от индикаторов 1,2,3 - в случае сбоя сначала проверьте доступность WiFi и его режимов)

### RESTful 
## RESTful API для управления режимами WiFi модуля

### RESTful API WiFi точки доступа
| RESTful API | Описание |
| --- | --- |
| [host]/getdeviceproperty?id=wifi&property=**wifiaccesspointavailable** | получить состояние режима WiFi точки доступа (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=**wifiaccesspointavailable**&value=B | установить состояние WiFi точки доступа (параметр value: 1 включить, 0 выключить)(результат: 1 OK иначе код ошибки) |
| [host]/getdeviceproperty?id=wifi&property=**wifiaccesspointssid**	 | получить SSID WiFi точки доступа (результат: текущий SSID или пустая строка) |
| [host]/setdeviceproperty?id=wifi&property=**wifiaccesspointssid**&value=S | установить SSID WiFi точки доступа (параметр value: новый SSID)(результат: 1 OK иначе код ошибки) |
| [host]/getdeviceproperty?id=wifi&property=**wifiaccesspointpassword**  | получить пароль WiFi точки доступа (результат: текущий пароль или пустая строка) |
| [host]/setdeviceproperty?id=wifi&property=**wifiaccesspointpassword**&value=S | установить пароль WiFi точки доступа (параметр value: новый пароль)(результат: 1 OK иначе код ошибки) |
| [host]/getdeviceproperty?id=wifi&property=**wifiaccesspointip**  | получить IP адрес WiFi точки доступа (результат: текущий IP адрес или пустая строка) |
| [host]/setdeviceproperty?id=wifi&property=**wifiaccesspointip**&value=S | установить IP адрес WiFi точки доступа (параметр value: новый IP)(результат: 1 OK иначе код ошибки) |

### RESTful API WiFi станции
| RESTful API | Описание |
| --- | --- |
| [host]/getdeviceproperty?id=wifi&property=**wifiavailable**  | получить состояние режима WiFi станции (результат: 1 включена, 0 выключена) |
| [host]/setdeviceproperty?id=wifi&property=**wifiavailable**&value=B | установить состояние WiFi станции (параметр value: 1 включить, 0 отключить)(результат: 1 OK иначе код ошибки) |
| [host]/getdeviceproperty?id=wifi&property=**wifissid**  | получить SSID WiFi точки доступа к которой должна подключится OWLOS WiFi станция (результат: SSID или пустая строка) |
| [host]/setdeviceproperty?id=wifi&property=**wifissid**&value=S | установить SSID WiFi точки доступа для подключения OWLOS WiFi станция (параметр value: новый SSID)(результат: 1 OK иначе код ошибки) |
| [host]/getdeviceproperty?id=wifi&property=**wifipassword**  | получить пароль WiFi точки доступа к которой должна подключится OWLOS WiFi станция (результат: пароль или пустая строка) |
| [host]/setdeviceproperty?id=wifi&property=**wifipassword**&value=S | установить пароль WiFi точки доступа для подключения OWLOS WiFi станция (параметр value: новый пароль)(результат: 1 OK иначе код ошибки) |
| [host]/getdeviceproperty?id=wifi&property=**wifiip**  | получить IP адрес WiFi станции - выданный WiFi точкой доступа, например роутером или другой ESP8266 (результат: IP адрес или пустая строка) |
| [host]/setdeviceproperty?id=wifi&property=**wifiip**&value=S | установить IP адрес WiFi станции (параметр value: новый IP адрес)(результат: 1 OK иначе код ошибки) |
| [host]/getdeviceproperty?id=wifi&property=**wifiisconnected**  | получить состояние режима WiFi станции, отличается от **wifiavailable** тем что опрашивает WiFi модуль на физическом уровне, не учитывая режимы WiFi уровня OWLOS (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=**wifiisconnected**&value=B | установить состояние режима WiFi станции на физическом уровне, в обход OWLOS (параметр value: 1 включит WiFi режим станции не зависимо от **wifiavailable**, 0 выключить режим WiFi станции - при этом если OWLOS установила **wifiavailable=1**, при проверке WiFi соединения - WiFi модуль будет пере подключен самой OWLOS - эта API хороший способ "встряхнуть" WiFi модуль, убрав "залипшие" WiFi сессии)(результат: 1 - OK иначе код ошибки) |
| [host]/getdeviceproperty?id=wifi&property=**connectedwifissid** | получить SSID WiFi точки доступа к которой подключена OWLOS WiFi станция, отличается от **wifissid** тем что возвращает имя физически подключенной точки доступа, в свою очередь **wifissid** устанавливает SSID точки доступа к которой необходимо подключится. (результат: SSID или пустая строка) |
| [host]/getdeviceproperty?id=wifi&property=**wifirssi** | получить уровень сигнала WiFi точки доступа к которой подключена OWLOS WiFi станция (результат: уровень сигнала в dBm, чем меньше уровень тем лучше, -77dBm лучше чем -80 dBm, идеальный сигнал -60 dBm .. 65 dBm) |

### RESTful API WiFi служебные
| RESTful API | Описание |
| --- | --- |
| [host]/getdeviceproperty?id=wifi&property=**wifimode** | получить код текущие режима WiFi модуля (результат: код режима - целочисленное значение) |
| [host]/getdeviceproperty?id=wifi&property=**allwifimodes** | расшифровать "код режима WiFi модуля" полученный от **wifimode** (результат: 0:WIFI_OFF; 1:WIFI_STA; 2:WIFI_AP; 3:WIFI_AP_STA; где число это "код режима":"расшифровка") |
| [host]/getdeviceproperty?id=wifi&property=**wifistatus** | получить код статуса WiFi  (результат: целочисленное значение) |
| [host]/getdeviceproperty?id=wifi&property=**wifistatustostring** | получить строковое значение статуса WiFi  (результат: строка со значением) |
| [host]/getdeviceproperty?id=wifi&property=**allwifistatuses** | расшифровать код статуса WiFi полученный от **wifistatus** (результат: строка "0:WL_IDLE_STATUS;1:WL_NO_SSID_AVAIL;  2:WL_SCAN_COMPLETED; 3:WL_CONNECTED; 4:WL_CONNECT_FAILED; 5:WL_CONNECTION_LOST; 6:WL_DISCONNECTED;" - список значений всех кодов и их строковая расшифровка) |

### RESTful API WiFi поиск доступных точек доступа
| RESTful API | Описание |
| --- | --- |
| [host]/getdeviceproperty?id=wifi&property=**scanwifinetworks** | запускает поиск всех доступных WiFi точек доступа, этот процесс занимает достаточно длительное время (результат: количество найденных WiFi точек доступа) |
| [host]/getdeviceproperty?id=wifi&property=**wifinetworkscount** | возвращает количество найденных WiFi точек доступа предыдущим вызовом API  **scanwifinetworks** (результат: количество найденных WiFi точек доступа или ноль если API **scanwifinetworks** не был предварительно вызвана |
| [host]/getdeviceproperty?id=wifi&property=**wifinetworksparameters** | получить список свойств всех доступных WiFi точек доступа, вызов возможен после вызова APIs **scanwifinetworks** или **wifinetworkscount** (результат: строка в специальном формате с параметрами или пустая строка в случае ошибки |
| [host]/getdeviceproperty?id=wifi&property=**allwifiencryptiontypes** | получить список всех типов шифрования WiFi точек доступа, используется с API **wifinetworksparameters** если необходимо преобразовать типы шифрования в строковый формат (результат: 1 включен, 0 выключен) |

_необходимо сначала вызвать API **scanwifinetworks**, дождаться результата, если результат не ноль - вызвать API **wifinetworksparameters**. При этом API **wifinetworkscount** можно использовать как индикатор того что поиск WiFi точек доступа уже осуществлялся ранее (тогда результат API **wifinetworkscount** не ноль)_

_В UI свойства драйвера WiFi каждого узла находятся в "Настройки/[имя_узла]/Драйверы/WiFi" (Settings/[Node name]/Drivers/WiFi)_ 

### Source Code
## OWLOS Source Code управляющие WiFi модулем
На стороне OWLOS узла, режимами WiFi модуля управляет драйвер WiFi, файл [UnitProperties.cpp] (https://github.com/KirinDenis/owlos/blob/master/OWLOS/UnitProperties.cpp)
UI файлы:
### Source Code
 Реализация панели настройки WiFi и панели индикаторов состояния сети находится в файле [settingsui.js (function onDeviceLoaded(..)] (https://github.com/KirinDenis/owlos/blob/master/OWLOS/data/settingsui.js#L784)

- [settingsui.js] (https://github.com/KirinDenis/owlos/blob/master/OWLOS/data/settingsui.js) реализует панели настройки WiFi, панели индикаторов состояния сети находится в файле [settingsui.js (function onDeviceLoaded(..)], а так же выборку и отображение таблицы (tablewidget) со свойствами драйверов
- [devicescore.js] (https://github.com/KirinDenis/owlos/blob/master/OWLOS/data/devicescore.js) реализует получение данных о состоянии драйверов из OWLOS узла 
- [tablewidget.js] (https://github.com/KirinDenis/owlos/blob/master/OWLOS/data/tablewidget.js) виджет таблицы, в частности - используется для визуализации свойств драйверов
