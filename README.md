Задание 1  
Вам необходимо поднять в докере и связать между собой:  

elasticsearch (hot и warm ноды);  
logstash;  
kibana;  
filebeat.  
Logstash следует сконфигурировать для приёма по tcp json-сообщений.  

Filebeat следует сконфигурировать для отправки логов docker вашей системы в logstash.  

В директории help находится манифест docker-compose и конфигурации filebeat/logstash для быстрого выполнения этого задания.  

Результатом выполнения задания должны быть:  

скриншот docker ps через 5 минут после старта всех контейнеров (их должно быть 5);  
скриншот интерфейса kibana;  
docker-compose манифест (если вы не использовали директорию help);  
ваши yml-конфигурации для стека (если вы не использовали директорию help).  

Ответ:  
<img width="841" height="363" alt="image" src="https://github.com/user-attachments/assets/411ebd89-a6da-40a5-8740-17e422cb7508" />
<img width="572" height="209" alt="image" src="https://github.com/user-attachments/assets/0ae83a62-a8db-4432-967a-d201b7149906" />
<img width="974" height="299" alt="image" src="https://github.com/user-attachments/assets/92e86e03-1cb9-4535-b11c-49c6666472e5" />
<img width="974" height="512" alt="image" src="https://github.com/user-attachments/assets/6deb0f4d-2c66-45f6-9adc-db027e13f17f" />  

Задание 2  
Перейдите в меню создания index-patterns в kibana и создайте несколько index-patterns из имеющихся.  

Перейдите в меню просмотра логов в kibana (Discover) и самостоятельно изучите, как отображаются логи и как производить поиск по логам.  

В манифесте директории help также приведенно dummy-приложение, которое генерирует рандомные события в stdout-контейнера. Эти логи должны порождать индекс logstash-* в elasticsearch. Если этого индекса нет — воспользуйтесь советами и источниками из раздела «Дополнительные ссылки» этого задания.  

Ответ:  
<img width="974" height="430" alt="image" src="https://github.com/user-attachments/assets/4fec0887-33ec-4f0f-add1-79ead84bb2bb" />
