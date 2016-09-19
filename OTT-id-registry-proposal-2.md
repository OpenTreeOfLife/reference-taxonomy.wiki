(Supersedes a previous proposal)

Anchor OTT ids using an analog of literature references. Each OTT id, in practice, comes from some version of some source.  For example, OTT id 244265 comes from id 40674 in the 2013-02-27 version of NCBI Taxonomy.

By anchoring to a particular version of the source, instead of just to the source series (NCBI, GBIF, etc.), we defend against changes in the source taxonomy between versions, specifically deletions and incompatible changes.  (I am not aware of any cases of incompatible changes to ids in sources, but it could happen.)

So the registry is just a four-column write-once table, with columns OTT id, source taxonomy series (e.g. 'ncbi'), source taxonomy date (or other version number - e.g. SILVA has its own numbering), and source taxon id.

To do anything with this, we need a way to find correspondences between OTT ids and source ids other than the one the OTT id is defined to synonymize.  There are two cases

1. An id in the same source series, e.g. NCBI taxon id 40674 in the 2014-01-06 version of NCBI Taxonomy
2. An id in a different source version, e.g. GBIF taxon id 359 in the 2013-07-02 version of the GBIF backbone

Both of these are instances of the 'alignment' problem that has to be solved in order to build OTT, and we have a heuristic solution for that.  The alignment policy is independent of the registry or the 'identity' of an OTT taxon.

For expedience one might choose not to align NCBI Taxonomy versions to one other; we could just assume that taxon ids correspond.  But to be rigorous, they really ought to be aligned, to make sure nothing funny is going on.