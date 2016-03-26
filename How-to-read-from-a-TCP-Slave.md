There are two methods for reading data from a Modbus Slave;

* Simple - use the Facade package methods to hide all the moving parts and only supports the major Function Codes
* Less Simple - provide all the components as used by the Simple approach but will allow you greater control over the process, connection and the more exotic Function Codes

### Simple
#### Connect
    ModbusTCPMaster master;
    try {
        master = new ModbusTCPMaster(<address>, <port>, <timeout>);
        master.connect();
    }
    catch (Exception e) {
        logger.error("Cannot connect to slave - %s", e.getMessage()));
    }

#### Read Coil
    master.readCoils(<unit id>, <coil ref>, <count>);

#### Read Discretes
    master.readInputDiscretes(<unit id>, <discrete ref>, <count>);

#### Read Input Registers
    master.readInputInputRegisters(<unit id>, <discrete ref>, <count>);

#### Read Holding Register
    master.readMultipleRegisters(<unit id>, <discrete ref>, <count>);

#### Disconnect
    if (master != null) {
        master.disconnect();
    }

