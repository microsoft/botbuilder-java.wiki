
# Build and Run Bot Builder SDK
If you want to understand how the Bot Builder SDK works or want to debug an issue, you'll want to get the source, build it, and use it locally with a bot project.

## Prerequisites
- [Git](https://git-scm.com/downloads)
- [Java](https://www.azul.com/downloads/zulu/)
- [Maven](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)

## Clone
Clone a copy of the repo:
```bash
git clone https://github.com/Microsoft/botbuilder-java.git
```
Change to the SDK's directory:
```bash
cd botbuilder-java
```

Now at the command prompt type:
```bash
mvn package
```

## Build and test locally
Maven will run the tests as part of the build but if you want to also build and run the connector sample you can do that with the following:
```bash
mvn clean install
mvn exec:java -pl samples/bot-connector-sample
```

To test the sample run the [Bot Framework Emulator](https://docs.microsoft.com/en-us/azure/bot-service/bot-service-debug-emulator) and connect to your bot. Make sure the AppId and Password you set in the emulator correspond to those in the sample code.