Welcome to the EDF wiki!

This repository aims to implement the [EDF+ file standard](http://www.edfplus.info/) for the [Go programming language](https://golang.org/).

Getting started
---------------

To install this package on your machine, run the following command:

```
go get github.com/ishiikurisu/edf
```

Example usage
-------------

This snippet shows how to convert the EDF file to a CSV one, using tools already available on the package.

``` go
package main

import "github.com/ishiikurisu/edf"
import "fmt"

func main() {
    edfFile := "your_file.edf"
    header, records := edf.ReadFile(edfFile)
    fmt.Println(edf.WriteCSV(header, records))
}
```

Credits
-------

This repository was written by [Cristiano Silva Jr.](http://www.crisjr.eng.br) while working on the Laboratory of Neuroscience and Behaviour from the University of Brasilia.
