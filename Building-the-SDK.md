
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
mvn clean install
```

## Build and test samples
The samples are includes in the Java SDK repo.  Each is a stand alone Maven project.  You can open an run each in your IDE of choice, or use Maven to build and run from the command line.  Please refer to the README located in each sample folder for details.