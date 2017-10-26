L-Shop позволяет взаимодействовать с сервером Minecraft с помощью удобного внутреннего API, который реализуется с использование [этой](https://github.com/D3lph1/minecraft-rcon-manager) библиотеки. Ознакомьтесь с её документацией, чтобы узнать больше.

Для того, чтобы отправить данные на сервер, нам нужно этот сервер сперва получить. С помощью конструкции
```php
$connector = $this->make(D3lph1\MinecraftRconManager\Connector::class);
```
или, воспользовавшись алиасом rcon
```php
$connector = $this->make('rcon');
```
мы получаем объект коннектора, в пуле которого уже находятся все сервера, полученные из системы. Затем, подключаемся к нужному нам серверу и получаем экземпляр класса [`D3lph1\MinecraftRconManager\Rcon`](https://github.com/D3lph1/minecraft-rcon-manager/blob/master/src/Rcon.php).
```php
$serverId = 1;
$rcon = $connector->get($serverId);
```

Всё готово для того, чтобы мы могли начать отправку данных на сервер.
```php
$list = $rcon->send('list'); // $list будет хранить что-то вроде "There are 0/20 players online".
```

После того, как нужда в соединении отпала, можно отключиться от сокета
```php
$rcon->disconnect();
```