> SITE IS UNDER ACTIVE DEVELOPMENT

## Installing

Make sure you have [**Maven**](https://maven.apache.org/) and [**Java 8**](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) installed on your computer.

### Download

    $ git clone https://github.com/HelixNetwork/pendulum.git

### Build

Build an executable jar at the `target` directory using maven.

    $ cd pendulum
    $ mvn clean package

### Launch Full node

    java -jar target/pendulum-<VERSION>.jar -p 8085

### Launch Validator node
Launching a node as a validator first requires to generate a 64 character hex string, that is used as a seed for key generation. You will find the public key in the last line of the `validator.key` file contained in the resources directory. If you wish to act as a validator, please send a request to dt@hlx.ai containing your public key.
    
    java -jar target/pendulum-<VERSION>.jar -p 8085 --validator <pathToValidatorSeed>
    