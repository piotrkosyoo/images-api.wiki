# Welcome to the images-api wiki!

## Fixed error with GOPATH in a workspace

_If go env is **GOPATH="/var/lib/jenkins/go"** then just create temp folder on path and later remove. App will be in workspace bin folder_
_sh "rm -rf /var/lib/jenkins/go/src/images-api"_
_sh "mkdir /var/lib/jenkins/go/src/images-api"_
_sh "cp -r * /var/lib/jenkins/go/src/images-api"_
_sh "go env"_

_sh "go env"_

**_Error message_**

_GOHOSTARCH="amd64" GOHOSTOS="linux" GOOS="linux" GOPATH="/var/lib/jenkins/go" GORACE="" GOROOT="/usr/lib/golang"_

_Then create temp code in GOPATH it solve all problem with import packages_

_src/main.go:5:2: cannot find package in any of: /usr/lib/golang/src/ (from $GOROOT) /var/lib/jenkins/go/src/(from $GOPATH)_

_Or you can use dockerfile to build declarative agent_

_![](https://i.ibb.co/xs8Hk6v/Przechwytywanie.png)_
_![](https://i.ibb.co/r59vD6H/Przechwytywanie2.png)_