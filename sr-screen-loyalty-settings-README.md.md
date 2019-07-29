# sr-screen loyalty-settings
Settings for self-registration terminals. You can find this project [here](https://gitlab.adeo.com/sr-screen/loyalty-front).

## Configuration

Install all dependencies using `npm install` command.

For loyalty-settings folder do
```
grunt generateConfig --local=true
```
Move file `loyalty-settings/dist/nginx/[environment of development]/loyalty-ru.conf` in `[path to nginx folder]/cong(conf.d for linux)/loyalty-ru.conf`.
Note that for linux you have to delete `*.conf` files except server directive.
