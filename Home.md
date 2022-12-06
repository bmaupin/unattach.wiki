#### Install dependencies

https://github.com/bmaupin/unattach#dependencies

```
sdk install java 16.0.2-open
sdk install maven
```

#### Build

https://github.com/bmaupin/unattach#build--run

```
mvn clean package
```

#### Run

```
sdk use java 16.0.2-open && java -jar target/client-3.4.2-jar-with-dependencies.jar