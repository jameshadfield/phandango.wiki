Phandango is a fully interactive tool to allow visualisation of a phylogenetic tree, associated metadata and genomic information such as recombination blocks, pan-genome contents or GWAS results. It's an interactive web app, so you just open [this page](https://jameshadfield.github.io/phandango) and drag your data files onto the browser, or load any of the examples available on the page. [[Input data formats]] details which files are accepted. 

1. <a href="#panels">Panel Layout</a>
  1. <a href="#tree">Phylogeny</a>
  1. <a href="#what">Metadata</a>
  1. <a href="#what">Genome Annotation</a>
  1. <a href="#what">Recombination Blocks / Pan genome blocks</a>
  1. <a href="#what">Recombination line graph</a>
  1. <a href="#what">GWAS results</a>
1. <a href="#roadmap">Roadmap</a>
1. <a href="#faq">F.A.Q.</a>
  1. <a href="#svg">Saving as a vector image</a>
  1. <a href="#what">Browser quirks</a>
  1. <a href="#what">My data didn't display!?!</a>
  1. <a href="#what">Is my data being uploaded to a server?</a>


<a name="panels" />
## Panel Layout

[[https://raw.githubusercontent.com/jameshadfield/phandangoExampleData/master/wikiImages/panels.png|alt=panels]]

<a name="tree" />
#### Phylogenetic tree

<a name="blocks" />
#### Genomic Data

##### Recombination Blocks
Recombination regions are displayed as coloured blocks relative to the taxa involved (vertical axis) and the genomic region affected (horizontal axis). 
* Because Gubbins provides some metadata with each block (number of SNPs e.t.c), hovering over gubbins blocks displays this.
* Gubbins blocks are coloured red if they are *ancestral*, i.e. occured at a non-terminal node, and blue if they only affect one isolate, i.e. happened at the leaf.
* BRAT NextGen provides the *homeCluster* information with blocks which can be used to infer which part of the tree was the donor. These are indicated as a column of metadata and contribute the colour of the blocks.
* If Gubbins and BratNextGen data are loaded, as in the PMEN1 example, you may toggle between the different datasets via the settings menu of the key shortcuts *z*, *x*, *c* and *v*, as shown in the following gif. This toggles between Gubbins (*z*); Gubbins Per Taxa, i.e. every event occurs at the leaf similar to BRAT NextGen (*x*); BRAT NextGen (*c*) and a merge (*v*), where Gubbins-only regions are blue, BRAT NextGen-only regions are orange and green indicates regions inferred by both algorithms. 
[[https://raw.githubusercontent.com/jameshadfield/phandangoExampleData/master/wikiImages/toggleBlocks.gif|alt=zxcv]]


<a name="roadmap" />
## Roadmap
Phandango is still under development - here's a list of (big) objectives for us, although there is no guarantee that these will be done. As always, we welcome contributions from anyone!

* Back-button support
* Multiple plot display
* Multiple contig support (partially implemented)
* ClonalFrameML & fastGEAR input
* SNP display (VCF / tab file)
* Homoplasic SNP display
* Searching for gene / taxa
* Persist data via server & an obfusciated URL
* Display of r/m values, bootstrap support on tree nodes
* BEAST display
* Tree tips coloured by selected metadata

<a name="faq" />
## F.A.Q.

<a name="svg" />
#### Saving as a vector image

* Pressing *p* will save the data, as currently displayed, as a vector SVG file.
* The saved filename (in most browsers) is *Phandango.svg*, however in Safari this is downloaded as *Untitled* which must be manually renamed to *.svg*.
* SVG files can be opened in a browser or image editing program such as Illustrator
* [imagemagick](http://www.imagemagick.org/script/index.php) can be used to convert between SVG and PDF / PNG formats. 