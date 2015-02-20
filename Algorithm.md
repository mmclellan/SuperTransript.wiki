## Algorithm

As this project consists of multiple steps, this section will outline the approach to each section.

## BLAT output parsing

BLAT outputs a .psl file with each line describing the alignment of two transcripts. BLAT returns "blocks", regions that align that BLAT believe to be exons. Important information from the .psl file include the the size of the aligned section; the size of the transcripts; the number of blocks that align and the starting point of the blocks in each transcript.

Example of BLAT .psl file

Using the information on the blocks given by BLAT the sequences for each block is then found from the original .fasta file that contained the transcript sequences.

## Graph Construction

As each block sequence is produced it is passed to the function that builds the graph. For graph construction the library iGraph is used. iGraph has functions for creating graph objects. As the graph object is quite slow to iterate over and search, a hash table is also created to store which vertices have already been added to the graph.

Firstly an empty graph is constructed as well as an empty hash table. The iGraph object is able to store attributes for each node. When the graph is constructed we set global attributes so that each node created is given the same set of attributes. Each attribute works like a hash table, it stores a "key value" which has to be unique and then can store an object (a string, integer, list). For the graph designate an attribute to be "Base" which will store the base pair, and then an attribute for each transcript that will store the genomic co-ordinate that base is found in that transcript. Each vertex will also have a unique index for the graph.

Vertex attribute example with three transcripts. This base represents a Cytosine that is found in each transcript. Vertex 0 - "Base": C, "ENST00000338799.5":152, "ENST00000456483.2":123, "ENST00000206249.3":132
