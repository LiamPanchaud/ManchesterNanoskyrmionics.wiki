[Home](home) > [Setup guides](Setup-guides)

## Micromagnetic simulation 

mumax3 is a GPU-accelerated micromagnetic simulation program developed at the DyNaMat group of Prof. Van Waeyenberge at Ghent University. The code is written and maintained by Arne Vansteenkiste.  

Mumax3 uses a scripting language that is essentially a subset of [Golang](https://golang.org/). Scripts are saved in `.mx3` format and run using the `mumax3` executable. Space-dependent output is stored in the [OOMMF](https://math.nist.gov/oommf/)-compatible `.ovf` format, and mumax3 features utilities for converting these data via `mumax3-convert`. 

## Exmaple (taken from the Mumax3 webpage) 

There are several standard problems to verify that the installation is up and running correctly. The below script is [standard problem #4](https://www.ctcms.nist.gov/~rdm/mumag.org.html).

```go
SetGridsize(128, 32, 1)
SetCellsize(500e-9/128, 125e-9/32, 3e-9)

Msat  = 800e3
Aex   = 13e-12
alpha = 0.02

m = uniform(1, .1, 0)
relax()
save(m)    // relaxed state

autosave(m, 200e-12)
tableautosave(10e-12)

B_ext = vector(-24.6E-3, 4.3E-3, 0)
run(1e-9)
```

It is run using `mumax3 script_name.mx3` and outputs to a file `script_name.out` which contains the `.ovf` files and the table of magnetisation in each axis over time. To convert `.ovf` files to png files, use `mumax3-convert -png *.ovf`. These can then be stitched into a video using [ffmpeg](https://ffmpeg.org/) or a similar tool. Space-dependent magnetisation vectors can be visualised via some other tools including [mumax-view](https://github.com/JeroenMulkers/mumax-view), [Muview2](https://grahamrow.github.io/Muview2/), and [ParaView](www.paraview.org).

### [Mumax3 use on High Performance Computing cluster](http://ri.itservices.manchester.ac.uk/csf3/software/applications/mumax/) (UoM users only)

### [Mumax3 webpage with installation, examples, and API documentation](https://mumax.github.io/)

### [Google group of Mumax3](https://groups.google.com/g/mumax2)

### [Mumax3 workshop](https://mumax.ugent.be/mumax3-workshop/)