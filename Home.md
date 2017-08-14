[[https://raw.githubusercontent.com/jameshadfield/phandangoExampleData/master/wikiImages/logo600.png|alt=logo]]

Phandango is a fully interactive tool to allow visualisation of a phylogenetic tree, associated metadata and genomic information such as recombination blocks, pan-genome contents or GWAS results. It's an interactive web app, so you just open [phandango.net](https://jameshadfield.github.io/phandango) and drag your data files onto the browser, or load any of the provided examples.

***

1. <a href="How To Use">How To Use</a>
    1. <a href="How To Use#panel-layout">Panel Layout</a>
    1. <a href="How To Use#phylogenetic-tree">Phylogeny</a>
    1. <a href="How To Use#metadata">Metadata</a>
    1. <a href="How To Use#genome-annotation">Genome Annotation</a>
    1. <a href="How To Use#genomic-data">Recombination / Pan-genome blocks</a>
    1. <a href="How To Use#line-graph">Line graph</a>
    1. <a href="How To Use#gwas-results">GWAS (Manhatten plots)</a>

1. <a href="Input data formats">Input Data Formats</a>
    1. <a href="Input data formats#phylogenies-trees">Phylogenies (trees)</a>
    1. <a href="Input data formats#metadata">Metadata</a>
    1. <a href="Input data formats#genome-annotations">Genome Annotations</a>
    1. <a href="Input data formats#genomic-data-recombination-blocks-pan-genome-output">Genomic data</a>
        1. <a href="Input data formats#gubbins">Gubbins (recombination data)</a>
        1. <a href="Input data formats#brat-nextgen">BRAT NextGen (recombination data)</a>
        1. <a href="Input data formats#roary-pan-genome">ROARY (pan genome data)</a>
    1. <a href="Input data formats#manhattan-plots">Manhattan plots (GWAS data)</a>

1. <a href="FAQ">Frequently Asked Questions / Problems</a>
    1. <a href="FAQ#svg">Saving as a vector image</a>
    1. <a href="FAQ#browser">Browser quirks</a>
    1. <a href="FAQ#problem">My data didn't display!?!</a>
    1. <a href="FAQ#serverClient">Is my data being uploaded to a server?</a>
    1. <a href="FAQ#bug">I've found a bug!</a>
    1. <a href="FAQ#licence">Licence</a>

1. <a href="Changelog">Changelog & Roadmap </a>

***

Phandango was designed and built by [James Hadfield](mailto:jh22@sanger.ac.uk) and [Simon Harris](http://www.sanger.ac.uk/people/directory/harris-simon) at the [Wellcome Trust Sanger Institute](http://www.sanger.ac.uk), Cambridge, U.K.
James now works on [nextstrain](http://www.nextstrain.org) at the Fred Hutch in Seattle.

Many thanks to [The Centre for Genomic Pathogen Surveillance (CGPS)](http://www.sanger.ac.uk/science/collaboration/centre-global-pathogen-surveillance-cgps) especially Richard Goater for help and advice.

Phandango makes use of:
* [Phylocanvas](http://phylocanvas.org/)
* [React](https://facebook.github.io/react/)
* [Redux](http://redux.js.org/) 
* [canvas2svg](https://github.com/gliffy/canvas2svg)