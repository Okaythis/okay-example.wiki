While using bintray to distribute artifacts, use the following settings to add dependencies in your project.

Firstly, add the bintray repository to the `repositories` section in `pom.xml`:
```xml
<repositories>
    <repository>
        <snapshots>
          <enabled>false</enabled>
        </snapshots>
        <id>bintray-okaythis-maven</id>
        <name>bintray</name>
        <url>https://dl.bintray.com/okaythis/maven</url>
    </repository>
</repositories>
```

Then add the `multi-tenant-gateway-client` dependency:
```xml
<dependency>
    <groupId>com.protectoria.pss</groupId>
    <artifactId>multi-tenant-gateway-client</artifactId>
    <version>1.0.3</version>
</dependency>
```

The latest version is **1.0.3**
