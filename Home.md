# Welcome to the GATB-Core wiki

You can use the GATB-Core library to develop new NGS data analysis softwares.

GATB-Core natively provides the following high-performance and memory-efficient operations

**Reads handling:**	

* FASTA/FASTQ parsing and writing (plain text and gzipped files are supported)
* Parallel iteration of sequences

**K-mer:**

* K-mer counting
* Minimizer computation of k-mers, partitioning of datasets by minimizers
* Bloom data structure of k-mers
* Hash table of k-mers
* Minimal perfect hash function of k-mers
* Arbitrarily large k-mers representations

**de Bruijn graph:**	

* graph construction
* graph traversal operations (contigs, unitigs)
* graph simplifications for assembly (tip removal, bulge removal)

**Other optimized data structures**	

In addition to the _de Bruijn_ graph data structure, GATB-Core provides several other ones that can be of interest for general purpose developments. These are:
* [Open-Addressing Hash Table](https://github.com/GATB/gatb-core/blob/master/gatb-core/src/gatb/tools/collections/impl/OAHash.hpp)
* [Linked-List Hash Table](https://github.com/GATB/gatb-core/blob/master/gatb-core/src/gatb/tools/collections/impl/Hash16.hpp)
* [Bloom Filters](https://github.com/GATB/gatb-core/blob/master/gatb-core/src/gatb/tools/collections/impl/Bloom.hpp). There are several flavors: basic, cache-optimized, optimized for k-mer neighbors; accessible through [BloomFactory](http://gatb-core.gforge.inria.fr/doc/api/classgatb_1_1core_1_1tools_1_1collections_1_1impl_1_1BloomFactory.html).
* [Minimal Perfect Hash Function (BBHash)](https://github.com/GATB/gatb-core/blob/master/gatb-core/src/gatb/tools/collections/impl/MapMPHF.hpp)
## Audience

The GATB-CORE library is intended to be used by developers having skills in c++ programming.

We also provide a Python 3 wrapper to GATB-Core c++ APIs: [pyGATB](https://github.com/GATB/pyGATB/wiki).

## Documentation

Start your discovery of the library with:
* [GATB-Core Tutorial](https://github.com/GATB/gatb-core/wiki/GATB-Core-Online-Tutorial)
* [GATB-Core API documentation](https://github.com/GATB/gatb-core/wiki/GATB-Core-API-and-documentation)

## Contact GATB-Core Devel Team

In addition, feel free to [contact](https://github.com/GATB/gatb-core/issues) the _GATB-Core devel team_ if you have any questions regarding the use of the library.

