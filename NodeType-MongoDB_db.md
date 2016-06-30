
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