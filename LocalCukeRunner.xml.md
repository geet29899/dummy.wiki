<!--
********************************************************************************
* PLEASE VIEW DOCUMENTATION COMMENTS ABOVE EACH PARAMETER BEFORE UPDATING THEM *
********************************************************************************-->

<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">

<suite name="TestNG Cucumber Suite" parallel="false">
	<listeners>
		<listener class-name="com.cvent.automation.test.base.CventAnnotationTransformer"/>
		<listener class-name="com.cvent.automation.test.base.CventListener"/>
	</listeners>
	<!-- region to pull variables from in regions.xml -->
	<parameter name="region" value="T2" />
	<!-- where the config file with region properties are -->
	<parameter name="regionXmlFile" value="src/main/resources/regionconfig/regions.xml"/>
	<!-- to use local chrome or firefox driver map network drive //DataX/HQ/QTP/ -->
	<parameter name="browserName" value="remote-chrome"/>
	<!-- Determines which platform/device is selected (will override browserName above) -->
	<parameter name="desiredCapabilities" value=""/>
	<!-- remote-chrome, remote-firefox require gridHubUrl where selenium server hub is running -->
	<parameter name="gridHubUrl" value="http://localhost:4321/wd/hub"/>
	<!-- flag to determine whether html report opened at end of test -->
	<parameter name="htmlReporting" value="on"/>
	<!-- if on will report results to QE DB and they will show in tableau reports -->
	<parameter name="dbReporting" value="off"/>
	<!-- if on will log every step to QE DB, otherwise it only logs steps of test cases that failed -->
	<parameter name="logAllStepsToDb" value="off"/>
	<!-- print step debug info in console -->
	<parameter name="printSteps" value="true"/>
	<!-- What should selenium wait for before interacting with object (options: clickable, visible, or present) -->
	<parameter name="defaultWaitCondition" value="ObjectIsClickable"/>
	<!--
    *********************************************************************************************************************
    * Flag to determine if the steps should be built and linked before running tests 									*
    * If true all step functions should be in the form of actions like SimpleAction or any of the action keywords,		*
    *		otherwise the steps will be run out of order 																*
    * If true then the steps know what the next action is and behave more intelligently 								*
    * Verification actions after sql query actions are a good example of this.											*
    *		When a sql query step/action knows there are following verification actions it keeps retrying the sql query *
    *		until those verifications are successful or the timeout is reached 											*
    * Logging is also significantly improved when this flag is true 													*
    *																													*
    * Make any custom step work with this feature by:																	*
    *		1. Use existing action keyword(s) like Input.run()															*
    *		2. Implement a class that extends IBasicAction like ICventUiAction 											*
    *		3. Surround step definition code with:  SimpleAction.runs(() -> { <your code here>; }); 					*
    *********************************************************************************************************************-->
	<parameter name="buildAllStepsBeforeRun" value="on"/>
	<!-- max width of boxes in console logging (default 80 is usually too small) -->
	<parameter name="consoleWidth" value="150"/>
	<!-- wait timeout for each step, this value will be added to any time given in wait steps for use in following step -->
	<parameter name="timeout" value="10"/>
	<!-- if on and invocationCount in pom > 1 then a test will stop repeating once it fails -->
	<parameter name="skipAfterFailure" value="off"/>
	<!-- when populated will match properties in regions.xml by Regex and encrypt them for you in memory and the xml -->
	<parameter name="encryptConfigPropsMatching" value=""/>
	<!--
	**************************************************************************************************************
	* object enum classes are built from object-repository repo when the master branch of that repo is updated   *
	* find these enum values in the object-enums maven dependency specified in automation-starter pom.xml 		 *
	* turn this flag on unless you are using another branch besides master or have local changes                 *
	**************************************************************************************************************-->
	<parameter name="useObjectEnums" value="true"/>
	<!-- if useObjectEnums is false or object is not found in library then it uses Stash API's to look it up -->
	<parameter name="useStashObjects" value="true"/>
	<!-- if useStashObjects is ON then use objectBranch to set which branch of object-repository to find objects in -->
	<parameter name="objectBranch" value="master"/>
	<!-- if you want to use you local version of the object-repository repo then set the root path here -->
	<parameter name="objectRepoRoot" value="../object-repository"/>
	<!--    Phraseapp Stuff-->
	<parameter name="appRepoUrl" value="ssh://git@stash:7999/fal/falcon.git"/>
	<parameter name="appProjectKey" value="FAL"/>
	<parameter name="appRepoDir" value="packages/falcon-app-builder/resources/locales"/>
	<parameter name="appRepoBranch" value="develop"/>

	<test name="Jenkins Cucumber Test With Tags" parallel="instances">
		<!-- directory where to look for cucumber .feature files -->
		<parameter name="features" value="src/main/resources/features"/>
		<!--
		*************************************************************************************************
		* Runs features/scenarios that match tags"														*
		* If left blank or commented out will run all scenarios in features dir set above 				*
		* Commas between tags act as an OR condition: @A,@B runs statements tagged with A OR B 			*
		* Spaces between tags act as an AND condition: @A @B runs statements tagged with both A AND B 	*
		* ~@ (tilda) means NOT that tag: ~@disabled runs anything NOT tagged with @disabled				*
		* Ex. @A @B,@C ~@D: Run statements that are tagged with A AND (B OR C) AND NOT D                *
		************************************************************************************************* -->
		<parameter name="tags" value="@bvt_t2"/>
		<!-- how many features to run in parallel (at the same time) -->
		<!-- easiest to read log if this is set to 1 -->
		<parameter name="testngThreadCount" value="1"/>
		<!-- dry Run causes the test to only load and validate the selected features not actually run them -->
		<parameter name="dryRun" value="off"/>
		<!-- re-run failed scenario one time after error -->
		<parameter name="retry" value="off"/>
		<!-- https://cucumber.io/docs/cucumber/reporting/#built-in-reporter-plugins "null_summary" turns off cuke stacktraces -->
		<parameter name="plugin" value=""/>
		<!-- Flag to cause Cucumber Scenarios from the same feature to be run in parallel instead of just feature files -->
		<parameter name="parallelScenarios" value="false"/>
		<!-- Use when instantCukeConverter is on to determine what Excel suites are converted to cucumber -->
		<parameter name="executionType" value=""/>
		<!-- to run security scans using ZAP -->
		<parameter name="zapReporting" value="false"/>
		<classes>
			<!-- java class that executes cucumber tests with TestNG -->
			<class name="com.cvent.automation.runners.ApiTestRunner"/>
		</classes>
	</test>
</suite>