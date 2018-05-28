服务器为外部配置（名称 - 值对或同等YAML内容）提供了一个HTTP，基于资源的API。 

pom.xml

     	<!--添加相关依赖-->
     	<dependency>
    		<groupId>org.springframework.cloud</groupId>
    	<artifactId>spring-cloud-config-server</artifactId>
    	</dependency>



服务器可以使用@EnableConfigServer批注轻松嵌入到Spring Boot应用程序中。 所以这个程序是一个配置服务器：

ConfigServer.java. 
~~~java
    @SpringBootApplication
    @EnableConfigServer
    public class ConfigServer {
      public static void main(String[] args) {
        SpringApplication.run(ConfigServer.class, args);
      }
    }

~~~
与所有Spring Boot应用程序一样，它默认在端口8080上运行，但您可以通过各种方式将其切换到常规端口8888。 最简单的方法是设置默认的配置库，方法是使用spring.config.name = configserver启动它（在Config Server jar中有一个configserver.yml）。 另一种方法是使用自己的application.properties，例如

application.properties. 

    server.port: 8888
    spring.cloud.config.server.git.uri: file://${user.home}/config-repo

其中${user.home}/config-repo是包含YAML和属性文件的git仓库。

在Windows中，如果文件URL为绝对驱动器前缀，例如file:///${user.home}/config-repo，则需要额外的“/”。

以下是上面示例中创建git仓库的方法：

    $ cd $HOME
    $ mkdir config-repo
    $ cd config-repo
    $ git init .
    $ echo info.foo: bar > application.properties
    $ git add -A .
    $ git commit -m "Add application.properties"

使用本地文件系统进行git存储库仅用于测试。使用服务器在生产环境中托管配置库。

如果您只保留文本文件，则配置库的初始克隆将会快速有效。如果您开始存储二进制文件，尤其是较大的文件，则可能会遇到服务器中第一个配置请求和/或内存不足错误的延迟。
