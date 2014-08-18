**[Home](https://github.com/Tangerine-Community/Tangerine/wiki) > [References](https://github.com/Tangerine-Community/Tangerine/wiki#references) > [Uploading from CSV]()**

Tangerine allows users to upload CSV files in order to quickly create assessments. The uploader is simple to use, and the syntax used to create an assessment is also minimalist.

**Table of Contents**

* [1. Syntax]()
  * [1.1: Making an Assessment]()
  * [1.2: Making a Survey Subtest]()
  * [1.3: Making a Grid Subtest]()
  * [1.3: Making a Question]()
* [2. Fixing Errors]()

# 1. Syntax
Assessments are essentially composed of subtests, subtests of questions, and questions of options. This nested structure is reflected in the CSV files through indentation. Additional indentation signals that the indented lines are a component of the less indented line above.

##1.1: Making an Assessment
Let's make an assessment called "My Assessment". You can include:

|Attribute|Description|Required|Default|Example|
|---------|-----------|--------|-------|-------|
|name|Name of assessment|NO|'Untitled Assessment'|'My Assessment',,|
|assessmentId|ID by which the assessment is referenced in Tangerine|NO|Dynamically generated|,assessmentID,3834-3454-3232-3434|
|sequences|order in which subtests will be presented. You may specify more than one in subsequent cells|NO|Order of subtests|,sequences,1 2 3 4, 1 4 2 3, 3 1 2 4|
|archived|whether to store the test as archived|NO|false|,archived,true|

So then if we wanted to include all these options, our assessment declaration would look like:
```
'My Assessment',,
,assessmentID,3834-3454-3232-3434
,sequences,1 2 3 4, 1 4 2 3, 3 1 2 4
,archived,true
```
Trailing commas are ignored.

##1.2: Making a Survey Subtest
Survey Subtests are composed of questions, and are generally used for student, teacher, and head teacher surveys as well as for consent and demographic sections. Survey Subtests can include:

|Attribute|Description|Required|Default|Example|
|---------|-----------|--------|-------|-------|
|prototype|What type of subtest to make. Should be 'survey'|YES|must be specified|,prototype,survey|
|studentDialog|Text that the enumerator should read to the student|NO|None|,,studentDialog,"Hello, my name is ___ and I will be giving you a test today..."|
|enumeratorHelp|A hint for the enumerator|NO|None|,,enumeratorHelp,Allow the student three seconds before moving him on to the next question|
|transitionComment|Transition Comment|NO|None|,,transitionComment,Make sure to mark last attempted|
|skippable|make this section skippable|NO|false|,,skippable,true|
|name|what to call the subtest|YES|must be specified|,name,Student Survey|
|prompt|prompt for survey|NO|none|,prompt,Prompt| 
|gridLinkId|not totally sure what this does|NO|None|,gridLinkID,sdfkjsldfjsf|
|fontFamily|font to display subtest in|NO|Default font|,fontFamily,font-awesome|

Questions are indented one further, and have the options
|Attribute|Description|Required|Default|Example|
|---------|-----------|--------|-------|-------|
|prompt|prompt for question|NO|none|,prompt,Do | 
"name": null,
          "hint": "",
          "order": @_questions,
          "linkedGridScore": 0,
          "type": "single",
          "options": [],
          "subtestId": null,
          "prototype": "question",
          "collection": "question",
          "skipLogic": "",
          "skippable": false,
          "customValidationCode": "",
          "customValidationMessage": "",
          "displayCode": ""}
So an example might look like
```
,Letter Sounds
,