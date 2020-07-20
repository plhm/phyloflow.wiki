The first thing we will do is to de-multiplex the samples. By this I mean assigning each read from the sequencing run to its respective specimen. In my case, I have samples from multiple sequencing runs. This is non-ideal for a few reasons, including the possibility of [batch-effects][1], but it is the byproduct of how the project took place. If you sequenced all your samples in a single library across one or more lanes of sequencing, things should look simpler.

I will use STACK's process_radtags to de-multiplex the samples. This is a relatively straightforward procedure. Do notice that in addition to de-multiplexing samples, process-radtags can also filter low quality reads, dump sequences with mismatching barcodes, and rescue barcodes within a given number of base pairs. Check out the [STACKS][2] documentation to learn more about this. STACKS is a convenient way to taking all of these steps, but you should be able to do most of these steps on your own if you wanted to using different combinations of software.

Once you have a tag to specimen file that looks something like this:
```
AGCTA   charming_anole
CGGTA   dope_anole
CGTAC   awesome_anole
ACACA   mediocre_anole
GCCGT   meh_anole
TCAGT   anolis_sinixtro
```

You should be good to go.

You should know your restriction enzyme from the protocol you have used during your library preparation. I used Peterson et al.'s 2012 [ddRAD][3] protocol. We chose a pair of restriction enzymes that had proven to work well in squamates (e.g. [Leaché et al. 2015][4]) and that also presented satisfactory results in an *in silico* digestion of the closely related *Anolis carolinensis* genome. It is beyond the scope of this documentation to discuss the choice of reduced representation library preparation and associated restriction enzymes you should pick. There are a bunch of reviews out there on this, so I'd suggest you to pick one of those and start digging through the literature. In a nutshell, when we started this project ddRAD had proven to give satisfactory results when working with taxa that are closely related. This protocol produced a relatively low loci dropout and a good cost benefit. Other approaches like ['single' RAD][5] and [6][quaddRAD] also exist. Be sure to figure out which is best for you.

For the purposes of my study all of the barcodes were within 2 mutations of each other. Therefore, I allowed for barcodes differing by 1 nucleotide to be rescued by process_radtags (-r), and removed any read with an uncalled base (-c). I discarded reads for which the quality scores dropped below a phred score of 20 (-q -s 20) within a sliding window that included 15% of the read length (-w 0.15). I set aside reads that would be dropped to a separate file (-D) I used sbfI and mspI as restriction enzymes (--renz_1 & --renz_2, respectively).

[1]:https://en.wikipedia.org/wiki/Batch_effect#:~:text=In%20molecular%20biology%2C%20a%20batch,of%20interest%20in%20an%20experiment.
[2]:http://catchenlab.life.illinois.edu/stacks/
[3]:https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0037135
[4]:https://www.google.com/search?q=leach%C3%A9+ddrad&rlz=1C1CHBF_pt-BRUS837US837&oq=leach%C3%A9+ddrad&aqs=chrome..69i57j0l7.1546j0j7&sourceid=chrome&ie=UTF-8
[5]:https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1781356/
[6]:https://pubmed.ncbi.nlm.nih.gov/28247584/