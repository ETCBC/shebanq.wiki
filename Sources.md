Text
====

The Hebrew text shown in SHEBANQ is taken from: *Biblia Hebraica
Stuttgartensia*, edited by Karl Elliger and Wilhelm Rudolph, Fifth Revised
Edition, edited by Adrian Schenker, © 1977 and 1997 Deutsche Bibelgesellschaft,
Stuttgart.

SHEBANQ is based on this printed text, but the
[German Bible Society](https://www.die-bibel.de) offers also an
[online version of the BHS](https://www.academic-bible.com/en/online-bibles/biblia-hebraica-stuttgartensia-bhs/read-the-bible-text/).

Data
====

The [ETCBC](https://github.com/ETCBC) organisation on GitHub provides several
repositories related to its Hebrew Text Database, which contain the core
database plus extra, experimental data.

[BHSA](https://github.com/etcbc/bhsa)
-------------------------------------

This is the core database, a representation of the text of the Hebrew Bible with
linguistic annotations by the ETCBC. The database is in continuous development
since 40 years.

The data is provided in several versions and formats. In this repo we have the
following versions:

*   **2021** - 2021
*   **c** - identical to 2017 but with a few updates, started as a moving version, is now frozen
*   **2017** - 2017
*   **2016** - 2016 (not in SHEBANQ, also known as 4c)
*   **4b** - 2015
*   **4** - 2014
*   **3** - 2011

There is extensive [documentation](https://etcbc.github.io/bhsa).

[parallels](https://github.com/etcbc/parallels)
-----------------------------------------------

Parallel passage detection.

[valence](https://github.com/etcbc/valence)
-------------------------------------------

Verbal valence analysis.

[phono](https://github.com/etcbc/phono)
---------------------------------------

Phonetic transcription of Biblical Hebrew.

Tools
=====

[Text-Fabric](https://github.com/annotation/text-fabric)
-------------------------------------------------------

has been used to do the data preparation. It can also be used by researchers.

[Emdros](https://emdros.org)
----------------------------

is the engine that performs the MQL queries that you can run on SHEBANQ. Written
in C++, by Ulrik Sandborg-Petersen.

[pipeline](https://github.com/etcbc/pipeline)
---------------------------------------------

Tools to transfer the data from the innards of the ETCBC institute to GitHub
repositories and from there to SHEBANQ.

[SHEBANQ](https://github.com/etcbc/shebanq)
-------------------------------------------

This is the code that drives the SHEBANQ website. It is based on
[web2py](http://web2py.com), whose [code](https://github.com/web2py) is also on
GitHub.

License and Re-use
==================

The creators of the linguistic annotations that drive SHEBANQ, the
[ETCBC](http://etcbc.nl), want to facilitate optimal access to their data by
researchers. All operations that are needed for the scholarly process are
allowed. You are allowed to download the data and the code, build your own
workflows on top of the data and even to redistribute your versions of the data
and the code.

[![i](Images/i.creativecommons.org_l_by-nc_4.0_88x31.png)](http://creativecommons.org/licenses/by-nc/4.0/)
This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License](http://creativecommons.org/licenses/by-nc/4.0/).
That means:

*   You must give proper attribution to the data when you use it in new
    applications, by citing one or more of their persistent identifiers
    *   version 2017
        [10.5281/zenodo.1007624](https://doi.org/10.5281/zenodo.1007624)
    *   version 4b
        [10.17026/dans-z6y-skyh](http://dx.doi.org/10.17026%2Fdans-z6y-skyh)
    *   version 4
        [10.17026/dans-2z3-arxf](http://dx.doi.org/10.17026%2Fdans-2z3-arxf)
*   You may not use the data for commercial applications without consent; for any
    commercial use, please contact the
    [German Bible Society](mailto:zentrale@dbg.de).

The ETCBC prefers to stress the potential of using its data, rather than the
legal restrictions in doing so. It has published data, tools and documentation
online that enables teams of biblical scholars and developers to reproduce all
data processing that is needed for SHEBANQ.

The ETCBC welcomes contributions that improve and enrich the data displayed in
SHEBANQ. We are also open to implement mutual deep linking with other biblical
data sources.

Have a look at our [API](https://shebanq.ancient-data.org/restapi)

[SHEBANQ Team](Team)
====================

Admin contact: <mailto:shebanq@ancient-data.org>.

Project
=======

SHEBANQ is a search engine for the Hebrew Bible, powered by the
[BHSA](https://github.com/etcbc/bhsa) linguistic database, formerly known as
ETCBC or WIVU. The data is archived for *open access*, and the program code is
*open source*.

SHEBANQ started as a project with the same name, funded by
[CLARIN-NL](http://www.clarin.nl), the Dutch section of the European Common
Language Resources Infrastructure project [CLARIN](http://clarin.eu).

It was carried out from mid 2013 to mid 2014 by the Eep Talstra Centre for Bible
and Computer [ETCBC](http://etcbc.nl) and Data Archiving and Networked Services
[DANS](http://www.dans.knaw.nl/en/front-page?set_language=en), an institute of
the Royal Netherlands Academy of Arts and Sciences
[KNAW](https://www.knaw.nl/en?set_language=en) and the Netherlands Organization
for Scientific Research [NWO](http://www.nwo.nl/en).

DANS and the ETCBC, partnered with the German Bible Society
[DBG](https://www.dbg.de/en) and the Netherlands Bible Society,
[NBG](https://www.bijbelgenootschap.nl) contribute to the sustained availability
of the texts and data in SHEBANQ.

References
==========

*   [Martin Buber and Palestina](https://www.tikkun.org/the-ploughshare-without-fear-remembering-martin-buber-1878-1965/)
*   [Coding the Hebrew Bible](https://doi.org/10.1163/24523666-01000011)
*   The Hebrew Bible as Data: Laboratory - Sharing - Experiences. Positioning of
    SHEBANQ, history, ideas and more references.
    [Chapter 18](https://doi.org/10.5334/bbi.18)
    in
    [CLARIN in the Low Countries](https://doi.org/10.5334/bbi).
    Pre-published on
    [Arxiv](http://arxiv.org/abs/1501.01866)
*   [ETCBC references](https://etcbc.github.io/bhsa/references)
