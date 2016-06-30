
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