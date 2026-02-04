# Пример Dagger

Java 8

````shell
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-amd64
````

Запуск:

````shell
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-amd64
./mvnw compile exec:java -Dexec.mainClass="example.dagger.CoffeeApp"

~ ~ ~ heating ~ ~ ~
=> => pumping => =>
 [_]P coffee! [_]P 
````

# Сборка FAT jar файла

Сборка:

````shell
./mvnw clean package
````

Запуск:

````shell
/usr/lib/jvm/java-1.8.0-openjdk-amd64/bin/java -jar target/coffee-0.0.1.jar
~ ~ ~ heating ~ ~ ~
=> => pumping => =>
[_]P coffee! [_]P 

````
