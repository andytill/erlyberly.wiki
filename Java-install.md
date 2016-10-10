### Ubuntu

On Ubuntu using `apt-get`.

```shell
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```

### Mac OSX

Using homebrew, from http://stackoverflow.com/a/32811065.

```shell
brew update
brew tap caskroom/cask
brew install Caskroom/cask/java
```

If you see an error on OSX when building that looks something like `...Unsupported major.minor version 51.0...` make sure `JAVA_HOME` is in your path:

`export JAVA_HOME=/Library/Java/JavaVirtualMachines/#{your_jdk_version}.jdk/Contents/Home`

where `#{your_jdk_version}` is your JDK version. (ex. `jdk1.8.0_102`) 

Put it somewhere helpful for you. (ex. `~/.bash_profile`)
