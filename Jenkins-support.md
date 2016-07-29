#Jenkins integration
We currently run Jenkins with different configurations to regularly check our code. Here is a short manual to set up your own Jenkins tests. The difficulty I experienced was the huge amount of different configurations that are possible to be checked (e.g. the options for turning on/off MKL, debug, serialization, arpack, compiler,.., ). Testing all possible combinations would end up in too many tests. 
In Jenkins, there is the "Matrix Configuration Parameter Plugin", but there the selection of specific versions to be tested was not convenient. I came up with two different options, one using the flow plugin, another one using the pipeline. Both approaches are based on creating a different parameterized project (called here NuToSingle), which is then called from the parent.

##NuToSingle
Create a new freestyle project with the following information.
This project is parameterized. The parameters (bool) are
+ DEBUG
+ GEOMETRYCONCRETE
+ MECHANICS
+ METAMODEL
+ MKL
+ MPI
+ MUMPS 
+ OPENMP
+ OPTIMIZE
+ PARDISO
+ SERIALIZATION
+ VISUALIZE

another parameter is the test number (string) 
+ buildDirectory

For the source code repository add the git repo. Additional checkout behavior 
+ checkout to a subdirectory ```src/$buildDirectory```
    
no build triggers or build environment specifics 

Build with cmake
+ CMake installation ```InSearchPath```
+ Script Generator ```Eclipse CDT4 - Unix Makefiles```	
+ Script Generator ```src/$buildDirectory```	(this is the string we've given as a parameter)
+ Script Generator ```build/$buildDirectory```	(this is the string we've given as a parameter)
+ Advanced: other cmake arguments
```
-DCMAKE_ECLIPSE_VERSION=3.8
-DPYTHON_INCLUDE_DIR=/usr/include/python2.7
-DPYTHON_LIBRARY=/usr/lib/python2.7/config-x86_64-linux-gnu/libpython2.7.so
-DBUILD_SHARED_LIBS:BOOL=true
-DENABLE_DEBUG:BOOL=$DEBUG
-DENABLE_GEOMETRYCONCRETE:BOOL=$GEOMETRYCONCRETE
-DENABLE_MECHANICS:BOOL=$MECHANICS
-DENABLE_METAMODEL:BOOL=$METAMODEL
-DENABLE_MKL:BOOL=$MKL
-DENABLE_MPI:BOOL=$MPI
-DENABLE_MUMPS:BOOL=$MUMPS
-DENABLE_OPENMP:BOOL=$OPENMP
-DENABLE_OPTIMIZE:BOOL=$OPTIMIZE
-DENABLE_PARDISO:BOOL=$PARDISO
-DENABLE_STATIC_EXTERNALS:BOOL=FALSE
-DENABLE_SERIALIZATION:BOOL=$SERIALIZATION
-DENABLE_VISUALIZE:BOOL=$VISUALIZE
```
Note that on the Jenkins server the options shared libs = true and static externals = false are set.

Execute Shell
```make
cd $WORKSPACE/build/$buildDirectory
make -j15
make test ARGS="-V"
#echo "combination -DBUILD_SHARED_LIBS:BOOL=$BUILD_SHARED_LIBS -DENABLE_DEBUG:BOOL=$DEBUG -DENABLE_GEOMETRYCONCRETE:BOOL=$GEOMETRYCONCRETE \
#  -DENABLE_MECHANICS:BOOL=$MECHANICS -DENABLE_METAMODEL:BOOL=$METAMODEL -DENABLE_MKL:BOOL=$MKL -DENABLE_MPI:BOOL=$MPI \
#  -DENABLE_MUMPS:BOOL=$MUMPS -DENABLE_OPENMP:BOOL=$OPENMP -DENABLE_OPTIMIZE:BOOL=$OPTIMIZE -DENABLE_PARDISO:BOOL=$PARDISO \
#  -DENABLE_STATIC_EXTERNALS:BOOL=$STATIC_EXTERNALS -DENABLE_SERIALIZATION:BOOL=$SERIALIZATION -DENABLE_VISUALIZE:BOOL=$VISUALIZE" 
```
##NuToFlowAll
Create a new Build Flow project with the following information.
Source code management Git : git://git.code.sf.net/p/nuto/codegit (or soon github)

Build triggers : 
* Build periodically
`H 22 * * *`   (random minute, every day at 10pm)
* Poll SCM
`H * * * *`    (check SCM every hour for changes)

Flow
* Tick Flow run needs a workspace
* Read DSL from file : `jenkins/Flow.txt` (This file is uploaded to in the git repo, so additional tests that are to be performed on a regular basis could be added here)
* Alternatively, you could directly specify the flow information
```
parallel (
 {
   build( "NuToSingle", buildDirectory: "1",
                        ARPACK :"true"          , BUILD_SHARED_LIBS: "true", 
                        DEBUG: "true"           , GEOMETRYCONCRETE: "false", 
                        MECHANICS: "true"       , METAMODEL:"false"        , 
                        MKL: "false"            , MPI: "false"             , 
                        MUMPS: "true", 
                        OPENMP: "false"         , OPTIMIZE:"false"         , 
                        PARDISO:"false"         , SERIALIZATION: "false"   ,
                        STATIC_EXTERNALS :"false", VISUALIZE:"false")
 },
 { 
   build( "NuToSingle", buildDirectory: "2",
                        ARPACK :"true"          , BUILD_SHARED_LIBS: "true" , 
                        DEBUG: "false"          , GEOMETRYCONCRETE: "true"  , 
                        MECHANICS: "true"       , METAMODEL:"true"          , 
                        MKL: "false"            , MPI: "false"              , 
                        MUMPS: "true", 
                        OPENMP: "true"          , OPTIMIZE:"true"           , 
                        PARDISO:"false"         , SERIALIZATION: "false"    , 
                        STATIC_EXTERNALS :"false", VISUALIZE:"true")
 }
)
```

Add post-build action to send email on failed builds. 

##Pipeline
This option is currently not used, but is an alternative. Create a pipeline project (ensure to have the pipeline plugin installed). The other steps are very similar to the flow setup. An example pipeline script is given here.
```
node {
   stage 'checkout'
   checkout([$class: 'GitSCM', branches: [[name: '*/master']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[url: 'git://git.code.sf.net/p/nuto/codegit']]])
   stage 'test 1'
   try {
      build job: 'NuToSingle', parameters: [[$class: 'StringParameterValue', name: 'buildDirectory', value: '1'], [$class: 'BooleanParameterValue', name: 'DEBUG', value: true], [$class: 'BooleanParameterValue', name: 'GEOMETRYCONCRETE', value: true] , [$class: 'BooleanParameterValue', name: 'MECHANICS', value: true], [$class: 'BooleanParameterValue', name: 'METAMODEL', value: true], [$class: 'BooleanParameterValue', name: 'MKL', value: false], [$class: 'BooleanParameterValue', name: 'MPI', value: false], [$class: 'BooleanParameterValue', name: 'MUMPS', value: true], [$class: 'BooleanParameterValue', name: 'OPENMP', value: false], [$class: 'BooleanParameterValue', name: 'OPTIMIZE', value: true], [$class: 'BooleanParameterValue', name: 'PARDISO', value: false], [$class: 'BooleanParameterValue', name: 'SERIALIZATION', value: false], [$class: 'BooleanParameterValue', name: 'VISUALIZE', value: true]]
   } 
   catch(err) {
      throw(err)
   }
   stage 'test 2'
   build job: 'NuToSingle', parameters: [[$class: 'StringParameterValue', name: 'buildDirectory', value: '2'], [$class: 'BooleanParameterValue', name: 'DEBUG', value: true], [$class: 'BooleanParameterValue', name: 'GEOMETRYCONCRETE', value: false], [$class: 'BooleanParameterValue', name: 'MECHANICS', value: true], [$class: 'BooleanParameterValue', name: 'METAMODEL', value: false], [$class: 'BooleanParameterValue', name: 'MKL', value: false], [$class: 'BooleanParameterValue', name: 'MPI', value: false], [$class: 'BooleanParameterValue', name: 'MUMPS', value: true], [$class: 'BooleanParameterValue', name: 'OPENMP', value: true], [$class: 'BooleanParameterValue', name: 'OPTIMIZE', value: false], [$class: 'BooleanParameterValue', name: 'PARDISO', value: false], [$class: 'BooleanParameterValue', name: 'SERIALIZATION', value: false], [$class: 'BooleanParameterValue', name: 'VISUALIZE', value: false]]
   stage 'test 3'
   build job: 'NuToSingle', parameters: [[$class: 'StringParameterValue', name: 'buildDirectory', value: '3'], [$class: 'BooleanParameterValue', name: 'DEBUG', value: false], [$class: 'BooleanParameterValue', name: 'SERIALIZATION', value: false]]
}
```
The try catch block should be used in all tests (exemplarily only shown for the first one). Otherwise, the following pipeline jobs are only executed in case all previous jobs succeed. Instead of throwing in the catch block, an error flag can be set and only after the final jobs this error flag is evaluated (and then throws).

