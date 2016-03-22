### Library installation and dependecies

TODO


### First steps with developing with mqtt4Qt

With mqtt4Qt, it is very simple to create a mqtt application that connects to a broker, subscribes / unsubscribes topics, and publish messages.

At first, you might want to connect your application to a broker :


    #include <QMqttClient.h>
    //....
    QMqttClient* client = new QMqttClient("myclient", QHostAddress::LocalHost, 1883, this);
    client->connect();
    //....
    client->disconnect();


TODO !