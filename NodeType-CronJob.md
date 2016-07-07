
Here you can see the content of the file [__cronjob.xml__](https://github.com/CloudOpting/cloudopting-manager/blob/e6abb8707d041b15d6193171b0461aea8e6ca95f/rest-component/src/main/resources/types/cronjob.xml) explained:
```xml
<NodeType name="CronJob" shape="ellipse" color="#ffffff" image="cron-jobs.png">
	<DerivedFrom typeRef="root" />
	<PropertiesDefinition element="CronJobProperties"
		type="tCronJobProperties" />
	<Interfaces>
		<Interface name="Install">
			<Operation name="compilePuppetTemplateHierarchy"></Operation>
		</Interface>
	</Interfaces>
</NodeType>
<NodeTypeImplementation nodeType="CronJob"
	name="CronJobImpl">
	<DeploymentArtifacts>
		<DeploymentArtifact name="CronJobPT.ftl"
			artifactType="PuppetTemplate" artifactRef="CronJobPT">
		</DeploymentArtifact>
	</DeploymentArtifacts>
</NodeTypeImplementation>
<ArtifactTemplate type="PuppetTemplate" id="CronJobPT">
	<ArtifactReferences>
		<ArtifactReference reference="Templates/CronJobPT.ftl"></ArtifactReference>
	</ArtifactReferences>
</ArtifactTemplate>
```


In the file [__CloudOptingTypes.xsd__](https://github.com/CloudOpting/cloudopting-manager/blob/e6abb8707d041b15d6193171b0461aea8e6ca95f/rest-component/src/main/resources/toscaTemplate/Types/CloudOptingTypes.xsd) we can find the types **tCronJobProperties** and **CronJobProperties** defined:
```xml
<xs:complexType name="tCronJobProperties">
		<xs:sequence>
			<xs:element name="name">
				<xs:complexType>
					<xs:simpleContent>
						<xs:extension base="xs:string">
							<xs:attribute name="title" fixed="Cron Job name"></xs:attribute>
							<xs:attribute name="formtype" fixed="string"></xs:attribute>
						</xs:extension>
					</xs:simpleContent>
				</xs:complexType>
			</xs:element>
			<xs:element name="minute">
				<xs:complexType>
					<xs:simpleContent>
						<xs:extension base="xs:string">
							<xs:attribute name="title" fixed="Minute"></xs:attribute>
							<xs:attribute name="formtype" fixed="string"></xs:attribute>
						</xs:extension>
					</xs:simpleContent>
				</xs:complexType>
			</xs:element>
			<xs:element name="hour">
				<xs:complexType>
					<xs:simpleContent>
						<xs:extension base="xs:string">
							<xs:attribute name="title" fixed="Hour"></xs:attribute>
							<xs:attribute name="formtype" fixed="string"></xs:attribute>
						</xs:extension>
					</xs:simpleContent>
				</xs:complexType>
			</xs:element>
			<xs:element name="date">
				<xs:complexType>
					<xs:simpleContent>
						<xs:extension base="xs:string">
							<xs:attribute name="title" fixed="Date"></xs:attribute>
							<xs:attribute name="formtype" fixed="string"></xs:attribute>
						</xs:extension>
					</xs:simpleContent>
				</xs:complexType>
			</xs:element>
			<xs:element name="month">
				<xs:complexType>
					<xs:simpleContent>
						<xs:extension base="xs:string">
							<xs:attribute name="title" fixed="Month"></xs:attribute>
							<xs:attribute name="formtype" fixed="string"></xs:attribute>
						</xs:extension>
					</xs:simpleContent>
				</xs:complexType>
			</xs:element>
			<xs:element name="weekday">
				<xs:complexType>
					<xs:simpleContent>
						<xs:extension base="xs:string">
							<xs:attribute name="title" fixed="Weekday"></xs:attribute>
							<xs:attribute name="formtype" fixed="string"></xs:attribute>
						</xs:extension>
					</xs:simpleContent>
				</xs:complexType>
			</xs:element>
			<xs:element name="user">
				<xs:complexType>
					<xs:simpleContent>
						<xs:extension base="xs:string">
							<xs:attribute name="title" fixed="User"></xs:attribute>
							<xs:attribute name="formtype" fixed="string"></xs:attribute>
						</xs:extension>
					</xs:simpleContent>
				</xs:complexType>
			</xs:element>
			<xs:element name="command">
				<xs:complexType>
					<xs:simpleContent>
						<xs:extension base="xs:string">
							<xs:attribute name="title" fixed="Command"></xs:attribute>
							<xs:attribute name="formtype" fixed="string"></xs:attribute>
						</xs:extension>
					</xs:simpleContent>
				</xs:complexType>
			</xs:element>
			<xs:element name="environment">
				<xs:complexType>
					<xs:simpleContent>
						<xs:extension base="xs:string">
							<xs:attribute name="title" fixed="Environment"></xs:attribute>
							<xs:attribute name="formtype" fixed="string"></xs:attribute>
						</xs:extension>
					</xs:simpleContent>
				</xs:complexType>
			</xs:element>
		</xs:sequence>
	</xs:complexType>
	<xs:element name="CronJobProperties" type="tCronJobProperties" />
```

The defined params have to match with the puppetfile [__CronJobPT.ftl__](https://github.com/CloudOpting/cloudopting-manager/blob/e6abb8707d041b15d6193171b0461aea8e6ca95f/rest-component/src/main/resources/toscaTemplate/Templates/CronJobPT.ftl)
```puppet
cron::job { '<#if name?has_content>${name}</#if>':
  <#if minute?has_content>minute => '${minute}',</#if>
  <#if hour?has_content>hour => '${hour}',</#if>
  <#if date?has_content>date => '${date}',</#if>
  <#if month?has_content>month => '${month}',</#if>
  <#if weekday?has_content>weekday => '${weekday}',</#if>
  <#if user?has_content>user => '${user}',</#if>
  <#if command?has_content>command => '${command}',</#if>
  <#if environment?has_content>environment => ${environment},</#if>
}
```

With this nodetype what we can see on the TOSCA IDE is the following: 
![image](https://cloud.githubusercontent.com/assets/10829055/16652140/bb4b66a0-4448-11e6-9236-7bbb0b448210.png)