# sr-screen loyalty-front
Self-registration terminals for Leroy Merlin created with AngularJS 1.7. This app facilitates access to service cards of Leroy Merlin and provides customers with all features of the loyalty program. 

**Why:** In this project you can find plenty of cool features: virtual keyboard, geolocation suggest or card number validation. This application gives an opportunity to join Leroy Merlin loyalty program to customers by themselves. 

**What:** Self-registration screens were developed for registration of new users in Leroy Merlin service. 
Customers are able now to get virtual or plastic card as they wish. Cardholder are able to change their personal information.

## Summary 
This project intendent to be used only in terminal with specific browser Chrome 70 with defined resolution 1920x1080. Note that this project uses some out-of-date JS due to old version of AngularJS. However, this issue was solved by Babel, so now you can use ES5 or high.

Here you can see email page of app:

**picture**


## Concepts 

### Features:
- GeolocationSuggest - address autosuggest created with API.
- APIPlatform - send sms code to verify customers.
- QRCode - get a qrcode after card generation.
- Reset password - reset password of customers.

### Dependencies:
- keyboardSimple - on-screen virtual keyboard.
- jshint - checks if there are any errors.


## Getting started
Install git, nodejs, npm, nginx.

**Install grunt**:
```
npm install -g grunt
```

For proper work you also need to clone [**loyalty-settings.git**](https://gitlab.adeo.com/sr-screen/loyalty-settings), then follow its instructions in README.md.

**Generate ssl keys**:
```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/ssl/nginx.key -out /etc/nginx/ssl/nginx.crt
```
Note that you can use `git cmd` to run this command for windows.

**Run nginx**:
```
nginx start -c conf/loyalty-ru.conf
```
After that you should be able to open your browser on `https://localhost:37080/loyalty-front/src/#/assistedregistration?numSite=1` to see the application running.

## How to build a project to prod
Use this command to start building
```
grunt build
```
If you have such type of error as `Error: [$injector:nomod] Module 'config' is not available! You either misspelled the module name or forgot to load it. If registering a module ensure that you specify the dependencies as the second argument`, try next:
1. Look through configuration of `build.config.js` и  `.configrc`. This files are used to copy root `build.config.js` to `tmp / config /`.
2. Make sure you configured nginx right.
3. `./loyalty-front/tmp/config/config.nocache.js` differs from template `./loyalty-front/src/config/config.nocache.js`
4. Copy `config.nocache.js` from `loyalty-settings/dist/front/'environment of developmen'` to `./loyalty-front/tmp/config/config.nocache.js`.

## Contributing
If you'd like to contribute to this project, please use this [guide](https://github.com/mgechev/angularjs-style-guide) of AngularJS.

For the contribution and workflow guide, see [CONTRIBUTING.md](https://github.com/DariaDavis/ListApp/wiki/CONTRIBUTING.md).

## Code of Conduct

We adhere to the [Code of Conduct](https://github.com/DariaDavis/ListApp/wiki/CODE_OF_CONDUCT.md).

## Maintainers
**Renat Ilma** renat.ilma@streamline-c.com

**Daria Riabova** daria.ryabova@streamline-c.com

**Kamil Guynullin** kamil.guynullin@streamline-c.com
