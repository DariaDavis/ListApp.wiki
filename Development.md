# how to run the project
Install git, nodejs, npm, nginx.
Install grunt:
```
npm install -g grunt
```

For proper work you also need to clone **loyalty-settings.git**
```
https://gitlab.adeo.com/sr-screen/loyalty-settings
```

## Configuration
For loyalty-settings folder do
```
grunt generateConfig --local=true
```
Move file `loyalty-settings/dist/nginx/[environment of development]/loyalty-ru.conf` in `[path to nginx folder]/cong(conf.d for linux)/loyalty-ru.conf`.
Note that for linux you have to delete `*.conf` files except server directive.

Then generate ssl keys
```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/ssl/nginx.key -out /etc/nginx/ssl/nginx.crt
```
Note that you can use `git cmd` to run this command for windows

## Run nginx
```
nginx start -c conf/loyalty-ru.conf
```

# How to build a project to prod
```
run grunt build
```
if you have errors as config.nocache, try next:
1. Look through configuration of `build.config.js` и  `.configrc`. This files need to copy root `build.config.js` to `tmp / config /`
2. Make sure you configured nginx rigth
3. `./loyalty-front/tmp/config/config.nocache.js` differs from template `./loyalty-front/src/config/config.nocache.js`
4. Copy `config.nocache.js` from loyalty-settings/dist/front/'environment of developmen' to `./loyalty-front/tmp/config/config.nocache.js`

