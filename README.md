Download Link: https://assignmentchef.com/product/SOLVED-Assignment-01-Data-st

<p></p>
<p>
	<span><strong>Assignment&nbsp;01 –&nbsp;Data storage and&nbsp;databases</strong></span> 
</p>

	<p>
		You are required to&nbsp;complete and submit&nbsp;answers&nbsp;to&nbsp;both&nbsp;Task&nbsp;1&nbsp;and&nbsp;Task&nbsp;2&nbsp;of&nbsp;this&nbsp;assignment. Answers should be submitted in a&nbsp;single&nbsp;Word&nbsp;document.
	</p>
	<p>
		Please rename your document with your student&nbsp;ID&nbsp;followed by ‘_Assignment01’.
	</p>
	<p>
		<b>Example</b>:&nbsp;12345678_Assignment01.docx
	</p>
	<p>
		<b>Important Background Information</b> 
	</p>
	<p>
		Before starting the tasks, it is&nbsp;helpful to&nbsp;understand&nbsp;how&nbsp;Moodle&nbsp;stores&nbsp;information&nbsp;about quizzes and the questions&nbsp;they&nbsp;contain.
	</p>
	<p align="justify">
		Moodle separates quizzes and questions&nbsp;into&nbsp;different tables.&nbsp;When&nbsp;you&nbsp;add&nbsp;questions&nbsp;to a&nbsp;quiz,&nbsp;Moodle&nbsp;does not store the&nbsp;questions directly&nbsp;inside&nbsp;the&nbsp;quiz.&nbsp;Instead,&nbsp;it&nbsp;uses&nbsp;a&nbsp;linking table:
	</p>
	<p>
		Key Tables:
	</p>
	<p>
		•&nbsp;&nbsp;&nbsp;quiz: Stores information about the quiz&nbsp;(e.g.,&nbsp;name,&nbsp;course,&nbsp;timing).
	</p>
	<p>
		•&nbsp;&nbsp;&nbsp;question:&nbsp;Stores all questions in the&nbsp;Moodle&nbsp;system.
	</p>
	<p>
		•&nbsp;&nbsp;&nbsp;quiz_slots:&nbsp;Connects quizzes to questions.
	</p>
	<p>
		Table relationships:
	</p>
	<p>
		<i>quiz.id-------quiz_slot</i><i>s.quizid</i> 
	</p>
	<p>
		<i>question.id--------quiz_slots.</i><i>questionid</i><i> </i>So:
	</p>
	<p>
		•&nbsp;&nbsp;&nbsp;A quiz can have&nbsp;many&nbsp;slots&nbsp;(quiz_slots),
	</p>
	<p>
		• &nbsp;&nbsp;&nbsp;Each slot points to a specific&nbsp;question&nbsp;in&nbsp;the&nbsp;question&nbsp;bank.
	</p>
	<p>
		You will use this understanding in both the&nbsp;ERD&nbsp;and&nbsp;SQL&nbsp;tasks&nbsp;below.
	</p>
	<p>
		<b>Task</b><b> </b><b>1</b> 
	</p>
	<p>
		This task centres around the <b>Quiz </b>activity&nbsp;in&nbsp;Moodle. As&nbsp;preparation,&nbsp;create <b>at least </b><b>three quizzes </b><span>in your&nbsp;Moodle courses. Add&nbsp;a&nbsp;few&nbsp;questions to&nbsp;each&nbsp;quiz&nbsp;(e.g.,&nbsp;multiple-&nbsp;choice or short answer), and then&nbsp;attempt your&nbsp;quizzes&nbsp;using&nbsp;student&nbsp;accounts.</span> 
	</p>
	<p>
		To&nbsp;ensure a variety of data for your&nbsp;queries:
	</p>
	<p>
		•&nbsp;&nbsp;&nbsp;Set <b>different values </b>for the “<b>Attempts allowed</b>” setting&nbsp;across&nbsp;your&nbsp;quizzes.
	</p>
	<p>
		•&nbsp;&nbsp;&nbsp;You must have <b>at le</b><b>ast one quiz</b><b> </b>where <b>only</b><b> </b><b>1</b><b> </b><b>attempt</b><b> </b><b>is</b><b> </b><b>allowed</b>.
	</p>
	<p>
		•&nbsp;&nbsp;&nbsp;You must also have <b>at l</b><b>east two</b><b> </b><b>quizzes</b><b> </b>where <b>more</b><b> </b><b>than</b><b> </b><b>1</b><b> </b><b>attempt</b><b> </b><b>is</b><b> </b><b>allowed</b>.
	</p>

<p>
	• &nbsp;&nbsp;&nbsp;Each student account should have <b>attempted</b><b> </b><b>at</b><b> </b><b>least</b><b> </b><b>one</b><b> </b><b>quiz</b><b> </b><b>more than</b><b> </b><b>once</b>.
