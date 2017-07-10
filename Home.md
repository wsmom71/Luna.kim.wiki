# Node.js install for mac os x 

## 1. node, node_modules delete

* `ls -l /usr/local/lib/node*`
* `rm -r /usr/local/lib/node`
* `rm -r /usr/local/include/node`
* `rm -r /usr/local/lib/node_modules`
* `rm /usr/local/bin/node*`
* `rm -r /usr/local/node*`

# 2. brew uninstall node

# 3. etc delete 
* `sudo rm /usr/local/bin/npm`
* `sudo rm /usr/local/share/man/man1/node.1`
* `sudo rm /usr/local/lib/dtrace/node.d`
* `sudo rm -rf ~/.npm`
* `sudo rm -rf ~/.node-gyp`
* `sudo rm /opt/local/bin/node`
* `sudo rm /opt/local/include/node`
* `sudo rm -rf /opt/local/lib/node_modules`

## 4. nvm install 
`$ curl https://raw.githubusercontent.com/creationix/nvm/v0.30.2/install.sh | bash`

## 5. shell reloading
` $ source ~/.bash_profile`

## 6. check version nvm
  `$ nvm --version`

## 7. nvm new version install
  `$ nvm install stable`

## 8.nvm list check 
  `$ nvm ls-remote`

## 9.nvm install test 
  `$ npm install -g grunt-cli`


## 10. http server install 
  `$ npm install http-server -g`



## 11. web server start
   `$ http-server`
  * http://127.0.0.1:8080
  * http://10.211.55.2:8080
  * http://10.37.129.2:8080

## 12. internet browser index.html call 
    `http://127.0.0.1:8080`

