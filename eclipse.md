## Create Desktop Entry for Eclipse
First of all install the Eclipse IDE from their website into the /opt folder.
Now we create a Desktop entry which lets you startup Eclipse from the launcher panel within the ROS environment:

1. Create the following file and enter:
```
sudo gedit /usr/share/applications/eclipse.desktop
```
2. Adapt the followig code to reflect your system:
```
[Desktop Entry]
Name=Eclipse
Type=Application
Exec=bash -i -c "source /opt/ros/kinetic/setup.bash && source /home/USERNAME/CATKIN_WS/devel/setup.bash && /opt/eclipse/eclipse" 
Terminal=false 
Icon=/opt/eclipse/icon.xpm
Comment=Integrated Development Environment 
NoDisplay=false 
Categories=Development;IDE 
Name[en]=eclipse.desktop
```
where you should adapt USERNAME and CATKIN_WS to yourself.

## Build packages such that Eclipse can import them properly
1. Go into your catkin workspace and build everything using the following command:
```
catkin build  --force-cmake -G"Eclipse CDT4 - Unix Makefiles"
```
Optionally you can additionally use the -DCMAKE_BUILD_TYPE=Debug argument in case code should be compiled for debugging.
2. Run the following script from the root of your workspace to create the required .project files:
```
ROOT=$PWD
cd build
for PROJECT in `find $PWD -name .project`; do
    DIR=`dirname $PROJECT`
    echo $DIR
    cd $DIR
    awk -f $(rospack find mk)/eclipse.awk .project > .project_with_env && mv .project_with_env .project
done
cd $ROOT
```
