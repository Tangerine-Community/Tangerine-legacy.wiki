**[Home](https://github.com/Tangerine-Community/Tangerine/wiki) > [References](https://github.com/Tangerine-Community/Tangerine/wiki#references) > [Uploading from CSV]()**

Tangerine allows users to upload tab-delimited CSV files in order to quickly create assessments. The uploader is simple to use, and the syntax used to create an assessment is also minimalist.

Note: The values are tab and not comma-delimited. This is so that commas can be included in text fields.

**Table of Contents**

* [1. Syntax](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV#1-syntax)
  * [1.1: Making an Assessment](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV#11-making-an-assessment)
  * [1.2: Making a Consent Subtest](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV#12-consent-subtest)
  * [1.3: Making a Date and Time subtest](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV#13-date-and-time)
  * [1.4: Making a GPS subtest](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV#14-gps)
  * [1.5: Making a Student ID subtest](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV#15-student-id)
  * [1.6: Making a Location Subtest](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV#16-location-subtest)
  * [1.7: Making a Survey Subtest](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV#17-making-a-survey-subtest)
  * [1.8: Making a Question](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV#18-adding-a-question-to-a-subtest)
  * [1.9: Making a Classroom Observation Subtest](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV#19-making-a-classroom-observation-subtest)
  * [1.10: Making a Grid Subtest](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV#110-making-a-grid-subtest)
* [2. Example Assessment](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV#2-example-assessment)
* [3. Error FAQ](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV#3-fixing-errors)
  * [Expected a single cell filled, but instead found 0](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV)
  * [Expected 1-cell indent. Either the line was indented too far, or you intended to create a new section on the line above.](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV)
  * [Unknown prototype (locations) in subtest # 2](https://github.com/Tangerine-Community/Tangerine/wiki/Uploading-from-CSV#unknown-prototype-locations-in-subtest--2)

# 1. Syntax
Assessments are essentially composed of subtests, subtests of questions, and questions of options. This nested structure is reflected in the CSV files through indentation. Additional indentation signals that the indented lines are a component of the less indented line above.

##1.1: Making an Assessment
Let's make an assessment called "My Assessment". You can include:

|Attribute|Description|Required|Default|Example|
|---------|-----------|--------|-------|-------|
|name|Name of assessment|NO|'Untitled Assessment'|'My Assessment'|
|assessmentId|ID by which the assessment is referenced in Tangerine|NO|Dynamically generated|	assessmentID	3834-3454-3232-3434|
|sequences|order in which subtests will be presented. You may specify more than one in subsequent cells|NO|Order of subtests|	sequences	1,2,3,4&#124;1,4,2,3&#124;3,1,2,4|
|archived|whether to store the test as archived|NO|false|	archived	true|

So then if we wanted to include all these options, our assessment declaration would look like:
```
My Assessment			
	prototype	assessment	
	assessmentID	3834-3454-3232-3434
	sequences	1,2,3,4|1,4,2,3|3,1,2,4
	archived	true
```
Trailing tabs are ignored. Make sure to separate subsequent subtests with exactly one extra line!

##1.2: Consent Subtest

|Attribute|Description|Required|Default|Example|
|---------|-----------|--------|-------|-------|
|prototype|What type of subtest to make. Should be 'consent'|**YES**|must be specified|	prototype	consent|
|studentDialog|Text that the enumerator should read to the student|NO|None|		studentDialog	Hello, my name is ___ and I will be giving you a test today...|
|enumeratorHelp|A hint for the enumerator|NO|None|		enumeratorHelp	Allow the student three seconds before moving him on to the next question|
|transitionComment|Transition Comment|NO|None|		transitionComment	Make sure to mark last attempted|
|skippable|make this section skippable|NO|false|		skippable	true|
|name|what to call the subtest|**YES**|must be specified|Consent		|

###Example
```
Consent
	prototype	consent
```

##1.3: Date and Time
|Attribute|Description|Required|Default|Example|
|---------|-----------|--------|-------|-------|
|prototype|What type of subtest to make. Should be 'datetime'|**YES**|must be specified|	prototype	datetime|
|studentDialog|Text that the enumerator should read to the student|NO|None|		studentDialog	Hello, my name is ___ and I will be giving you a test today...|
|enumeratorHelp|A hint for the enumerator|NO|None|		enumeratorHelp	Allow the student three seconds before moving him on to the next question|
|transitionComment|Transition Comment|NO|None|		transitionComment	Make sure to mark last attempted|
|skippable|make this section skippable|NO|false|		skippable	true|
|name|what to call the subtest|**YES**|must be specified|Date and Time		|

###Example
```
Date and Time
	prototype	datetime
```

##1.4: GPS
|Attribute|Description|Required|Default|Example|
|---------|-----------|--------|-------|-------|
|prototype|What type of subtest to make. Should be 'gps'|**YES**|must be specified|	prototype	gps|
|studentDialog|Text that the enumerator should read to the student|NO|None|		studentDialog	Hello, my name is ___ and I will be giving you a test today...|
|enumeratorHelp|A hint for the enumerator|NO|None|		enumeratorHelp	Allow the student three seconds before moving him on to the next question|
|transitionComment|Transition Comment|NO|None|		transitionComment	Make sure to mark last attempted|
|skippable|make this section skippable|NO|false|		skippable	true|
|name|what to call the subtest|**YES**|must be specified|GPS		|

###Example
```
GPS
	prototype	gps
```

##1.5: Student ID
|Attribute|Description|Required|Default|Example|
|---------|-----------|--------|-------|-------|
|prototype|What type of subtest to make. Should be 'id'|**YES**|must be specified|	prototype	id|
|studentDialog|Text that the enumerator should read to the student|NO|None|		studentDialog	Hello, my name is ___ and I will be giving you a test today...|
|enumeratorHelp|A hint for the enumerator|NO|None|		enumeratorHelp	Allow the student three seconds before moving him on to the next question|
|transitionComment|Transition Comment|NO|None|		transitionComment	Make sure to mark last attempted|
|skippable|make this section skippable|NO|false|		skippable	true|
|name|what to call the subtest|**YES**|must be specified|Student ID		|

###Example
```
Student ID
	prototype	id
```
##1.6: Location Subtest 
|Attribute|Description|Required|Default|Example|
|---------|-----------|--------|-------|-------|
|prototype|What type of subtest to make. Should be 'location'|**YES**|must be specified|	prototype	location|
|studentDialog|Text that the enumerator should read to the student|NO|None|		studentDialog	Hello, my name is ___ and I will be giving you a test today...|
|enumeratorHelp|A hint for the enumerator|NO|None|		enumeratorHelp	Allow the student three seconds before moving him on to the next question|
|transitionComment|Transition Comment|NO|None|		transitionComment	Make sure to mark last attempted|
|skippable|make this section skippable|NO|false|		skippable	true|
|name|what to call the subtest|**YES**|must be specified|Locations		|
|levels|Levels in the school identifying information|**YES**|must be specified|levels SchoolName, SchoolCode, Zone, Region|
|locations|individual schools. specified somewhat oddly; see the example below|**YES**|must be specified|see below|

Here is an example location survey. Note that the first variable is an identifier, and so is followed by a tab. All the remaining variables are delimited by commas.
```
Location
	prototype	location
	levels	SchoolName, SchoolCode, Zone, Region
	locations
		Arya Primary	50218,Juja Road,Nairobi
		City Primary School	50219,Juja Road,Nairobi
		Mau	50119,Dandora Zone,Nairobi
		Mihango	50120,Dandora Zone,Nairobi
```

##1.7: Making a Survey Subtest
Survey Subtests are composed of questions, and are generally used for student, teacher, and head teacher surveys as well as for consent and demographic sections. Start by specifying the name, then indent further and specify properties. Survey Subtests can include:

|Attribute|Description|Required|Default|Example|
|---------|-----------|--------|-------|-------|
|prototype|What type of subtest to make. Should be 'survey'|**YES**|must be specified|	prototype	survey|
|studentDialog|Text that the enumerator should read to the student|NO|None|		studentDialog	"Hello, my name is ___ and I will be giving you a test today..."|
|enumeratorHelp|A hint for the enumerator|NO|None|		enumeratorHelp	Allow the student three seconds before moving him on to the next question|
|transitionComment|Transition Comment|NO|None|		transitionComment	Make sure to mark last attempted|
|skippable|make this section skippable|NO|false|		skippable	true|
|name|what to call the subtest|**YES**|must be specified|Student Survey		|
|prompt|prompt for survey|NO|none|	prompt	Prompt| 
|gridLinkId|not totally sure what this does|NO|None|	gridLinkID	sdfkjsldfjsf|
|fontFamily|font to display subtest in|NO|Default font|	fontFamily	font-awesome|

##1.8: Adding a question to a subtest
Questions are indented one further, and have the options

|Attribute|Description|Required|Default|Example|
|---------|-----------|--------|-------|-------|
|prompt|prompt for question|NO|none|prompt	Do you have a radio?| 
|name|what to call the question|no|None|has_radio|
|hint|the grey text that will show up before typing in a response|NO|None|"your name here"|
|type|Single or multiple responses accepted|NO|single|type	multiple|
|options|Response options. See example below.|**YES**|must be specified|options<br>yes	1<br>no	0|
|skipLogic|Skip logic can be enetered|NO|None|See skip logic|
|skippable|make this section skippable|NO|false|skippable	true|
|customValidationCode||NO|None||
|customValidationMessage||NO|None||
|displayCode||NO|None||

So an example subtest might look like
```csv				
Student Survey				
	prototype	survey		
	favorite_letter			
		prompt	Which letter do you like most	
		type	single	
		options		
			label	value
			a	1
			b	2
			c	3
			d	4
			e	5
	disliked_letters			
		prompt	Which letters do you dislike	
		type	multiple	
		options		
			label	value
			w	1
			x	2
			y	3
			z	4
	third_question			
		prompt	Do you want to answer a third question?	
		options		
			yes	1
			no	0	
```

##1.9: Making a Classroom Observation Subtest
Classroom Observations subtests are created almost identically to Survey Subtests

|Attribute|Description|Required|Default|Example|
|---------|-----------|--------|-------|-------|
|prototype|What type of subtest to make. Should be 'survey'|**YES**|must be specified|	prototype	survey|
|studentDialog|Text that the enumerator should read to the student|NO|None|		studentDialog	"Hello, my name is ___ and I will be giving you a test today..."|
|enumeratorHelp|A hint for the enumerator|NO|None|		enumeratorHelp	Allow the student three seconds before moving him on to the next question|
|transitionComment|Transition Comment|NO|None|		transitionComment	Make sure to mark last attempted|
|skippable|make this section skippable|NO|false|		skippable	true|
|name|what to call the subtest|**YES**|must be specified|Student Survey		|
|prompt|prompt for survey|NO|none|	prompt	Prompt| 
|fontFamily|font to display subtest in|NO|Default font|	fontFamily	font-awesome|
|totalSeconds|total seconds for observation|**YES**|0|totalSeconds	5|
|intervalLength|number of seconds between observations|**YES**|0|intervalLength	60|
|focusMode||No|false|focusMode	true|

```
Classroom Observation
	prototype	observation				
	studentDialog	s. dialog
	skippable	true
	totalSeconds	6
	intervalLength	2
	teacher_teaching_math
		prompt	Is the teacher teaching math
		type	single
		options
			label	value
			yes	1
			no	0
```
##1.10: Making a Grid Subtest
Start by declaring a name, and then indenting further to specify properties.

|Attribute|Description|Required|Default|Example|
|---------|-----------|--------|-------|-------|
|prototype|What type of subtest to make. Should be 'grid'|**YES**|must be specified|	prototype	grid|
|studentDialog|Text that the enumerator should read to the student|NO|None|		studentDialog	"Hello, my name is ___ and I will be giving you a test today..."|
|enumeratorHelp|A hint for the enumerator|NO|None|		enumeratorHelp	Allow the student three seconds before moving him on to the next question|
|transitionComment|Transition Comment|NO|None|	transitionComment	Make sure to mark last attempted|
|skippable|make this section skippable|NO|false|	skippable	true|
|name|what to call the subtest|**YES**|must be specified|Letter Sounds|
|prompt|prompt for survey|NO|none|prompt	Prompt| 
|gridLinkId|not totally sure what this does|NO|None|gridLinkID	sdfkjsldfjsf|
|fontFamily|font to display subtest in|NO|Default font|fontFamily	font-awesome|
|items|Items to include|**YES**|must be specified|items	a b c d e f g h|
|columns|Number of columns in assessment|No|0|	columns	10|
|autostop|After how many questions should the student be stopped|No|None|	autostop	10|
|timer|Time given for subtest|no|60|	timer	180|
|rtl|Read right-to-left|No|false|	rtl	true|
|backButton|Allow the back button|No|	backButton	false|
|language|ISO Code of the language|**YES**|must be specified|	language	111310|
|customValidationCode||NO|None||
|customValidationMessage||NO|None||
|displayCode||NO|None||
|fontFamily|font to display subtest in|NO|Default font|	fontFamily	font-awesome|
|captureLastAttempted|Ask the enumerator to select last attempted question|No|true|	captureLastAttempted	false|
|endOfLine||No|true|	endOfLine	false|
|captureItemAtTime||No|false|	captureItemAtTime	true|
|captureAfterSeconds||No|0|	captureAfterSeconds	30|
|fontSize|Size of font|No|medium|	fontSize	large|
|layoutMode|Allow portrait orientation|No|fixed||
|randomize|Randomly order items|No|false|	randomize	true|
|variableName|Prefix for all the items|**YES**|must be specified|	variableName	letter_sound|

So an example is
```
Letter Identification				
	variableName	letter_id		
	prototype	grid		
	items	a b c d e f g		
	autostop	1		
	timer	60		
	language	111342	
```

#2. Example Assessment
The example assessment contains a location, consent, gps, date and time, student id, letter sound, student survey, and classroom observation section. If you use this in the uploader and save it, you can then run the test and verify that it contains these 8 sections. Note that you won't be able to copy/paste this since tab's don't render on this page, or in any HTML. Instead, copy this into your favorite text editor and copy from there.

```
Assessment Name				
	prototype	assessment	
		
Location
	prototype	location
	levels	SchoolName, SchoolCode, Zone, Region
	locations
		Arya Primary	50218,Juja Road,Nairobi
		City Primary School	50219,Juja Road,Nairobi
		Mau	50119,Dandora Zone,Nairobi
		Mihango	50120,Dandora Zone,Nairobi
		
Consent
	prototype	consent

Date and Time
	prototype	datetime

Student ID
	prototype	id

GPS
	prototype	gps

Student Survey				
	prototype	survey		
	favorite_letter			
		prompt	Which letter do you like most	
		type	single	
		options		
			label	value
			a	1
			b	2
			c	3
			d	4
			e	5
	disliked_letters			
		prompt	Which letters do you dislike	
		type	multiple	
		options		
			label	value
			w	1
			x	2
			y	3
			z	4
	third_question			
		prompt	Do you want to answer a third question?	
		options		
			yes	1
			no	0

Classroom Observation
	prototype	observation				
	studentDialog	s. dialog
	skippable	true
	totalSeconds	6
	intervalLength	2
	teacher_teaching_math
		prompt	Is the teacher teaching math
		type	single
		options
			label	value
			yes	1
			no	0

Letter Identification				
	variableName	letter_id		
	prototype	grid		
	items	a b c d e f g		
	autostop	1		
	timer	62		
```

#3. Fixing Errors
We all get a little broken from time to time. Luckily, the uploader tries to cooperate with you so you can work together again! Sometimes the uploader doesn't know exactly what the problem is, and makes its best guess. 

###Expected a single cell filled, but instead found 0
Usually this means that the uploader did not recognize a subtest declaration when it expected one. This could be caused by an extra line.

###Expected 1-cell indent. Either the line was indented too far, or you intended to create a new section on the line above.
This can be caused by indenting too far, or indenting too little, and usually occurs in a question. 

###Unknown prototype (locations) in subtest # 2
This prototype is not one of the known prototypes. It might be a misspelling?

