## THIS PROJECT IS ARCHIVED

Intel will not provide or guarantee development of or support for this project, including but not limited to, maintenance, bug fixes, new releases or updates. 
Patches to this project are no longer accepted by Intel.  
If you have an ongoing need to use this project, are interested in independently developing it, or would like to maintain patches for the community, please create your own fork of the project.  

contact: webadmin@linux.intel.com


# oneapi-cli tool

## ⚠️ End-of-Life Notice

This project is scheduled to reach its End-of-Life (EOL).

* oneapi-cli for oneAPI is discontinued in the 2026.3.0 release.
* No further updates or maintenance will be provided after the 2026.3.0 release.
* Issues and pull requests will no longer be monitored or addressed.
* The repository may be archived in the near future.

***

## [Original README Content]

[![Go Report Card](https://goreportcard.com/badge/github.com/intel/oneapi-cli)](https://goreportcard.com/report/github.com/intel/oneapi-cli)

`oneapi-cli` is a tool to help you get started with Intel<sup>®</sup> oneAPI

## Where to find Intel<sup>®</sup>  oneAPI.

This tool does not provide any of the tools that may be required to compile/run the samples `oneapi-cli` can extract for you.

Please visit https://software.intel.com/en-us/oneapi for details.

## Development Install 

Fetch using 
```bash
go get github.com/intel/oneapi-cli
``` 
Alternatively see the tags/releases for a binary build for your OS.

## Building
Go 1.26.6 should be used to build the CLI/TUI app.

```bash
git clone https://github.com/intel/oneapi-cli.git
cd oneapi-cli
go build
./oneapi-cli
```

There is also a `build.sh` which will embed version information within the build.
