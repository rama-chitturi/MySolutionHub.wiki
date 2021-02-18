`<?xml version="1.0" encoding="UTF-8"?>`

`<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">`

`<suite name="Suite">`

	<Parameters name="Parameter_name" value="Parameter_value"></Parameters> <!-- Acts as global parameter for all Tests -->
	
	<test thread-count="5" name="Test">

	<Parameters name="Parameter_name" value="Parameter_value"></Parameters> <!-- Acts as parameter for this Test -->
	
		<classes>
		
			<class name="com.testTestNG.TestNGGroupsCheck" />
			
		</classes>

	</test> <!-- Test -->
	
		<test thread-count="5" name="Test2">

	<Parameters name="Parameter_name" value="Parameter_value"></Parameters> <!-- Acts as parameter for this Test -->
	
		<classes>
		
			<class name="com.testTestNG.TestNGGroupsCheck" />
			
		</classes>

	</test> <!-- Test -->
	
`</suite> <!-- Suite -->`
