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
``
<KEY NAME="course_modules_course_id" TYPE="foreign" FIELDS="course" REFTABLE="course" REFFIELDS="id" COMMENT=""/>
<KEY NAME="course_section_course_id" TYPE="foreign" FIELDS="course" REFTABLE="course" REFFIELDS="id" COMMENT=""/>
<KEY NAME="course_completion_course_id" TYPE="foreign" FIELDS="course" REFTABLE="course" REFFIELDS="id" COMMENT=""/>
<KEY NAME="course_completion_aggr_metd_course_id" TYPE="foreign" FIELDS="course" REFTABLE="course" REFFIELDS="id" COMMENT=""/>
The repository tables appear to be missing links
repository_instance_config looks like it needs
<KEY NAME="repository_instance_config_repositoryid" TYPE="foreign" FIELDS="instanceid" REFTABLE="repository_instances" REFFIELDS="id" COMMENT=""/>
This links with 
https://tracker.moodle.org/browse/MDL-30799
Which is about turning on referantial integrity for developers