# TFS 2018 CI configuration
This project shows a simple integration of the SonarQube C++ Community plugin with TFS CI (vNext). The settings for the C++ plug-in is extracted from the build log. The analysis reports are created with simple MSBuild tasks and and basic settings are defined in [SonarQube.StaticAnalysis.props ](https://github.com/Bertk/cpptesting/blob/master/_Globals/BuildProps/SonarQube.StaticAnalysis.props)

The CI build results:
![build results](https://dev-team.bert.stoneage.org/tfs/defaultcollection/VSTesting/VSTesting%20Team/_git/VSTesting?path=%2Fdocu%2Fimages%2Fbuild-result.PNG&version=GBmaster&_a=contents)

CI configuration:
![step 1](https://github.com/Bertk/cpptesting/blob/master/docu/images/build-conf1.PNG)
![step 2](https://github.com/Bertk/cpptesting/blob/master/docu/images/build-conf2.PNG)
![step 3](https://github.com/Bertk/cpptesting/blob/master/docu/images/build-conf3.PNG)
![step 4](https://github.com/Bertk/cpptesting/blob/master/docu/images/build-conf4.PNG)
![step 5](https://github.com/Bertk/cpptesting/blob/master/docu/images/build-conf5.PNG)
![step 6](https://github.com/Bertk/cpptesting/blob/master/docu/images/build-conf6.PNG)
 