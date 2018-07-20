* Windows System Tray application to show go.cd pipeline status

### Design Goals 

* Correct reporting of go.cd status (cctray has bug that multistage pipelines do not report status correctly)
* No need to add and remove pipelines - new pipelines added automatically, old pipelines removed automatically
* Better highlighting of broken builds
* Better notification to build breaker
