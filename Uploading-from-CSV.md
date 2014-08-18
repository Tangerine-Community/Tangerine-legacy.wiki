**[Home](https://github.com/Tangerine-Community/Tangerine/wiki) > [References](https://github.com/Tangerine-Community/Tangerine/wiki#references) > [Uploading from CSV]()**

Tangerine allows users to upload CSV files in order to quickly create assessments. The uploader is simple to use, and the syntax used to create an assessment is also minimalist.

**Table of Contents**

* [1. Syntax]()
  * [1.1: Making an Assessment]()
  * [1.2: Making a Subtest]()
  * [1.3: Making a Question]()
* [2. Fixing Errors]()

# 1. Syntax
Assessments are essentially composed of subtests, subtests of questions, and questions of options. This nested structure is reflected in the CSV files through indentation. Additional indentation signals that the indented lines are a component of the less indented line above.

##1.1: Making an Assessment
Let's make an assessment called "My Assessment". You can include:

|Attribute|Description|Optional|Default|Example|
|---------|-----------|--------|-------|-------|
|name|Name of assessment|YES|'Untitled Assessment'|'My Assessment',,|
|assessmentId|ID by which the assessment is referenced in Tangerine|YES|Dynamically generated|,assessmentID,3834-3454-3232-3434|
|sequences|order in which subtests will be presented. You may specify more than one in subsequent cells|YES|Order of subtests|,sequences,1 2 3 4, 1 4 2 3, 3 1 2 4|
|archived|whether to store the test as archived|YES|false|,archived,true|

So then if we wanted to include all these options, our assessment declaration would look like:
```
'My Assessment',,
,assessmentID,3834-3454-3232-3434
,sequences,1 2 3 4, 1 4 2 3, 3 1 2 4
,archived,true
```
Trailing commas are ignored.