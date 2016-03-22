### Library installation and dependecies

TODO


### First steps with developing with mqtt4Qt

    #include <QMqttClient.h>
    //....
    QMqttClient* client = new QMqttClient("myclient", QHostAddress::LocalHost, 1883, this);
    client->connect();
    //....
    client->disconnect();