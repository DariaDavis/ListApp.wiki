# sr-screen loyalty-front
Self-registration terminals for Leroy Merlin created with AngularJS 1.7.

**Why:** Clear, convenient, fast. In this project you can find plenty of cool features: virtual keyboard, geolocation suggest or usable forms. 
It also can be an useful guide to AngularJS 1.7.

**What:** Selfregistration screens were developed for registration of new users and cardholders in Leroy Merlin service. 
Cardholders are able now to get virtual or plastic card as they wish.

## Summary 
Note that this project contains some out-of-date features due to old version of AngularJS. However this issue was solved by Babel, so now you can use ES5 or high.
What we used for development:
- keyboardSimple - virtual keyboard which allows using only screens
- jshint - checks if there are any errors
- Geolocationsuggest - address autosuggest created with API
- APIPlatform - send sms code to verify customers
- QRCode - get a qrcode after card generation

## Getting started
Install git, nodejs, npm, nginx.
Install grunt:
```
npm install -g grunt
```

For proper work you also need to clone **loyalty-settings.git**, then follow its instructions in README.md
```
https://gitlab.adeo.com/sr-screen/loyalty-settings
```

Then generate ssl keys
```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/ssl/nginx.key -out /etc/nginx/ssl/nginx.crt
```
Note that you can use `git cmd` to run this command for windows

### Run nginx
```
nginx start -c conf/loyalty-ru.conf
```
After that you should be able to open your browser on `https://localhost:37080/loyalty-front/src/#/assistedregistration?numSite=1` to see the application running.

## How to build a project to prod
```
grunt build
```
if you have errors as config.nocache, try next:
1. Look through configuration of `build.config.js` и  `.configrc`. This files need to copy root `build.config.js` to `tmp / config /`
2. Make sure you configured nginx rigth
3. `./loyalty-front/tmp/config/config.nocache.js` differs from template `./loyalty-front/src/config/config.nocache.js`
4. Copy `config.nocache.js` from loyalty-settings/dist/front/'environment of developmen' to `./loyalty-front/tmp/config/config.nocache.js`


## Branches of GIT

### A list of branches

| Branch | Environment | Description                  |
|:-------------|:-------------|:----------------------------------|
| master | Stage | The latest build of app |
| development | Dev | Next release |
| qa | QA | Test of next release |
| bugfix-* | Dev | Fixing bug |
| feature-* | Dev | Development of new feature |
| hotfix-* | Dev | Fixing hot bugs for master |
| refactoring-* | Dev | Refactoring code |

### Rules for branch creation
- bugfix-[num_in_jira] -  bug fixing, is based on development branch;
- feature-[num_in_jira] - new features, is based on development branch;
- hotfix-[num_in_jira] - hot fixing, is based on master branch;
- refactoring-[num_in_jira] - refactoring of features, is based on development branch;


## Maintainers
**Renat Ilma** renat.ilma@streamline-c.com

**Daria Riabova** daria.ryabova@streamline-c.com

**Kamil Guynullin** kamil.guynullin@streamline-c.com
