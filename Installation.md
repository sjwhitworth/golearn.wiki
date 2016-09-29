GoLearn is a Go library that's relatively standard apart from a few optional C dependencies. To install it, [you'll need to install Go 1.4 or later first](http://golang.org/doc/install). 

## Installation

### System dependencies
* You'll need to have a compatible compiler installed (to check, run `g++` in your terminal.)
* GoLearn uses [Gonum's BLAS wrapper](https://github.com/gonum/blas), which requires OpenBLAS or similar to be installed. Follow these [installation instructions](https://github.com/gonum/blas#installation), which are os-specific and may require you to install a C library.

### Installing GoLearn's internal dependencies
After installing go and the system dependencies, type 
```bash
go get -t -u -v github.com/sjwhitworth/golearn
```

### Completing the installation
Run the following to complete installation.
```bash
cd $GOPATH/src/github.com/sjwhitworth/golearn
go get -t -u -v ./...
```

## Common problems

On Linux and Mac OS X, you can verify that Go is installed correctly via your terminal. [Try compiling the example program](http://golang.org/doc/install) to verify that your installation is working correctly. 

**Your `go` directory must exist in your home directory and be writeable.**
	If it isn't, type `cd && mkdir go` to create it. 

**Your `GOPATH` and `PATH` variables must be set correctly.** 
* To verify, type `echo $GOROOT` and `echo $GOPATH`. 
* Your `$GOPATH` variable should include your `$GOROOT`,  plus a `bin/` directory. For example, if `$GOROOT` is set to `/home/sen/go`, `$GOPATH` should be set to `/home/sen/go/bin`
* To make sure that these variables are setup correctly, add `export GOROOT=$HOME/go` and `export PATH=$PATH:$GOROOT/bin` to your Bash configuration file. 

## Support status
<table>
<tr>
<td>Operating Systems</td><td>Mac OS X 10.8 <br /> Ubuntu 14.04 <br /> OpenSUSE 13.1</td></tr>
<tr><td>Go version</td><td>1.2</td></tr>
<tr><td>GoLearn version</td><td>Current</td></tr>
<tr><td>Support status</td><td>Current</td>
<tr><td>Next revision</td><td>On version upgrade</td></tr>
</table>

### Mac OS X 10.8
* BLAS installation via HomeBrew has not been confirmed working. 