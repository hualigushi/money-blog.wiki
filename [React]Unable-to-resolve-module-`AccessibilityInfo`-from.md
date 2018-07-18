i had the same issue.

previous my react-native version was

C:\WINDOWS\system32>react-native -v
react-native-cli: 2.0.1
react-native: 0.56.0
then i uninstall react-native

C:\WINDOWS\system32>npm uninstall -g react-native-cli
removed 41 packages in 3.999s
then i installed react-native

npm install react-native@0.55.4
again intsalled

npm install -g react-native-cli@1.2.0
then this installation of creating react-native project work out

react-native init --version="0.55.4" myprojectname