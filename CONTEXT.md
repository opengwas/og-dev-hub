# OpenGWAS

The whole platform: its data systems, the services that serve them, and the
clients and sites that read them. This glossary holds only the terms that cross
repositories; each repository's `CONTEXT.md` holds its own.

## The platform

**OpenGWAS**:
The whole platform: every data system, service, client and site the
organisation builds.
_Avoid_: OpenGWASDB, when the whole platform is meant; "the platform" in
writing that will outlive the conversation.

**OpenGWASDB**:
The data layer of OpenGWAS: the engine that builds and validates GWAS Stores
and LD Stores and owns both formats, the Stores themselves, and their
registries. Not the services, clients or sites that read it.
_Avoid_: OpenGWASDB for the whole platform; OpenGWASDB for the GWAS side alone.

**Legacy OpenGWAS**:
The OpenGWAS service in production today, which ieugwasr and ieugwaspy call,
until OpenGWAS replaces it.
_Avoid_: bare "OpenGWAS" for the production service; "the old API".

**Dev Hub**:
The developers' view of OpenGWAS's built state: the GWAS Stores and LD Stores,
the architecture, and the decisions and terms that shape them. It collects all
of these from the repositories that own them and owns none. It shows no planned
state, which is the project board's, and no running state, which is the
operations dashboard's.
_Avoid_: project site, architecture site.

## Data

**GWAS Store**:
Short for OpenGWAS GWAS Store: a published, versioned body of harmonised GWAS
summary statistics, one `OGS-*` Store Release (defined in opengwasdb's
`CONTEXT.md`, where it is a bare "Store").
_Avoid_: bare "Store", OGS Store, Summary Store, in writing that crosses
repositories.

**LD Store**:
Short for OpenGWAS LD Store: the published LD of one Source Panel on one
Reference Assembly (defined in ogld's `CONTEXT.md` until ogld merges into
opengwasdb). Not a kind of GWAS Store:
the two share a word and nothing else.
_Avoid_: bare "Store" in writing that crosses repositories; LD panel; LD
Reference Panel, which is the engine's per-block resource for reference
completion.

**Store Archive**:
The single file that holds one public GWAS Store Release, LD Store, Genotype
Store or LD Reference Panel exactly as currently published, with a file stating
its identity, provenance and licences. There is at most one current Store
Archive per resource ([ADR 0006](docs/adr/0006-every-public-store-downloads-whole-through-a-signed-link.md)).
_Avoid_: store tarball, whole-store download, store bundle (a Release Bundle
is something else).

**CPRA**:
The variant key every GWAS Store and LD Store shares from format 0.4.0,
`chrom:pos:REF:ALT`: the variant's normalised VCF form on GRCh38, defined in
opengwasdb's `CONTEXT.md` (opengwasdb ADR 0108). REF is the base GRCh38 carries
there, read from the Byte Genome rather than taken from a source; indels are
trimmed and left-aligned; ALT is the Effect Allele every statistic is signed
for. Identity across repositories is the pair (Reference Assembly, CPRA), and
ogquery's `to_cpra` is its one owner. A variant's rsid is the one dbSNP gives
its CPRA (opengwasdb ADR 0110), so the CPRA, not the rsid, is the identifier.
_Avoid_: ALID, for a 0.4.0 key; variant id, SNP id, chrpos, in writing that
crosses repositories.

**ALID**:
The variant key of format 0.3 and earlier, `chr:pos:A1:A2` (Alphabetic Variant
ID, from pleiodb), with every effect signed against `A1`. A 0.4.0 reader still
reads those releases by it.
_Avoid_: ALID, for a CPRA.

## The three kinds of state

**Planned state**:
What is being built, and where each thread stands. Recorded only on the
OpenGWAS project board.

**Built state**:
The components each repository holds and how they depend on one another,
claimed by each repository and measured from its code.

**Running state**:
Whether each deployed service is up, and how loaded it is. Shown only by the
operations dashboard.
