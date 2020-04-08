The import file used is text delimited format, and UTF-8 encoded.

The import file contains two columns:
|COLUMN ORDER|COLUMN HEADER|DESCRIPTION|REQUIRED|EXAMPLE|
|---------------|-------------|---------|----------|----------|
|1|COURSE_IDNUMBER|This is the Moodle Course ID Number. The ID number of a course is used when matching the results against the imported course and is not displayed anywhere to the user in Moodle. All course when imported using [moodle-tool_uploadpage](https://github.com/lushonline/moodle-tool_uploadpage) have an immutable COURSE_IDNUMBER|Yes|1b49aa30-e719-11e6-9835-f723b46a2688|
|2|USER_USERNAME|This is the Moodle Users username.|Yes|Student|
