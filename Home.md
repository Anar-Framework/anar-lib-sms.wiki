### Kannel SMS Gateway
The Kannel Open Source WAP and SMS gateway works as both an SMS gateway, for implementing keyword based services via GSM text messages, and a WAP gateway, via UDP. The SMS part is fairly mature, the WAP part is early in its development. In this release, the GET request for WML pages and WMLScript files via HTTP works,	including compilation for WML and WMLScript to binary forms. Only the data call bearer (UDP) is supported, not SMS.

# Use as a Module
#### Usage Guide

```
		<dependency>
	               <groupId>af.gov.anar.lib.sms</groupId>
	                <artifactId>anar-lib-sms</artifactId>
                        <version>${project.version}</version>
		</dependency>

```

Add following properties in application.properties

```$xslt
#sms kannel config
anar-kannel.sms.base-url=http://localhost:13013/cgi-bin/sendsms?
anar-kannel.sms.username=badar
anar-kannel.sms.password=tester
```


### Available Endpoints


```$xslt

/api/sms   : returns all sms logs
/api/sms/send : send sms object from sender to receiver 
/api/sms/delete/{id} : delete a sms
/api/sms/deleteall : delete all sms logs

```

# Use as a Library 

#### Usage Guide

1-  Add this dependency to your pom.xml

```
		<dependency>
	               <groupId>af.gov.anar.lib.sms</groupId>
	                <artifactId>anar-lib-sms</artifactId>
                        <version>${project.version}</version>
		</dependency>

```

2 - Autowire the service 

```
    @Autowired
    private ISmsService service;
```

3- Call your need methods
