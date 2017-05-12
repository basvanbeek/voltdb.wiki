## Application/Schema and Deployment Config

VoltDB logically divides your running application into two parts, the "Application/Schema" and the "Deployment Configuration". The idea is that the Deployment config is something that is unique to a deployment, such as node count, while the Application/Schema is the portable part of your application. Note that "Catalog" is often used in place of "Application/Schema". More on this below.

Deployment contains stuff like:

* Topology info: host count, k-factor, sites per host)
* Durability settings: Command log and snapshot settings.
* Security settings: SSL config, authentication config, user-level credentials.
* Export targets.

While Application/Schema contains stuff like:

* Database Schema (tables, streams, procedure metadata, etc)
* Database roles and permissions
* Stored Procedure code

For example, you can define a role and permissions for that role in DDL as part of the application, but you create a user and assign it to that role as part of the deployment config.

Both of these have single-file representations on disk. The Deployment config is represented by a single XML file, usually called "deployment.xml", and the Application/Schema is represented by a the Catalog Jar, a Java jarfile that contains stored procedure code, schema and metadata in one file.

Users can interact with Deployment files directly, or they can use VMC/VDM. Users shouldn't need to interact with Catalog files directly, except as part of a snapshot. In versions of VoltDB before 5.0, users _did_ create and use Catalog files directly. This is still supported, but is deprecated. 

## Deployment File Details

Linke to [XML Schema for Deployment file](https://github.com/VoltDB/voltdb/blob/master/src/frontend/org/voltdb/compiler/DeploymentFileSchema.xsd).

On VoltDB build, that schema file is processed using the JAXB XML tools into a bunch of Java classes to work with Deployment XML files. The Ant target `deployment_gen` handles this process. The files are output into the src/frontend/org/voltdb/compiler/deploymentfile package.

At startup the Deployment file is read in `RealVoltDB` in [`readDeploymentAndCreateStarterCatalogContext()`](https://github.com/VoltDB/voltdb/blob/master/src/frontend/org/voltdb/RealVoltDB.java#L2251).

## Catalog File Details

