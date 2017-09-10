# Welcome to the Neo4USE wiki!

## Installation
1. Before cloning the project, make sure you have _Git_, _Maven_ and _Neo4J_ (latest 3.x version) installed.
2. Import the project into Eclipse. Select Project - Properties - Java Build Path - Projects and make sure the USE project is present and accessible. If not, click Add... to import it.
3. Navigate to the project folder using the command line and execute `mvn dependency:copy-dependencies`. After the command is executed, you will see `jar` files under `target/`. Copy all these files to the `lib/plugins/neo4j` directory under USE's folder. This only needs to be done once every library update.
4. To make the plug-in, choose File - Export... - JAR File and select the project's directory (`Neo4USE`). Under _Select the export destination_, choose USE's plug-in directory (`lib/plugins/neo4use.jar`). Then, under _JAR Manifest Specification_, select _Use existing manifest from workspace_ and browse to `/Neo4USE/META-INF/MANIFEST.MF`. Finally, click _Finish_. 

## Usage
1. Start USE.
2. Load a model and create some object by pressing `F7` or open a script using the plug-in's button.
3. Select `Export to Neo4J`. 
4. Wait for the process to complete. Your Neo4J database is now under `C:\Users\<your username>\databases\my_graph.db\` on Windows or `~/databases/my_graph.db/` on Linux.
5. Change Neo4J's config file to use this new database: Open `neo4j.conf` and make the following changes. Uncomment the lines if necessary:
```
dbms.active_database=my_graph.db
dbms.directories.data=<your database folder, not including the databases and my_graph.db part>
```
6. Start Neo4J and open the web interface. You should see the newly-created nodes.