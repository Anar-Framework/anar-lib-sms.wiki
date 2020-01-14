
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