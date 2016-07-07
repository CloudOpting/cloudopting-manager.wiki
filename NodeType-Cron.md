
Here you can see the content of the file [__cron.xml__](https://github.com/CloudOpting/cloudopting-manager/blob/e6abb8707d041b15d6193171b0461aea8e6ca95f/rest-component/src/main/resources/types/cron.xml) explained:
```xml
<NodeType name="Cron" shape="ellipse" color="#ffffff" image="cron.png">
	<DerivedFrom typeRef="root" />
	<PropertiesDefinition element="CronProperties"
		type="tCronProperties" />
	<Interfaces>
		<Interface name="Install">
			<Operation name="compilePuppetTemplateHierarchy"></Operation>
		</Interface>
	</Interfaces>
</NodeType>
<NodeTypeImplementation nodeType="Cron"
	name="CronImpl">
	<DeploymentArtifacts>
		<DeploymentArtifact name="CronPT.ftl"
			artifactType="PuppetTemplate" artifactRef="CronPT">
		</DeploymentArtifact>
		<DeploymentArtifact artifactType="PuppetModule"
			artifactRef="CronPM">
		</DeploymentArtifact>
	</DeploymentArtifacts>
</NodeTypeImplementation>
<ArtifactTemplate type="PuppetTemplate" id="CronPT">
	<ArtifactReferences>
		<ArtifactReference reference="Templates/CronPT.ftl"></ArtifactReference>
	</ArtifactReferences>
</ArtifactTemplate>
<ArtifactTemplate type="PuppetModule" id="CronPM">
	<Properties
		xmlns:co="http://docs.oasis-open.org/tosca/ns/2011/12/CloudOptingTypes">
		<co:PuppetModuleProperties>
			<co:module>rmueller-cron</co:module>
			<co:git>https://github.com/roman-mueller/rmueller-cron</co:git>
		</co:PuppetModuleProperties>
	</Properties>
</ArtifactTemplate>
```

In the file [__CloudOptingTypes.xsd__](https://github.com/CloudOpting/cloudopting-manager/blob/e6abb8707d041b15d6193171b0461aea8e6ca95f/rest-component/src/main/resources/toscaTemplate/Types/CloudOptingTypes.xsd) we can find the types **tCronProperties** and **CronProperties** defined:
```xml
	<xs:complexType name="tCronProperties">
		<xs:sequence>
			<xs:element name="installed">
				<xs:complexType>
					<xs:simpleContent>
						<xs:extension base="xs:boolean">
							<xs:attribute name="title" fixed="Have to install?"></xs:attribute>
							<xs:attribute name="formtype" fixed="boolean"></xs:attribute>
						</xs:extension>
					</xs:simpleContent>
				</xs:complexType>
			</xs:element>
		</xs:sequence>
	</xs:complexType>
	<xs:element name="CronProperties" type="tCronProperties" />
```


The defined params have to match with the puppetfile [__CronPT.ftl__](https://github.com/CloudOpting/cloudopting-manager/blob/e6abb8707d041b15d6193171b0461aea8e6ca95f/rest-component/src/main/resources/toscaTemplate/Templates/CronPT.ftl)
```puppet
class{'cron':
<#if installed?has_content>package_ensure => 'installed',</#if>
 
}
```

With this nodetype what we can see on the TOSCA IDE is the following:
![image](https://cloud.githubusercontent.com/assets/10829055/16652101/7cfdef3a-4448-11e6-9aa5-a0d03ad6168e.png)

