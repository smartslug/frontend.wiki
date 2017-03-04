## 一、集成了mqtt cilent
### 1、参考了[smartslug/ngmqtt](https://github.com/smartslug/ngmqtt)
### 2、使用方法 
Download the package:

download using npm: npm install ngmqtt

download using bower: bower install ngmqtt

Modify your application to include ngmqtt in your application dependencies.


Example:

'

`var app = angular.module('<your-app>', ['ngmqtt']);`


`/*`
`Test Controller 1`
`*/`
`app.controller('testController1', ['$scope', '$interval', 'ngmqtt', function($scope, $interval, ngmqtt){`

    `var options = {`
        `clientId: "test",`
        `protocolId: 'MQTT',`
        `protocolVersion: 4`
    `};`
    `ngmqtt.connect('ws://127.0.0.1:8888', options);`

    `ngmqtt.listenConnection("testController1", function(){`
        `console.log("connected");`
        `ngmqtt.subscribe('topic4test');`

        `var i = 0;`
        `$interval(function() {`
            `ngmqtt.publish('topic4test', i.toString());`
            `i++;`
        `}, 300);`
    `});`

    `ngmqtt.listenMessage("testController1", function(topic, message){`
        `console.log("message received (Controller 1)");`
        `console.log(topic + ": " + message);`
    `});`
`}]);`
## 二、增加了socketio模块
### 1、参考[angularJS-socketIO](https://github.com/smartslug/angularJS-socketIO)
### 2、使用方法
1、在frontend\bower_components夹下创建一个新文件夹angularsocket,复制socket.io-1.3.2.js和angular-socket.js文件到angularsocket文件夹下

2、修改index.html 添加

    <script src="bower_components/angularsocket/angular-socket.js"></script>

    <script src="bower_components/angularsocket/socket.io-1.3.2.js"></script>

3、
`    var app = angular.module('myApp', [ 'socket.io' ]);`
        
        `app.config(function ($socketProvider) {`
            `$socketProvider.setConnectionUrl('http://localhost:8080');`
        `});`
        
        `app.controller('Ctrl', function Ctrl($scope, $socket) {`
            
            `$socket.on('echo', function (data) {`
                `$scope.serverResponse = data;`
            `});`
            
            `$scope.emitBasic = function emitBasic() {`
                `console.log('echo event emited');`
                `$socket.emit('echo', $scope.dataToSend);`
                `$scope.dataToSend = '';`
            `};`
         
            `$scope.emitACK = function emitACK() {`
                `$socket.emit('echo-ack', $scope.dataToSend, function (data) {`
                    `//se nao tivesse sido feito $apply`
                    `//a variavel $scope não seria reconhecida`
                    `$scope.serverResponseACK = data;`
                `});`
                `$scope.dataToSend = '';`
            `};`
        `});`
