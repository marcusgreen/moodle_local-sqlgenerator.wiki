## Moodle SQL Generator

### Why it is necessary
The Moodle install process discards Foreign Key (FK) relationships and field comments. I believe this is a legacy from the early days of Moodle when the main database was MySQL with ISAM tables which did not support enforcing PK/FK relationships. You can see and example of the final output at http://www.examulator.com/er.

### Limitations
This Local plugin was created purely to allow me to create database documentation and diagrams, it requires expert knowledge.  If you want support with it you can approach my employers Titus Learning http://www.tituslearning.com

### How it works
The plugin iterates all install.xml files and converts the xml into sql DDL statements that can be used to create Moodle tables. It could be used to generate SQL for individual plugins.

This output SQL plugin keeps the PK/FK relationships and it includes a small core modification to sql_generator.php so that field comments are preserved. The output SQL can be used to create a Moodle install with FK's in place by adding the following setting to the start of the SQL create tables script.

SET FOREIGN_KEY_CHECKS=0;

If you don't do this the script will not go to completion because it will try to set up relationships on tables that do not exist yet.

The output can be used with tools that reverse engineer database documentation. Two free tools that do this are Mysql Workbench and schemaspy.  

### Instructions

Install as per a standard plugin. You may want to do this with a Moodle install with no table prefix so the tables start with the name rather than mdl_.  Login to your Moodle instance and go to 
http://yourmoodledomain/local/sqlgenerator/

![Main Form](https://github.com/marcusgreen/moodle_local-sqlgenerator/blob/master/docs/images/sqlgenerator_form.png)

The default database name is the current database with _erd added to it.

Click the Generate button, and wait for the process to complete. Check the local\sqlgenerator\output folder for a new file called create_tables.sql.

The file has the following added at the top before the create tables code.

```
CREATE DATABASE  mdl40_erd_erd;
ALTER DATABASE mdl40_erd DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;
USE mdl40_erd;
SET FOREIGN_KEY_CHECKS=0;
;
```

### Appendix

#### Database compatibility

This plugin has only been tested with MySQL. Because it is designed to facilitate documentation there appears to be no benefit in supporting support for other databases.

MySQL Workbench

https://www.mysql.com/products/workbench/

### Schemaspy

http://schemaspy.org/

Copy from 
https://tracker.moodle.org/browse/MDL-49795

When a new version of Moodle is released I like to create an ER diagram of the database. I do this using some code to extract the SQL statements from the xml files
https://github.com/marcusgreen/moodle_local-sqlgenerator
And then import into MySQLWorkbench which has a "reverse engineer" facility to generate diagrams. These diagrams are dependent on the existence of Primary to Foreign Key relationships and there are places where this works well as can be seen in the Quiz diagram
http://www.examulator.com/er/components/quiz.png
However there are places where there appears to be missing relationships. I would like these to be added
to core moodle to improve documentation and to make it easier for me to generate diagrams. If referential integrity were ever set to be on it would of course help keep the data sensible but that is another issue.
To start with I have identified missing relationships between the tables course and course_sections and course and course_modules. These could be added to the file 
lib\db\install.xml
As text at the end of the course_module definition,course_section,course_completion definitions and course_completion_aggr_methd as follows.

`
&lt;KEY NAME=&quot;course_modules_course_id&quot; TYPE=&quot;foreign&quot; FIELDS=&quot;course&quot; REFTABLE=&quot;course&quot; REFFIELDS=&quot;id&quot; COMMENT=&quot;&quot;/&gt;
&lt;KEY NAME=&quot;course_section_course_id&quot; TYPE=&quot;foreign&quot; FIELDS=&quot;course&quot; REFTABLE=&quot;course&quot; REFFIELDS=&quot;id&quot; COMMENT=&quot;&quot;/&gt;
&lt;KEY NAME=&quot;course_completion_course_id&quot; TYPE=&quot;foreign&quot; FIELDS=&quot;course&quot; REFTABLE=&quot;course&quot; REFFIELDS=&quot;id&quot; COMMENT=&quot;&quot;/&gt;
&lt;KEY NAME=&quot;course_completion_aggr_metd_course_id&quot; TYPE=&quot;foreign&quot; FIELDS=&quot;course&quot; REFTABLE=&quot;course&quot; REFFIELDS=&quot;id&quot; COMMENT=&quot;&quot;/&gt;
The repository tables appear to be missing links
repository_instance_config looks like it needs
&lt;KEY NAME=&quot;repository_instance_config_repositoryid&quot; TYPE=&quot;foreign&quot; FIELDS=&quot;instanceid&quot; REFTABLE=&quot;repository_instances&quot; REFFIELDS=&quot;id&quot; COMMENT=&quot;&quot;/&gt;


This links with 
https://tracker.moodle.org/browse/MDL-30799
Which is about turning on referential integrity for developers

https://docs.moodle.org/dev/Database