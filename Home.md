# Enter developer Mode

```
sudo docker exec -it fbackend /bin/bash  
vim  sites/frontend/site_config.json
```

add "developer_mode":1  

[ **basic vim command**  ]

a : enter edit mode  
esc + :wq  save and quit

```
"db_name": "_random234fdsf",
"db_password": "Q343Ransom",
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
```
Now you can create module and select your new app  
![new-app](https://github.com/songwutk/docker-frappe14nginx/blob/main/doc/new-app.jpg?raw=true)

