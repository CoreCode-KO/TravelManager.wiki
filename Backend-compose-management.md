# How to refresh BE service

* ```docker-compose up --build```
* ```docker exec -it travelmanager_server_1 rails db:create && rails db:schema:load && rails db:seed```
* Check if db/schema.rb changed if yes run ```git checkout server/db/schema.rb```

If any errors contact repo admin :)