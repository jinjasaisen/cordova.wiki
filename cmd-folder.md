# cmd directory contains the cmd for cordova

# create.sh

cordova create $1 com.crd.$1 $1 -d

# platform.sh

cd $1
cordova platform add android
cordova plugin add cordova-plugin-device
cordova plugin add cordova-plugin-console

# run.sh

cd $1
cordova run android -d --debug

