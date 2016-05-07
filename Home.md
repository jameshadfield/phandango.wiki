[[https://raw.githubusercontent.com/jameshadfield/phandangoExampleData/master/wikiImages/logo600.png|alt=logo]]

Phandango is a fully interactive tool to allow visualisation of a phylogenetic tree, associated metadata and genomic information such as recombination blocks, pan-genome contents or GWAS results. It's an interactive web app, so you just open [this page](https://jameshadfield.github.io/phandango) and drag your data files onto the browser (see  [[Input data formats]]), or load any of the examples available on the page. 

1. <a href="#panels">Panel Layout</a>
  1. <a href="#tree">Phylogeny</a>
  1. <a href="#metadata">Metadata</a>
  1. <a href="#annotation">Genome Annotation</a>
  1. <a href="#blocks">Recombination Blocks / Pan genome blocks</a>
  1. <a href="#lineGraph">Line graph</a>
  1. <a href="#gwas">GWAS results</a>
  1. <a href="#resizing">Resizing panels</a>
1. <a href="#roadmap">Roadmap</a>
1. <a href="#faq">F.A.Q.</a>
  1. <a href="#svg">Saving as a vector image</a>
  1. <a href="#browser">Browser quirks</a>
  1. <a href="#problem">My data didn't display!?!</a>
  1. <a href="#serverClient">Is my data being uploaded to a server?</a>
  1. <a href="#bug">I've found a bug!</a>
  1. <a href="#licence">Licence</a>
1. <a href="#contact">Who's behind this?</a>

1. <a href="Input data formats#metadata">tesing</a> 
<a name="panels" />
## Panel Layout

[[https://raw.githubusercontent.com/jameshadfield/phandangoExampleData/master/wikiImages/panels.png|alt=panels]]

The layout is designed around a phylogeny and a linearized genome, but these are not essential! For instance, you can display just a tree with metadata, or just a genome annotation and GWAS results. The layout is designed to be flexible and display whatever data you provide, and you may resize the panels as you see fit. If you would like to visualise geographical data, such as GPS co-ordinates then you may want to take a look at [microreact](http://www.microreact.org).


<a name="tree" />
#### Phylogenetic tree
* You may zoom with a trackpad / mouse wheel, and by holding ctrl/cmd you can zoom the tree in the horizontal direction only. 
* Drag the tree to move it
* Right clicking brings up some general display options
* Right clicking on a node allows you to redraw the subtree  
We use [phylocanvas](http://phylocanvas.org/) created by the [Centre for Genomic Pathogen Surveillance] (http://www.sanger.ac.uk/science/collaboration/centre-global-pathogen-surveillance-cgps) to display the tree, so thanks to everyone involved!

<a name="metadata" />
#### Metadata
* Metadata appears as coloured blocks in line with the associated taxa in the tree (so a tree is essential).
* Hovering over blocks shows you the data for each block
* Pressing *k* toggles a key
* In the settings menu (see link in header or press *s*) you may toggle columns on or off.
* You can group columns (so that the same values in different columns have the same colour) as well as providing your own colours - see [[Input data formats#metadata]] for details.
[[https://raw.githubusercontent.com/jameshadfield/phandangoExampleData/master/wikiImages/meta.png|alt=meta]]
As an example of how just metadata and a phylogeny can be, this image shows a subset of the Grad *et al.,* data available as an example dataset. Immediately we can identify a subclade which is ceftriaxone susceptable but azithromycin resistant, and start to understand the location of isolates in this clade.

<a name="annotation" />
#### Genome Annotation
[[https://raw.githubusercontent.com/jameshadfield/phandangoExampleData/master/wikiImages/annotation.png|alt=annotation]]
* The genome annotation panel shows both contigs and genes, which, when hovered over, display the available information.
* If the data is from a pan-genome analysis (Left Hand Side of screenshot), the contigs and genes are inferred from the pan-genome content and, as such, the ordering may not be related to the genome order. 
* If the annotation is provided from a *gff* (Right Hand Side) then colours are taken from the gff (if provided). 


<a name="blocks" />
#### Genomic Data

##### Recombination Blocks
Recombination regions are displayed as coloured blocks relative to the taxa involved (vertical axis) and the genomic region affected (horizontal axis). 
* Because Gubbins provides some metadata with each block (number of SNPs e.t.c), hovering over Gubbins blocks displays this.
* Gubbins blocks are coloured red if they are *ancestral*, i.e. occurred at a non-terminal node, and blue if they only affect one isolate, i.e. happened at the leaf.
* BRAT NextGen provides the *homeCluster* information with blocks which can be used to infer which part of the tree was the donor. These are indicated as a column of metadata and contribute the colour of the blocks.
* If Gubbins and BratNextGen data are loaded, as in the PMEN1 example, you may toggle between the different datasets via the settings menu of the key shortcuts *z*, *x*, *c* and *v*, as shown in the following gif. This toggles between Gubbins (*z*); Gubbins Per Taxa, i.e. every event occurs at the leaf similar to BRAT NextGen (*x*); BRAT NextGen (*c*) and a merge (*v*), where Gubbins-only regions are blue, BRAT NextGen-only regions are orange and green indicates regions inferred by both algorithms. 
[[https://raw.githubusercontent.com/jameshadfield/phandangoExampleData/master/wikiImages/toggleBlocks.gif|alt=zxcv]]

##### Pan-Genome output
Pan-genome content is displayed as presence / absence blocks relative to an ordering of genes and contigs which appear in the Genome Annotation panel. Hovering over each block shows you the individual gene name. Note that the ordering of the genes is specific to the input, and should not be thought of as a true genome annotation!

<a name="lineGraph" />
#### Line graph
[[https://raw.githubusercontent.com/jameshadfield/phandangoExampleData/master/wikiImages/lineGraph.png|alt=lineGraph]]
The line graph displayed when genomic block data is loaded is flexible and aims to summarise the data in the above panel. * If recombination data is displayed, then a single filled in line (A, black) is shown which summarises the recombination profile over the loaded dataset. 
* If you highlight a node (by selecting on the tree), then a second line (A, grey) appears which shows the recombination profile for the selected subclade.
* If both Gubbins & BRAT datasets are loaded, two lines appear (B) which show the differing recombination profiles inferred by each.
* For pan genome analysis, the filled in line (C, blue) shows the number of isolates carrying a gene at each position. When a sub-tree is selected, a second line appears (C, grey) showing the profile for that sub-tree. By seeing where the two lines intersect you can find regions where only the subtree contains those genomic regions.

<a name="gwas" />
#### GWAS results
[[https://raw.githubusercontent.com/jameshadfield/phandangoExampleData/master/wikiImages/gwas.png|alt=gwas]]
* If GWAS results are loaded then they replace the line graph
* (A) shows GWAS results at a genome-wide level
* (B) by simply zooming into the boxed region in (A) we can easily correlate these variants with a genome annotation (not shown)
* The colour is determined by the *R^2* value.
* This example uses the available example dataset (Chewapreecha *et al.*) which combines an investigative dataset and a replication dataset. By giving each dataset a different *R^2* value we may give each dataset a different colour. 

<a name="resizing" />
#### Resizing panels
The relative sizes of each panel are most easily adjusted by dragging the small grey circles at the edge of panels, as shown in this screenshot:
[[https://raw.githubusercontent.com/jameshadfield/phandangoExampleData/master/wikiImages/resizeHandles.png|alt=resizeHandles]]
If the circles don't work or things go pear shaped, you can change the panel sizes in the settings menu (press *s* to quickly toggle this). Likewise, if the tree dissapears, try right clicking in the tree panel and selecting *redraw original tree*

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
* Persist data via server & an obfuscated URL
* Display of r/m values, bootstrap support on tree nodes
* BEAST display
* Tree tips coloured by selected metadata

<a name="faq" />
## F.A.Q.

<a name="svg" />
#### Saving as a vector image

* Pressing *p* will save the data, as currently displayed, as a vector SVG file.
* The saved filename (in most browsers) is *Phandango.svg*, however in Safari this is downloaded as *Untitled* which can be manually renamed to *.svg*.
* SVG files can be opened in a browser or image editing program such as Illustrator or [Inkscape](https://inkscape.org/en/)
* [Imagemagick](http://www.imagemagick.org/script/index.php) can be used to convert between SVG and other formats such as PDF or PNG. 

<a name="browser" />
#### Browser Quirks
Making things work consistently over different browsers and different operating systems is a bit of a nightmare. For best results we recommend using [Chrome](https://www.google.com/chrome/browser/desktop/), but we have also tested it on Firefox (versions 45+), Opera (versions 36+) and Safari (versions 9+). We haven't been able to test Edge, and best of luck if you're using IE.
* Saving a *svg* in safari will download a file called *Unknown* which you will probably want to change to *.svg*

<a name="problem" />
#### My data didn't display!?!
Hard to diagnose! Make sure you can load one of the example datasets first, then check the [[Input data formats]] page on this wiki. For very large files (especially ROARY *csv*s) you may need to use a script (see [[Input data formats]]) to minimise the file size! Don't hesitate to get in touch if you are still having problems. 

<a name="serverClient" />
#### Is my data being uploaded to a server?
No. Phandango runs completely on your computer and your files are not sent anywhere. We use Google Analytics to track usage, that's it.

<a name="bug" />
#### I've found a bug!
Damn. Please let us know via [email](mailto:jh22@sanger.ac.uk) or file an [issue on GitHub](https://github.com/jameshadfield/phandango/issues) with as much information as possible. 

<a name="licence" />
#### Licence
[MIT](https://tldrlegal.com/license/mit-license#summary)

<a name="contact" />
## Who's behind this?
Phandango was designed and built by [James Hadfield](mailto:jh22@sanger.ac.uk) (PhD student) and [Simon Harris](http://www.sanger.ac.uk/people/directory/harris-simon) (Senior Staff Scientist) at the [Wellcome Trust Sanger Institute](http://www.sanger.ac.uk), Cambridge, U.K.

Many thanks to [The Centre for Genomic Pathogen Surveillance (CGPS)](http://www.sanger.ac.uk/science/collaboration/centre-global-pathogen-surveillance-cgps) especially Richard Goater for help and advice.

Phandango makes use of:
* [Phylocanvas](http://phylocanvas.org/)
* [React](https://facebook.github.io/react/)
* [Redux](http://redux.js.org/) 
* [canvas2svg](https://github.com/gliffy/canvas2svg)