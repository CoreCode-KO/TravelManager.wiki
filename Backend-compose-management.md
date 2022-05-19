# How to refresh BE service

* ```docker-compose up --build```
* ```docker exec -it travelmanager_server_1 bin/rails db:create```
* ```docker exec -it travelmanager_server_1 bin/rails db:migrate```
* ```docker exec -it travelmanager_server_1 bin/rails db:seed```
* Check if db/schema.rb changed if yes run ```git checkout server/db/schema.rb```

If any errors contact repo admin :)