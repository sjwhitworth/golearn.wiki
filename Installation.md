GoLearn is a Go library that's relatively standard apart from a few optional C dependencies. To install it, [you'll need to install Go 1.2 or later first](http://golang.org/doc/install). 

## Installation

### System dependencies
* You'll need to have a compatable compiler installed (to check, run `g++` in your terminal.)
* GoLearn uses [Gonum's BLAS wrapper](https://github.com/gonum/blas), which requires OpenBLAS or similar to be installed. 

#### Installing a BLAS implementation

##### Installing OpenBLAS on Ubuntu

```bash
sudo apt-get install libopenblas-dev
```

##### Installation on OpenSUSE 13.1
```bash
sudo zypper in blas-devel cblas-devel
```

##### Installation on OSX 10.9+
```brew install homebrew/science/openblas```

#### Completing the installation of Gonum's BLAS wrapper 

After installing a BLAS implementation, type the following commands 
```bash
go get github.com/gonum/blas
cd $GOPATH/src/github.com/gonum/blas
go install ./...
```

If go install fails on OSX 10.9+, try the following instead `CGO_LDFLAGS="-framework Accelerate" go install ./...`.

On Ubuntu 14.04, modify `$GOPATH/src/github.com/gonum/blas/cblas/blas.go` and modify the line beginning `#cgo linux LDFLAGS:` to read `#cgo linux LDFLAGS: -L/usr/lib -lopenblas`. /usr/lib should be the path to the openblas library. If not, use `dpkg -L libopenblas-dev` to find the path

On OpenSUSE 13.1, modify `$GOPATH/src/github.com/gonum/blas/cblas/blas.go` and modify the line beginning `#cgo linux LDFLAGS:` to read `#cgo linux LDFLAGS: -lblas -lcblas`.

On OSX 10.9+ modify, `$GOPATH/src/github.com/gonum/blas/cblas/blas.go` and modify the lines beginning `#cgo darwin LDFLAGS:` to include your brew install response path AND the Accelerate packages 
```
#cgo darwin LDFLAGS: -DYA_BLAS -DYA_LAPACK -DYA_BLASMULT -framework Accelerate
#cgo darwin LDFLAGS: -L/usr/local/opt/openblas/lib -lopenblas
```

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