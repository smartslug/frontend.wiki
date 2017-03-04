Welcome to the frontend wiki!
## 一、集成了mqtt cilent
### 1、参考了smartslug/ngmqtt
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
