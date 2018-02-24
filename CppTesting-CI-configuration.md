# TFS 2018 CI configuration
This project shows a simple integration of the SonarQube C++ Community plugin with TFS CI (vNext). The settings for the C++ plug-in are extracted from the MSBuild log file. The analysis reports are created with simple MSBuild tasks and and basic settings are defined in [SonarQube.StaticAnalysis.props ](https://github.com/Bertk/cpptesting/blob/master/_Globals/BuildProps/SonarQube.StaticAnalysis.props)

The CI build results:
![build results](https://github.com/Bertk/cpptesting/blob/master/docu/images/build-result.PNG)

CI configuration:
![step 1](https://github.com/Bertk/cpptesting/blob/master/docu/images/build-conf1.PNG)
![step 2](https://github.com/Bertk/cpptesting/blob/master/docu/images/build-conf2.PNG)
![step 3](https://github.com/Bertk/cpptesting/blob/master/docu/images/build-conf3.PNG)
![step 4](https://github.com/Bertk/cpptesting/blob/master/docu/images/build-conf4.PNG)
![step 5](https://github.com/Bertk/cpptesting/blob/master/docu/images/build-conf5.PNG)
![step 6](https://github.com/Bertk/cpptesting/blob/master/docu/images/build-conf6.PNG)
![step 6](https://github.com/Bertk/cpptesting/blob/master/docu/images/build-conf7.PNG)
 