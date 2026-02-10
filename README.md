### Домашнее задание к занятию 15 «Система сбора логов Elastic Stack».

### Задание 1.
Вам необходимо поднять в докере и связать между собой:

elasticsearch (hot и warm ноды);

logstash;

kibana;

filebeat.

### Logstash следует сконфигурировать для приёма по tcp json-сообщений.
Filebeat следует сконфигурировать для отправки логов docker вашей системы в logstash.

В директории help находится манифест docker-compose и конфигурации filebeat/logstash для быстрого выполнения этого задания.

Результатом выполнения задания должны быть:

1.скриншот docker ps через 5 минут после старта всех контейнеров (их должно быть 5);

2.скриншот интерфейса kibana;

### Ответ.

<img width="515" height="606" alt="Скрин1" src="https://github.com/user-attachments/assets/242c2dd0-ca02-47c3-8ac1-163341d53ecc" />
<img width="1913" height="908" alt="Скрин2" src="https://github.com/user-attachments/assets/3019405c-6e77-4171-aa16-093745702892" />

### Задание 2.
Перейдите в меню создания index-patterns в kibana и создайте несколько index-patterns из имеющихся.

Перейдите в меню просмотра логов в kibana (Discover) и самостоятельно изучите, как отображаются логи и как производить поиск по логам.

В манифесте директории help также приведенно dummy-приложение, которое генерирует рандомные события в stdout-контейнера. Эти логи должны порождать индекс logstash-* в elasticsearch. Если этого индекса нет — воспользуйтесь советами и источниками из раздела «Дополнительные ссылки» этого задания.

### Ответ.
<img width="1913" height="910" alt="Скрин3" src="https://github.com/user-attachments/assets/56a27848-a1cc-4ac2-99f4-a90240d180bf" />
<img width="1533" height="731" alt="Скрин4" src="https://github.com/user-attachments/assets/3d5e1975-7c9c-45f5-8c46-a7a46bc21d58" />

