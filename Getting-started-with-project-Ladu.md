Prerequisite
1. [Java 11](https://adoptopenjdk.net/)
2. [Maven 3.6.3](https://maven.apache.org/download.cgi?Preferred=ftp://ftp.osuosl.org/pub/apache/)

Steps for building the project
1. `git checkout https://github.com/gyaltso/Ladu.git`
2. `cd com.gyaltso.lcp.ladu`
3. `mvn clean install -DskipTests=true` and Wait for the build to complete
5. `cd com.gyaltso.lcp.ladu.branding/target/products` folder. 
6. Launch the custom IDE using the executable **ladu.exe**
7. Create a new **Ladu project** from the package explorer
8. Open the **.entites** file from the **entities** package, and add the Person entity specified below
```
entity Person {	
  @Id
  id Long	
  name String	
  address String	
}
```
9. On saving the editor, the following Spring Boot classes will be generated in the src-gen folder - Person.java, PersonController.java, PersonRepository.java, PersonService.java, MainApplication.java
10. Open the MainApplication.java, right-click->Run as->Java Application will launch the Sprint Boot application on port 8080.