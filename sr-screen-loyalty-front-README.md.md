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

Log in [here](https://gitlab.adeo.com/users/sign_in). Go to settings and find ssh keys field. Create ssh keys and then follow [this instruction](https://git-scm.com/book/ru/v1/Git-%D0%BD%D0%B0-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%B5-%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D1%82%D0%BE%D0%B3%D0%BE-SSH-%D0%BA%D0%BB%D1%8E%D1%87%D0%B0) to add new key to the list. 

**Cloning**

Clone this project and setting project using newx command:

```
git clone ssh://git@gitlab.adeo.com:2222/loyalty-ru/loyalty-front.git

git clone ssh://git@gitlab.adeo.com:2222/loyalty-ru/loyalty-settings.git
```

**Installing dependencies**

Install all dependencies using `npm install` command.

`Note` that iff you can't install `angular-utils` package, you can download it [here](https://gitlab.adeo.com/angular/angular-utils ) and change line 17 of `package.json`: replace `"angular-utils": "git+https://gitlab.adeo.com/angular/angular-utils.git#v2.3.1"` with  `"angular-utils": “path to angular-utils”`

Don't forget to use `npm install` command for loyalty-settings.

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
