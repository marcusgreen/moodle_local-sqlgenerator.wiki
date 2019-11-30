## Moodle SQL Generator

This Moodle local plugin iterates all install.xml files and converts the xml into sql DDL statements that can be used to create Moodle tables. When core Moodle does this it discards Foreign Key (FK) relationships and field comments. This plugin keeps the FK relationships and it includes a small core modification to sql_generator.php so that field comments are preserved. The output can be used with tools that reverse engineer database documentation. Two free tools that do this are Mysql Workbench and schemaspy.

### Instructions

Install as per a standard plugin. You may want to do this with a Moodle install with no table prefix so the tables start with the name rather than mdl_.  Login to your Moodle instance and go to 
http://yourmoodledomain/local/sqlgenerator/

Click the Generate button, and wait for the process to complete. Check the local\sqlgenerator\output folder for a new file called create_tables.sql.

###Import tables to MySQL
The sql will not 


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


&lt;KEY NAME=&quot;course_modules_course_id&quot; TYPE=&quot;foreign&quot; FIELDS=&quot;course&quot; REFTABLE=&quot;course&quot; REFFIELDS=&quot;id&quot; COMMENT=&quot;&quot;/&gt;
&lt;KEY NAME=&quot;course_section_course_id&quot; TYPE=&quot;foreign&quot; FIELDS=&quot;course&quot; REFTABLE=&quot;course&quot; REFFIELDS=&quot;id&quot; COMMENT=&quot;&quot;/&gt;
&lt;KEY NAME=&quot;course_completion_course_id&quot; TYPE=&quot;foreign&quot; FIELDS=&quot;course&quot; REFTABLE=&quot;course&quot; REFFIELDS=&quot;id&quot; COMMENT=&quot;&quot;/&gt;
&lt;KEY NAME=&quot;course_completion_aggr_metd_course_id&quot; TYPE=&quot;foreign&quot; FIELDS=&quot;course&quot; REFTABLE=&quot;course&quot; REFFIELDS=&quot;id&quot; COMMENT=&quot;&quot;/&gt;
The repository tables appear to be missing links
repository_instance_config looks like it needs
&lt;KEY NAME=&quot;repository_instance_config_repositoryid&quot; TYPE=&quot;foreign&quot; FIELDS=&quot;instanceid&quot; REFTABLE=&quot;repository_instances&quot; REFFIELDS=&quot;id&quot; COMMENT=&quot;&quot;/&gt;


This links with 
https://tracker.moodle.org/browse/MDL-30799
Which is about turning on referantial integrity for developers