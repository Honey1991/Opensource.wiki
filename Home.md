### Key configuration

1. Include below lines as part of your application context

`<bean id="dynamicPropertyLoader" class="com.common.resource.DynamicPropertyLoader"
		init-method="init">
		<constructor-arg type="String" value="/media/<filepath>"></constructor-arg>
		<constructor-arg type="String" value="<filename>.properties"></constructor-arg>
	</bean>`
	

###  Autowire EventMapper class where property is supposed to be read

`@Autowired
	EventMapper eventMapper;`
  
###  Access property values
`eventMapper.getProperties().get("<fileName>").getProperty("<Property Keyname>")
`
### Feel free to contribute
himanshu.tiwari@incededmindedmachines.com