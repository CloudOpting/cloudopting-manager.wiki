
Here you can see the content of the file [__mongodbdb.xml__](https://github.com/CloudOpting/cloudopting-manager/blob/e6abb8707d041b15d6193171b0461aea8e6ca95f/rest-component/src/main/resources/types/mongodbdb.xml) explained:
```xml
<NodeType name="MongoDBDatabase" shape="ellipse" color="#332299" image="docker.png">
	<DerivedFrom typeRef="root" />
	<PropertiesDefinition element="MongoDBDatabaseProperties"
		type="tMongoDBDatabaseProperties" />
	<Interfaces>
		<Interface name="Install">
			<Operation name="compilePuppetTemplateHierarchy"></Operation>
		</Interface>
	</Interfaces>
</NodeType>
<NodeTypeImplementation nodeType="MongoDBDatabase"
	name="MongoDBDatabaseImpl">
	<DeploymentArtifacts>
		<DeploymentArtifact name="MongoDBDatabasePT.ftl"
			artifactType="PuppetTemplate" artifactRef="MongoDBDatabasePT">
		</DeploymentArtifact>
	</DeploymentArtifacts>
</NodeTypeImplementation>
<ArtifactTemplate type="PuppetTemplate" id="MongoDBDatabasePT">
	<ArtifactReferences>
		<ArtifactReference reference="Templates/MongoDBDatabasePT.ftl"></ArtifactReference>
	</ArtifactReferences>
</ArtifactTemplate>
```



In the file [__CloudOptingTypes.xsd__](https://github.com/CloudOpting/cloudopting-manager/blob/e6abb8707d041b15d6193171b0461aea8e6ca95f/rest-component/src/main/resources/toscaTemplate/Types/CloudOptingTypes.xsd) we can find the types **tMongoDBDatabaseProperties** and **MongoDBDatabaseProperties** defined:
```xml
	<xs:complexType name="tMongoDBDatabaseProperties">
		<xs:sequence>
			<xs:element name="password">
				<xs:complexType>
					<xs:simpleContent>
						<xs:extension base="xs:string">
							<xs:attribute name="title" fixed="DB password"></xs:attribute>
							<xs:attribute name="formtype" fixed="string"></xs:attribute>
						</xs:extension>
					</xs:simpleContent>
				</xs:complexType>
			</xs:element>
			<xs:element name="user">
				<xs:complexType>
					<xs:simpleContent>
						<xs:extension base="xs:string">
							<xs:attribute name="title" fixed="DB user"></xs:attribute>
							<xs:attribute name="formtype" fixed="string"></xs:attribute>
						</xs:extension>
					</xs:simpleContent>
				</xs:complexType>
			</xs:element>
			<xs:element name="dbname">
				<xs:complexType>
					<xs:simpleContent>
						<xs:extension base="xs:string">
							<xs:attribute name="title" fixed="DB name"></xs:attribute>
							<xs:attribute name="formtype" fixed="string"></xs:attribute>
						</xs:extension>
					</xs:simpleContent>
				</xs:complexType>
			</xs:element>
		</xs:sequence>
	</xs:complexType>
	<xs:element name="MongoDBDatabaseProperties" type="tMongoDBDatabaseProperties" />
```


The defined params have to match with the puppetfile [__MongoDBDatabasePT.ftl__](https://github.com/CloudOpting/cloudopting-manager/blob/e6abb8707d041b15d6193171b0461aea8e6ca95f/rest-component/src/main/resources/toscaTemplate/Templates/MongoDBDatabasePT.ftl)
```puppet
mongodb_database { '<#if dbname?has_content>${dbname}</#if>':
      <#if user?has_content>user    => '${user}',</#if>
      <#if password?has_content>password => ${password},</#if>
      require => Class['mongodb::server']
}
```

With this nodetype what we can see on the TOSCA IDE is the following: 
![image](https://cloud.githubusercontent.com/assets/10829055/16652190/207f13b4-4449-11e6-9ade-bd02e2b32373.png)