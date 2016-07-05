From v2.2.0 this has become an almost trivial operation.
j2mod supports running multiple simultaneous slaves using multiple transports and supporting multiple process images and unit identities.

So let's get the vocabulary sorted;

* Slave - this is a Modbus end point, a device that will communicate with a Master
* Transport - TCP, UDP or Serial (RTU/ASCII)
* Process Image - a set of registers
* Unit ID - a unique identity number (0-255) that allows a single Slave to support multiple devices

## Creating a Slave

The pattern is as follows;

* Create a ModbusSlave from the ModbusSlaveFactory
* Add ProcessImage objects to it
* Open the slave (make it start listening on the port)
* ...
* Close the slave

#### Create a single TCP Slave
    ProcessImage image = makeMyProcessImage();

    ModbusSlave slave = ModbusSlaveFactory.createTCPSlave(502, 5);
    slave.addProcessImage(image);
    slave.addProcessImage(image1);
    slave.open();
    .....
    slave.close();

#### Create a single TCP Slave and use the factory to close everything later
    ProcessImage image = makeMyProcessImage();

    ModbusSlave slave = ModbusSlaveFactory.createTCPSlave(502, 5);
    slave.addProcessImage(image);
    slave.addProcessImage(image1);
    slave.open();
    .....
    ModbusSlaveFactory.close(); // Closes all slaves (means we don't have to carry around a reference to the slave)

#### Create multiple Slaves
    ProcessImage image = makeMyProcessImage();
    ProcessImage image1 = makeMyProcessImageAgain();

    ModbusSlave slave502 = ModbusSlaveFactory.createTCPSlave(502, 5);
    slave502.addProcessImage(image);
    slave502.addProcessImage(image1);
    slave502.open();
    ModbusSlave slave503 = ModbusSlaveFactory.createUDPSlave(503);
    slave503.addProcessImage(image);
    slave503.open();
    .....
    ModbusSlaveFactory.close();
