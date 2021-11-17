To start getting some data related with crypto we need to create a broker with the command make:broker {{broker_name}}
This command will create a class, now to get this up and running we have some options.
1 - Extend this new Class from a class called SimulatorBroker, this will config your broker as a simulator, you can override the methods you want if you need other behaviour in the simulator.
2 - Extend this new class from a class called cctxBroker, this class already have configs for many exchanges, to check if your exchange is available in this class check here: https://ccxt.readthedocs.io/en/latest/manual.html#exchanges , if it is you just need to implement the constructor in your new class calling the right exchange and passing the api keys.
3 - Create a broker from scratch, you just need to implement BrokerInterface to know which methods you need to have.


The brokers provided by the ccxt packages can be installed extending the cctxBroker class, the exchanges available to be implemented with this package are:
https://ccxt.readthedocs.io/en/latest/manual.html#exchanges