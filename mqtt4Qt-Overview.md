# mqtt4Qt Overview

### The objective of the project
The mqtt4Qt library intends to provide a simple API base on libmosquitto to develop easily a mqtt application with Qt.
The main point is the QMqttClient class that acts as a Qt wrapper for the mosqpp::mosqtuitopp class and provide mqtt networking signals and slots.
The objective is to hide the mosqpp::mosquittopp class by inheriting it privately, and provide signals/slots that will call the libmosquitto functions in background. In this way, the Qt developers have not to know how the libmosquitto works, and it simplify the development.
  

For now, the mqtt4Qt library provides two classes: 
- QMqttClient : represents the communication point with the mqtt broker
- QMqttMessage : represents a received or to be sent mqtt message