</p>
<p>
	These steps will help generate the data&nbsp;needed&nbsp;to&nbsp;complete&nbsp;the&nbsp;tasks&nbsp;in&nbsp;this&nbsp;assignment&nbsp;effectively. You will use&nbsp;Usermin to&nbsp;explore the Moodle&nbsp;database.&nbsp;In&nbsp;Usermin,&nbsp;search&nbsp;for <b>quiz </b>and <b>question </b>to locate the related&nbsp;tables.&nbsp;To&nbsp;view&nbsp;the&nbsp;latest&nbsp;data,&nbsp;remember&nbsp;to <b>Refresh </b>the tables after each activity&nbsp;on&nbsp;Moodle.
</p>
<p>
	a)&nbsp;Exploring key tables&nbsp;[3 marks]
</p>
<p>
	Explain the main purpose of&nbsp;the following tables.&nbsp;For&nbsp;each,&nbsp;provide&nbsp;a&nbsp;couple&nbsp;of <span>sentences describing what the table is for&nbsp;and&nbsp;mention&nbsp;a&nbsp;few&nbsp;meaningful&nbsp;fields that&nbsp;illustrate its role&nbsp;(Do not just&nbsp;list&nbsp;the&nbsp;fields)</span> 
</p>
<p>
	•&nbsp;&nbsp;&nbsp;mdl_quiz
</p>
<p>
	•&nbsp;&nbsp;&nbsp;mdl_quiz_attempts
</p>
<p>
	•&nbsp;&nbsp;&nbsp;mdl_quiz_slots
</p>
<p>
	•&nbsp;&nbsp;&nbsp;mdl_question
</p>
<p>
	Provide screenshots of&nbsp;these tables <b>showing the</b><b> </b><b>table</b><b> </b><b>data</b><b> </b>after you&nbsp;have&nbsp;created&nbsp;quizzes, added questions, and made&nbsp;attempts&nbsp;as&nbsp;students.
</p>
<p>
	b)&nbsp;Entity&nbsp;Relationship&nbsp;Diagram&nbsp;(ERD)&nbsp;[5 marks]
</p>
<p>
	Draw an <b>ERD for the Quiz</b><b> </b><b>concept</b><b> </b>using the&nbsp;following&nbsp;six&nbsp;entities:
</p>
<p>
	•&nbsp;&nbsp;&nbsp;quiz
</p>
<p>
	•&nbsp;&nbsp;&nbsp;quiz_attempts
</p>
<p>
	•&nbsp;&nbsp;&nbsp;quiz_slots
</p>
<p>
	•&nbsp;&nbsp;&nbsp;question
</p>
<p>
	<span>•</span> user
</p>
<p>
	•&nbsp;&nbsp;&nbsp;course
</p>
<p>
	<span>In your&nbsp;ERD:</span> 
</p>
<p>
	• &nbsp;&nbsp;&nbsp;Indicate <b>Primary Key</b><b> </b><b>(PK) </b>and <b>Foreign</b><b> </b><b>Key</b><b> </b><b>(FK)</b><b> </b>using&nbsp;standard&nbsp;notation
</p>
<p>
	•&nbsp;&nbsp;&nbsp;Show <b>cardinalities </b>between entities
</p>
<p>
	• &nbsp;&nbsp;&nbsp;Include <b>a few meaningful fields</b><b> </b>(e.g., quiz&nbsp;name,&nbsp;user&nbsp;ID,&nbsp;question&nbsp;next)&nbsp;to&nbsp;make&nbsp;the domain&nbsp;concept&nbsp;clear.
</p>
<p>
	•&nbsp;&nbsp;&nbsp;You <b>do not </b>need to list&nbsp;all&nbsp;the&nbsp;fields&nbsp;for&nbsp;every&nbsp;entity.
</p>
<p>
	Notes:
</p>
<p>
	•&nbsp;&nbsp;&nbsp;Use the same&nbsp;ERD notation style. as&nbsp;shown&nbsp;in&nbsp;course&nbsp;materials.
</p>
<p>
	•&nbsp;&nbsp;&nbsp;You can&nbsp;draw by hand&nbsp;or use&nbsp;a&nbsp;diagramming tool.
</p>
<p>
	•&nbsp;&nbsp;&nbsp;Test your model with actual data from&nbsp;your&nbsp;Moodle&nbsp;site.&nbsp;Creating&nbsp;a&nbsp;couple&nbsp;of
</p>
<p>
	quizzes and answering&nbsp;questions will help you see&nbsp;how the&nbsp;tables&nbsp;are&nbsp;connected.
