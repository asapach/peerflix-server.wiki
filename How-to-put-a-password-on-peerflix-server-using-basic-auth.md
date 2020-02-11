# How to put a password on peerflix server using basic-auth
This is a guide for putting a password on peerflix-server without using squit or Nginx. 

Tested on Ubuntu 16.04
## Prerequirements
You need to install `basic-auth` and `nano`

`npm install basic-auth`

`apt-get -y install nano`

## Close peerflix-server if it is running
* if you have started peerflix-server with the command `peerflix-server` then click `Ctrl` + `C` 

or

* if you are running peerflix-server with forever `forever stop $(which peerflix-server)`
## Adding Password
Open the file `index.js` with `nano`

`nano /usr/lib/node_modules/peerflix-server/server/index.js`

and replace

> 16. api.use(function (req, res, next) {
> 1.   res.header('Access-Control-Allow-Origin', '*');
> 1.   res.header('Access-Control-Allow-Methods', 'OPTIONS, POST, GET, PUT, DELETE');
> 1.   res.header('Access-Control-Allow-Headers', 'Origin, X-Requested-With, Content-Type, Accept');

to

> 16. var basicAuth = require('basic-auth');
> 1. var dvnuser = 'your_user';
> 1. var dvnpass = 'your_pass';
> 1. api.use(function (req, res, next) {
> 1. function unauthorized(res) {
> 1. res.set('WWW-Authenticate', 'Basic realm=Authorization Required');
> 1. return res.send(401);
> 1. };
> 1. var user = basicAuth(req);
> 1. if (!user || !user.name || !user.pass) {
> 1. return unauthorized(res);
> 1. };
> 1. if (user.name === dvnuser && user.pass === dvnpass) {
> 1. res.header('Access-Control-Allow-Origin', '*');
> 1. res.header('Access-Control-Allow-Methods', 'OPTIONS, POST, GET, PUT, DELETE');
> 1. res.header('Access-Control-Allow-Headers', 'Origin, X-Requested-With, Content-Type, Accept');
> 1. return next();
> 1. } else {
> 1. return unauthorized(res);
> 1. };

P.S.: replace `your_ user` and `your_pass` with your desired username and password

Click `Ctrl` + `X` then click two times `enter` to exit
## Restarting peerflix-server
* You can start peerflix-server normally with `peerflix-server` command

or
* You can start peerflix-server using forever `forever start $(which peerflix-server)`