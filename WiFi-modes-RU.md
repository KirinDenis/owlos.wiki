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
  - Monty_Python
  - Brazil
  - owlnode777452
  - The_Meaning_of_Life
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
| [host]/getdeviceproperty?id=wifi&property=**wifiip**  | получить IP адрес WiFi станции - выданный WiFi дочкой доступа, например роутером или другой ESP8266 (результат: IP адрес или пустая строка) |
| [host]/setdeviceproperty?id=wifi&property=**wifiip**&value=S | установить IP адрес WiFi станции (параметр value: новый IP адрес)(результат: 1 OK иначе код ошибки) |
| [host]/getdeviceproperty?id=wifi&property=**wifiisconnected**  | получить состояние режима WiFi станции, отличается от **wifiavailable** тем что опрашивает WiFi модуль на физическом уровне, не учитывая режимы WiFi уровня OWLOS (результат: 1 включен, 0 выключен) |
| [host]/setdeviceproperty?id=wifi&property=**wifiisconnected**&value=B | установить состояние режима WiFi станции на физическом уровне, в обход OWLOS (параметр value: 1 включит WiFi режим станции не зависимо от **wifissid**, 0 выключить режим WiFi станции - при этом если OWLOS установила этот режим, при ближайшей проверке состояния WiFi соединения - модуль будет включен самой OWLOS - использование этой API хороший способ "встряхнуть" WiFi модуль на физическом уровне, убрав "залипшие" WiFi сессии)(результат: 1 OK иначе код ошибки) |
| [host]/getdeviceproperty?id=wifi&property=**connectedwifissid** | получить SSID WiFi точки доступа к которой подключена OWLOS WiFi станция, отличается от **wifissid** тем что возвращает имя физически подключенной точки доступа, в свою очередь **wifissid** устанавливает SSID точки доступа к которой необходимо подключится. (результат: SSID или пустая строка) |
| [host]/getdeviceproperty?id=wifi&property=**wifirssi** | получить уровень сигнала WiFi точки доступа к которой подключена OWLOS WiFi станция (результат: уровень сигнала в dBm, чем меньше уровень тем лучше, -77dBm лучше чем -80 dBm, идеальный сигнал -60 dBm .. 65 dBm) |

### RESTful API WiFi служебные
| RESTful API | Описание |
| --- | --- |
| [host]/getdeviceproperty?id=wifi&property=**wifimode** | получить код текущие режима WiFi модуля (результат: код режима - целочисленное значение) |
| [host]/getdeviceproperty?id=wifi&property=**allwifimodes** | расшифровать "код режима WiFi модуля" полученный от **wifimode** (результат: 0:WIFI_OFF;1:WIFI_STA;2:WIFI_AP;3:WIFI_AP_STA; где число это "код режима":"расшифровка") |
| [host]/getdeviceproperty?id=wifi&property=**wifistatus** | получить код WiFi статус (результат: целочисленное значение) |
| [host]/getdeviceproperty?id=wifi&property=**wifistatustostring** | получить строковое значение WiFi статус (результат: строка со значением) |
| [host]/getdeviceproperty?id=wifi&property=**allwifistatuses** | расшифровать код WiFi статуса полученный от **wifistatus** (результат: строка "0:WL_IDLE_STATUS;1:WL_NO_SSID_AVAIL; 2:WL_SCAN_COMPLETED;3:WL_CONNECTED;4:WL_CONNECT_FAILED;5:WL_CONNECTION_LOST;6:WL_DISCONNECTED;" - список значений всех кодов и их строковая расшифровка) |

### RESTful API WiFi поиск доступных точек доступа
| RESTful API | Описание |
| --- | --- |
| [host]/getdeviceproperty?id=wifi&property=**scanwifinetworks** | запускает поиск всех доступных WiFi точек доступа на стороне узла OWLOS, этот процесс занимает какое то время (результат: код режима - количество найденных WiFi точек доступа, используется как индекс в API ** **) |
| [host]/getdeviceproperty?id=wifi&property=**wifinetworkscount** | тоже что и  **scanwifinetworks** |
| [host]/getdeviceproperty?id=wifi&property=**wifinetworksparameters** | получить список свойств всех доступных WiFi точек доступа, вызов возможен после вызова APIs **scanwifinetworks** или **wifinetworkscount** (результат: стока в специальном формате с параметрами или пустая строка в случае ошибки |
| [host]/getdeviceproperty?id=wifi&property=**allwifiencryptiontypes** | получить список всех типов шифрования WiFi точек доступа, используется с API **wifinetworksparameters** если необходимо визуализировать типы шифрования (перевести из числового представления в строковое) (результат: 1 включен, 0 выключен) |
ошибки) |


### Source Code
На стороне OWLOS узла, режимами WiFi модуля управляет драйвер WiFi, файл [UnitProperties.cpp] (https://github.com/KirinDenis/owlos/blob/master/OWLOS/UnitProperties.cpp)
В UI свойства драйвера WiFi каждого узла находятся в "Настройки/[имя_узла]/Драйверы/WiFi" (Settings/[Node name]/Drivers/WiFi) файлы: 
- [settingsui.js] (https://github.com/KirinDenis/owlos/blob/master/OWLOS/data/settingsui.js) реализует выборку и отображение таблицы (tablewidget) со свойствами драйвера
- [devicescore.js] (https://github.com/KirinDenis/owlos/blob/master/OWLOS/data/devicescore.js) реализует получение данных о состоянии драйверов с OWLOS узла 
- [tablewidget.js] (https://github.com/KirinDenis/owlos/blob/master/OWLOS/data/tablewidget.js) виджет таблицы, в частности используется для визуализации свойств драйверов

Как управлять свойствами драйвера в UI смотрире здесь!ССЫЛКА 





