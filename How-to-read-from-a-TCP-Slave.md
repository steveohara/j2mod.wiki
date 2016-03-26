There are two methods for reading data from a Modbus Slave;

* Simple - use the Facade package methods to hide all the moving parts and only supports the major Function Codes
* Less Simple - provide all the components as used by the Simple approach but will allow you greater control over the process, connection and the more exotic Function Codes

## Simple
#### Connect
    ModbusTCPMaster master;
    try {
        master = new ModbusTCPMaster(<address>, <port>, <timeout>);
        master.connect();
    }
    catch (Exception e) {
        logger.error("Cannot connect to slave - %s", e.getMessage()));
    }

## 
#### Read Coil
    master.readCoils(<unit id>, <coil ref>, <count>);

#### Read Discretes
    master.readInputDiscretes(<unit id>, <discrete ref>, <count>);

#### Read Input Registers
    master.readInputInputRegisters(<unit id>, <discrete ref>, <count>);

#### Read Holding Registers
    master.readMultipleRegisters(<unit id>, <discrete ref>, <count>);

#### Disconnect
    if (master != null) {
        master.disconnect();
    }

## Less Simple

    ModbusTCPTransport transport = null;
    ModbusTCPTransaction trans;
    try {
        // Create a socket to use
        Socket socket = new Socket(<address>, <port>);
        transport = new ModbusTCPTransport(socket);
        ModbusRequest req = null;

        // Prepare the request
        switch (<function code>) {
            case Modbus.READ_COILS:
                req = new ReadCoilsRequest(<register>, <count>);
                break;
            case Modbus.READ_INPUT_DISCRETES:
                req = new ReadInputDiscretesRequest(<register>, <count>);
                break;
            case Modbus.READ_INPUT_REGISTERS:
                req = new ReadInputRegistersRequest(<register>, <count>);
                break;
            case Modbus.READ_HOLDING_REGISTERS:
                req = new ReadMultipleRegistersRequest(<register>, <count>);
                break;
            default:
                throw new Exception(String.format("Request type %d is not supported by the test harness", <function code>));
        }
        req.setUnitID(<unit id>);

        // Prepare the transaction
        trans = (ModbusTCPTransaction)transport.createTransaction();
        trans.setRequest(req);
        trans.setReconnecting(true);

        // Execute the transaction
        trans.execute();
        return trans.getResponse();
    }
    catch (Exception e) {
        logger.debug(e.getMessage());
    }
    finally {
        if (transport != null) {
            try {
                transport.close();
            }
            catch (IOException e) {
                logger.error(e.getMessage());
            }
        }
    }
