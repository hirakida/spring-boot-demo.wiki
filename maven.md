# mvnコマンド

projectの雛形を作る
```
$ mvn -B archetype:generate -DgroupId=com.example -DartifactId=spring-boot-sandbox -Dversion=0.0.1-SNAPSHOT -DarchetypeArtifactId=maven-archetype-quickstart
```

appを起動する
```
$ mvn spring-boot:run`
```

jarファイルを作る
```
$ mvn package
```

jarを実行する
```
$ java -jar target/xxxx-XXXX.jar
$ java -jar target/xxxx-XXXX.jar --server.port=XXXX
```
