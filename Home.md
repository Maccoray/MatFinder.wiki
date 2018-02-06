# Matfinder HelloWorld

## How to install

1.If have no "dropins" folder that make a folder and name "dropins" in your Eclipse(or MAT) home path

2.Download finder_xxxx.jar(You can find local package in project "additional" folder) of this repository

3.Put the finder_xxxx.jar into the "dropins" folder

4.restart your eclipse or mat

## How to run

If you install matfinder to eclipse,then you must jump to eclipse's plugin folder and run follow cmd.

...\plugins>java -Dosgi.bundles=org.eclipse.mat.dtfj@4:start,org.eclipse.equinox.common@2:start,org.eclipse.update.configurator@3:start,org.eclipse.core.runtime@start -jar org.eclipse.equinox.launcher_1.3.0.v20140415-2008.jar -consoleLog -application org.eclipse.mat.api.parse "...\xxx.hprof" "...\FinderTask.xml"

If you install matfinder to MAT,then you can run follow cmd in the MAT-Home path directly.

MemoryAnalyzer -consolelog -application org.eclipse.mat.api.parse "...\xxx.hprof" "...\FinderTask.xml"

**...\xxx.hprof**:A memory dump file from Android OS for a app.

**...\FinderTask.xml**:A file like follow contents in it(you can use local xml to do it.In project "additional" folder).

And in FinderTask.xml,you will find the following xml-tag,and they are:

**.../MemoryRulesConfig.xml**:A memory rule config file is created by MatFinder(see section:https://github.com/Maccoray/MatFinder/wiki/Memory-rule).

**.../outputfolder**:Output file created by the cmd runing after(see section:What's mean of the outputfiles).