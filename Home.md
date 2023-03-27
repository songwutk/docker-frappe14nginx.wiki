# Enter developer Mode

```
sudo docker exec -it fbackend /bin/bash  
bench set-config developer_mode 1
bench clear-cache
bench setup requirements --dev

```

Verify config is set

```
cat sites/frontend/site_config.json
```

```
...  
"db_type":  "mariadb",
"developer_mode": 1
```
```
bench clear-cache
```
In browser, you can check developer mode by console 

![console](https://github.com/songwutk/docker-frappe14nginx/blob/main/doc/dev_console.jpg?raw=true)

Click build icon 

![build](https://github.com/songwutk/docker-frappe14nginx/blob/main/doc/build_icon.jpg?raw=true)

If you want to create new app use bench command
```
bench new-app thos
bench --site frontend install-app thos
```
Now you can create module and select your new app  
![new-app](https://github.com/songwutk/docker-frappe14nginx/blob/main/doc/new-app.jpg?raw=true)