</p>

	<p>
		c) Understanding&nbsp;Quiz settings&nbsp;[3 marks]
	</p>
	<p>
		Quizzes allow teachers to control how&nbsp;many&nbsp;attempts&nbsp;students&nbsp;are&nbsp;allowed.&nbsp;This&nbsp;is&nbsp;set&nbsp;using the&nbsp;“Attempts allowed” setting in the&nbsp;Moodle&nbsp;quiz&nbsp;activity.
	</p>
	<p>
		For this part, perform. the&nbsp;following:
	</p>
	<p>
		1. &nbsp;&nbsp;Locate this&nbsp;setting&nbsp;in your&nbsp;Moodle&nbsp;site&nbsp;and&nbsp;take&nbsp;a&nbsp;screenshot.
	</p>
	<p>
		2.&nbsp;&nbsp;&nbsp;Explain:
	</p>
	<p>
		a. &nbsp;&nbsp;What happens&nbsp;in&nbsp;the&nbsp;database when&nbsp;a&nbsp;student&nbsp;takes&nbsp;the&nbsp;quiz&nbsp;multiple&nbsp;times? and what entries appear in&nbsp;mdl_quiz_attempts table?
	</p>
	<p>
		b. &nbsp;&nbsp;What happens ifa teacher&nbsp;changes the&nbsp;number&nbsp;of allowed&nbsp;attempts&nbsp;after some students have already attempted the&nbsp;quiz?&nbsp;For&nbsp;example,&nbsp;ifa&nbsp;quiz
	</p>
	<p>
		initially allows&nbsp;only&nbsp;1 attempt and later this&nbsp;is&nbsp;changed to&nbsp;3&nbsp;attempts,&nbsp;what happens to:
	</p>
	<p>
		i. &nbsp;&nbsp;Students who had&nbsp;already&nbsp;attempted&nbsp;the&nbsp;quiz&nbsp;once&nbsp;before&nbsp;the&nbsp;change.
	</p>
	<p>
		ii.&nbsp;&nbsp;&nbsp;Students who had not yet attempted&nbsp;it.
	</p>
	<p>
		<b>Task</b><b> </b><b>2</b> 
	</p>
	<p>
		For each of&nbsp;the given scenarios,&nbsp;provide&nbsp;the&nbsp;SQL&nbsp;statement&nbsp;(typed&nbsp;as&nbsp;text&nbsp;so we&nbsp;can&nbsp;copy/paste) and a screenshot of&nbsp;the&nbsp;query&nbsp;result in&nbsp;Usermin.
	</p>
	<p>
		Notes:
	</p>
	<p>
		• &nbsp;&nbsp;&nbsp;Make sure your&nbsp;Moodle site contains&nbsp;enough&nbsp;data&nbsp;(multiple&nbsp;quizzes,&nbsp;questions,&nbsp;and attempts) so that your query results&nbsp;are&nbsp;meaningful.
	</p>
	<p>
		• &nbsp;&nbsp;&nbsp;Do not just provide screenshots. You must&nbsp;include&nbsp;the&nbsp;SQL&nbsp;code&nbsp;as well.
	</p>
	<p>
		• &nbsp;&nbsp;&nbsp;Remember to refresh your tables in Usermin&nbsp;after&nbsp;making&nbsp;changes&nbsp;in&nbsp;Moodle.
	</p>
	<p>
		a)&nbsp;[1.5&nbsp;marks]
	</p>
	<p>
		Show the <b>id </b>and <b>name </b>of all&nbsp;quiz activities&nbsp;on&nbsp;your&nbsp;site,&nbsp;along&nbsp;with&nbsp;the <b>id,</b><b> </b><b>shortname,</b><b> and fullname of</b><b> </b><b>the co</b><b>urse</b><b> </b>each quiz&nbsp;belongs&nbsp;to.
	</p>
	<p>
		b)&nbsp;[1.5 marks]
	</p>
	<p>
		List all&nbsp;quizzes that allow more than one&nbsp;attempt.&nbsp;Show&nbsp;the <b>quiz</b><b> </b><b>id,</b><b> </b><b>quiz</b><b> </b><b>name,</b><b> </b><b>and</b><b> </b><b>the</b><b> </b><b>number of attempts </b>allowed.
	</p>
	<p>
		c)&nbsp;[2&nbsp;marks]
	</p>
	<p>
		Display the <b>slot number</b>, <b>question name</b>, <b>question type</b><b> </b>and <b>questio</b><b>n</b><b> </b><b>text</b><b> </b>for&nbsp;all&nbsp;questions in two selected&nbsp;quizzes.
	</p>

<p>
	d)&nbsp;[2&nbsp;marks]
</p>
<p>
	Show the <b>total number of quiz attempts </b>across your&nbsp;site,&nbsp;and the <b>number</b><b> </b><b>of unique</b><b> </b><b>users </b>who have attempted any&nbsp;quiz.
</p>
<p>
	e)&nbsp;[2 marks]
</p>
<p>
	List all students who have attempted&nbsp;quizzes.&nbsp;Show the <b>q</b><b>uiz</b><b> </b><b>name</b>,&nbsp;the&nbsp;student’s <b>first</b><b> </b><b>name </b>and <b>last name</b>, and their <b>attempt</b><b> </b>number.
</p>
<p>
	Order the results by quiz&nbsp;name, then&nbsp;last&nbsp;name.
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com