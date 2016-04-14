## Requirements:

  1. Stability
  2. Support provenance tracking (source and version awareness)
    - distinguish versions of X from ongoing X
  3. support use cases...

## Use cases:

  1. Mint OTT ids for user-added (study) "taxa" to put into a nexson file; an operation to be performed by the add-some-taxa user interface.
  2. Patches to OTT independent of any study; either written without benefit of UI, like the current patch systems, or using some as yet undesigned UI.
  3. When preparing a new OTT release, smasher needs a bunch of new OTT ids for "new" "taxa" coming in from
     new versions of source taxonomies.
  4. OTT ids are stored in nexson files and it would be nice to know what old ones mean and whether 'meaning' has changed over time.

## What is in the registry?

At an abstract level, each OTT id is associated in the registry with a
pair <version-spec, export-id>.  A 'version' (defined
here by fiat) is a machine-readable, archivable particular snapshot of
some resource, where a 'resource' is some potentially changing
editable document or database, such as NCBI taxonomy.  For example, if the resource is NCBI taxonomy (which changes over time), a version of it is a particular snapshot or download of the taxdump.tgz file from their web site.  (A 'version-spec' is
something that specifies a version; to be discussed later.)

An export-id is a hook into the content of the version; for NCBI it
would be an NCBI taxon id, but for some resources it might just be a
name.  Heuristically an export-id applied to two versions of the same
resource will probably give you something with similar function (the
"same taxon"), but this is not a requirement, and how true it is may
depend on which resource you're talking about.

That is, we anchor OTT ids to a particular node in a particular version of an imported
taxonomy, the version where the "taxon" was first seen by the OTT builder.

A salient aspect of this proposal, compared to a previous proposal, is that taxonomic relationships are not in the registry.  They are in things *referenced* by the registry (versions), but not in the registry itself.  Any requirements on interpretation of OTT ids as referring to taxa, clades, etc. are outside the scope of the registry.

The *intent* is that an OTT id refer to an equivalence class of nodes, usually nodes in different versions all considered to have the same interpretation (maybe to "represent the same taxon"). The particular equivalence class would be the one containing the node named in the OTT id's registration. But how those equivalence classes are to be constituted is up to the application layer, not the registry, and unlike the registrations, may change as new information becomes available.

## For a study or patch, what is the "resource" and what are its versions?

I'll define a "taxonomic claim" (or just "claim") resource to be a
document in any github repo
intended to amend or correct OTT.  This covers the first two use
cases.  For the new-taxa-from-study use case, the claim is written
(created, versioned) during the curation process.  Versions are
particular versions of the document.

The contents of a claim is written in the "claim language" yet to be
designed.  (Probably JSON syntax, if that helps.)  Things the claim
language has to be able to do are

  1. provide an export-id namespace of some kind,
  2. anchor the export-ids in the taxonomic literature (ideally by
       taxonomic name plus DOI; also Genbank id and anything else
       that might be useful for deciding whether another "taxon" (from another taxonomy or claim resource version) is the same as this one),
  3. provide taxonomic relationships expressed in terms of these export-ids
       (i.e. between the "taxa" represented by the ids)
  4. relate these export-ids to nodes defined outside this claim version,
     e.g. to nodes in versions of other resources that already have
     OTT ids.
  5. permit comparison and analysis of successive versions of the
     claim resource
  6. support the things people are asking for in regard to OTT: "define new taxa",
     change relationships, delete from OTT, align or disalign to other 
     resources, define synonyms, change spelling, set flags, etc.

