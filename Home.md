[[https://raw.githubusercontent.com/jameshadfield/phandangoExampleData/master/wikiImages/logo600.png|alt=logo]]

Phandango is a fully interactive tool to allow visualisation of a phylogenetic tree, associated metadata and genomic information such as recombination blocks, pan-genome contents or GWAS results. It's an interactive web app, so you just open [this page](https://jameshadfield.github.io/phandango) and drag your data files onto the browser (see  [[Input data formats]]), or load any of the examples available on the page. 

1. <a href="Panel Layout">Panel Layout</a>
  1. <a href="Panel Layout#tree">Phylogeny</a>
  1. <a href="Panel Layout#metadata">Metadata</a>
  1. <a href="Panel Layout#annotation">Genome Annotation</a>
  1. <a href="Panel Layout#blocks">Recombination Blocks / Pan genome blocks</a>
  1. <a href="Panel Layout#lineGraph">Line graph</a>
  1. <a href="Panel Layout#gwas">GWAS results</a>
  1. <a href="Panel Layout#resizing">Resizing panels</a>
1. <a href="Roadmap">Roadmap</a>
1. <a href="FAQ">F.A.Q.</a>
  1. <a href="FAQ#svg">Saving as a vector image</a>
  1. <a href="FAQ#browser">Browser quirks</a>
  1. <a href="FAQ#problem">My data didn't display!?!</a>
  1. <a href="FAQ#serverClient">Is my data being uploaded to a server?</a>
  1. <a href="FAQ#bug">I've found a bug!</a>
  1. <a href="FAQ#licence">Licence</a>
1. <a href="Input data formats">Input data formats</a>
  1. <a href="Input data formats#svg">Saving as a vector image</a>
  1. <a href="Input data formats#browser">Browser quirks</a>
  1. <a href="Input data formats#trees">Trees</a>
  1. <a href="Input data formats#metadata">Metadata</a>
  1. <a href="Input data formats#annotations">Genome Annotations</a>
  1. <a href="Input data formats#blocks">Genomic data (blocks)</a>
    1. <a href="Input data formats#gubbins">Gubbins</a>
    1. <a href="Input data formats#brat">BRAT NextGen</a>
    1. <a href="Input data formats#roary">ROARY</a>
  1. <a href="Input data formats#gwas">GWAS data</a>
1. <a href="#What's-new">What's new? (version changelog)</a>

***

Phandango was designed and built by [James Hadfield](mailto:jh22@sanger.ac.uk) (PhD student) and [Simon Harris](http://www.sanger.ac.uk/people/directory/harris-simon) (Senior Staff Scientist) at the [Wellcome Trust Sanger Institute](http://www.sanger.ac.uk), Cambridge, U.K.

Many thanks to [The Centre for Genomic Pathogen Surveillance (CGPS)](http://www.sanger.ac.uk/science/collaboration/centre-global-pathogen-surveillance-cgps) especially Richard Goater for help and advice.

Phandango makes use of:
* [Phylocanvas](http://phylocanvas.org/)
* [React](https://facebook.github.io/react/)
* [Redux](http://redux.js.org/) 
* [canvas2svg](https://github.com/gliffy/canvas2svg)