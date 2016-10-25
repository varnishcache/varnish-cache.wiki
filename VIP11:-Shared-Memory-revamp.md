# Synopsis

Remodelling of Shared Memory

# Why?

To make it possible for VMODS til add counters and VSL records

# How?

VSC counters will get a unique numeric ID like SLT tags.

In both cases the name is no longer unique, since a newer version of a VMOD may redefine a counter or SLT tag.

Descriptions of the VSC counters and SLT tags, including the numeric-ID -> name translation is stored in a .JSON file next to the SHMLOG file.

The MGT process recreates this file for every worker process restart, and any vmods loaded append to this file.

When VMODs are loaded, they register their SLT and VSC requirements, with the JSON descriptions that goes with them.

VSL_tag_e becomes "struct VSL_tag { unsigned id };" to allow allocation of new ids for VMODS.

VSC + SLT described in .RST files (.vcc for VMOD) and python spits out C structs and JSON descriptions.