Also see [here](https://github.com/OpenTreeOfLife/reference-taxonomy/wiki/Thoughts-on-'third-generation'-community-taxonomy-editing-system).

## What has to happen for registration

First, avoid minting new OTT ids.  Align "taxa" used inside the
resource version under construction to nodes in OTT (preferably
latest) or the registry in general, when possible, using TNRS,
taxonomy alignment, resource version alignment, explicit directives,
etc. - every trick available.  Otherwise an opportunity for synthesis
will be lost.  Matches can be made retrospectively (OTT id
"synonyms") but better to get it right the first time.

If at least one node has no suitable already-registered id:

1. Obtain provisional OTT ids from a registry API.  Invoke the
    service passing it the list of export-ids that are in need of OTT
    ids.  The service returns one new OTT id per provided export-id,
    plus a "password" enabling one to complete the registration by
    providing the final version-spec to a second service.
2. Store OTT ids in resource (resource = study nexson, OTT, etc.)
3. Write new version of resource, obtaining the new version's
    version-spec
4. Invoke second API service passing it the password and the
    version-spec.  This completes the registration.

## Resources and versions

The registry will have to refer to versions, i.e. it will contain
version-specs.  Version-specs will have to be as durable as any id in
the registry.

One way to do this is to register version-specs for versions, using
almost the same apparatus as for nodes.  A version registration will
need a resource-spec of some kind and some key that selects that
version of the resource from the ones available.  A selector could be
a date, hash, version number, or anything else that can be generally
understood (intentially being vague given the wide variety of
resources that need to be handled).

It's important that version-specs be short since they are often
repeated millions of times.

Similarly, we'll also need durable resource-specs.  A resource
registration should include information adequate to access the current
version (today), with the understanding that the access method may
need to change in the future.  It should therefore have some amount of
accompanying description and documentation, although that needn't be
baked into the registration.

## Implementation

The registry as described above could be stored in a set of CSV files,
and/or in a database as simple tables.

* A resource table would associate a resource-spec with a resource
  description (TBD).
* A version table would associate a version-spec with a (resource-spec,
selector) pair.  The association is 1-1 - no two versions can have the
same combination of resource and selector.
* A node table would associate an OTT id with a (version-spec, export-id)
pair, similarly.

There are many other design options.  For example we could just use (resource-spec, selector) pairs for version-specs, making the node table four columns instead of three.  This could be seen as a simplification, but it would multiply the size of the registry files many times over.

#### Note

The version and node tables could obviously combined into a single
table, since they are both three-column tables with the same column
types (assuming version-specs are positive integers, and why not).
This has the advantage of simplifying the API and ensuring that OTT
ids and version ids never collide.

The resource table could also be combined with the other two by
choosing a special 'root' token to store in the parent-id column,
where the version-spec or resource-spec would go for the other two
types.

## Doesn't this mean you need copies of all versions of all resources (source taxonomies) on hand in order to use the registry?

We use new OTT ids to 'refer' to old "taxa" in NCBI taxonomy, but how does the association get made? Typically we're only looking at a new version of NCBI taxonomy.

We can analyze the correspondence between old and new taxonomy versions offline, propose alignments, and store it for use by clients.  Typically I expect the alignment to simply match up nodes that have the same id, after confirming that the ids haven't been repurposed - I don't think any of our resources do such a thing, but it should probably be checked.  So what we compute is exceptions to alignment by id.

So, we can take what we have in the registry, e.g. OTT #7338 = NCBI.2014-05-02 #2456 (old), and use stored information that NCBI.2014-05-02 #2456 (old) ~= NCBI.2016-04-12 #2456 (new), to obtain something we can use, which is OTT #7338 ~= NCBI.2016-04-12 #2456 (new).

I think the typical user would consult OTT directly, rather than look at the registry.

## Status

The idea is very similar to what smasher does now without a registry, but codified to enable reasoning.  It is much simpler to implement than it is to explain.

I have an initial list of resources and versions, with associations 
for all versions of OTT that got deployed (i.e. which version of NCBI, GBIF, etc. was used to make each version of OTT).  And I have all the versions.  From this I can create registrations for all OTT ids, even those that have been discontinued.

I have initial versions of the resource and version tables adequate for OTT's (smasher's) purposes.

The claim language needs to be designed and implemented, as a successor to [patch language version 3](https://github.com/OpenTreeOfLife/reference-taxonomy/blob/master/util/claim.py) ([slideshare](http://www.slideshare.net/jar375/rees-claimsievobio2014?qid=6c0c36dd-7f5d-468b-bf28-d1761dba6b8a&v=&b=&from_search=7)).
