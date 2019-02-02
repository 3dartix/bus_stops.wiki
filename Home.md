## This will convenient for people use urban or corporation transport.

### How it works

User can see map of area with his location after start app. Besides on the map will icons of urban or corporate bus stops are available. 

![Image of Yaktocat](https://raw.githubusercontent.com/3dartix/bus_stops/master/image/zoomMax.jpg)
_***Main screen of app***_

При взаимодействии со значком (автобусной остановки) пользователю откроется дополнительное меню с названием остановки, где можно будет увидеть полный список транспорта, останавливающегося на остановке, а значок на карте увеличится и начнет мигать. 

![Image of Yaktocat](https://raw.githubusercontent.com/3dartix/bus_stops/master/image/zoomMin1.jpg)
_***Menu with all numbers routes of the stop***_

Для того чтобы посмотреть время прибытия автобуса на остановку, пользователю нужно выбрать его из списка открытого меню. Поверх открытого меню откроется еще одно меню, где будет отображено все время прибытия транспорта на остановку, а также полный список его остановок и кнопка, показывающая на карте полный путь маршрута.

![Image of Yaktocat](https://raw.githubusercontent.com/3dartix/bus_stops/master/image/zoomMin2_2.jpg)
_***Screen with arrival time of the bus***_

![Image of Yaktocat](https://raw.githubusercontent.com/3dartix/bus_stops/master/image/zoomMin3.jpg)
_***Screen with path of the bus in the map***_

### Edit panel

Редактировать существующие в приложении маршруты и добавлять новые можно через специальную Edit panel. Чтобы начать работу с панелью, пользователю необходимо авторизоваться под учетной записью администратора. После чего следовать инструкциям. 

Для редактирования существующего маршрута поле «search route» необходимо заполнить в следующем формате: страна, город, номер маршрута. Если маршрут найден, администратор получает соответствующее уведомление и может начать вносить корректировки.

Если такого маршрута не существует, администратор сможет его создать, заполнив соответствующее поле в формате: страна, город и номер маршрута.
После этих действий администратору для редактирования будет доступна следующая информация:
* Вид транспорта: автобус, маршрутка, троллейбус, трамвай, электричка.
* Данные о геолокации и времени остановки транспорта.
* Также администратору будет доступна панель для загрузки файла с информацией, которая будет автоматически обработана и занесена в базу.


<img src="https://raw.githubusercontent.com/3dartix/bus_stops/master/image/Edit%20panel.jpg" width="600">

_***Screen with edit panel***_

Для загрузки информации о маршрутах на сервер будет использоваться несколько плагинов.

### Processing by the server

<img src="https://raw.githubusercontent.com/3dartix/bus_stops/master/image/scheme_2.jpg">

### Единая структура хранения данных. 

В качестве единой структуры хранения выбран текстовый формат с разделителями csv.

**City Name A ; City Name B ; Route number ; Route path ; Classification ; Payment** где,

**City Name A** - название города откуда начинает движение транспорт;
<br>**City Name B** - название города где находится конечная остановка транспорта (при условии, что транспорт междугородний); 
<br>**Route number** - номер маршрута; 
<br>**Route path** - в этом поле будет содержаться информация о координатах, времени и названиях остановок в следующем формате:
 * **number** # **latitude** # **longitude** # **value** # **time** # **name** где, 
    <br><br> **number** - порядковый номер элемента;
    <br> **latitude** и **longitude** - координаты;
    <br> **value** - значение **1** (автобусные остановки) и **0** (маршрут следования для отрисовки на карте путей движения);
    <br> **time** - время (только для value = 1);
    <br> **name** - название остановок (только для value = 1);

**Classification** - классификация по принадлежности **0** (корпоративный транспорт) **1** (городской транспорт) **2** (частный транспорт), 
<br>**Payment** - стоимость проезда.

### Плагин для парсинга текстовых файлов. 

Загрузка информации на сервер будет доступна в двух вариантах:
 1. Через URL адрес в сети.
 2. Путем загрузки файла с компьютера или мобильного устройства.

После успешной загрузки файлов на сервер, пользователю будут предложены настройки для категории файлов, где присутствуют названия полей, а также настройки для файлов, где информация размещена подряд через разделители, например:

> 11,528844,182339,on-street metered bay,Albany Street,"Albany Street, Camden, NW1",2,"Ј6 per hour, max stay 4 hours.",London Borough of Camden,"Charges apply 0830 -1830 Mon - Fri, 0830-1330 Sat. Free Sundays and public holidays"

<img src="https://raw.githubusercontent.com/3dartix/bus_stops/master/image/settingForPlagin.jpg" width="600">

После успешной обработки информация из файла будет переведена в единую структуру и сохранена на сервере в файл **название города.csv**  
      
   
 