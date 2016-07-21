## Introduction to profiles

The goal of flow profiling is multi-label classification (based on a set of rules)
into predefined groups. These labels can be used for further flow processing.
The basic terminology includes profiles and channels. The _profiles_ represent
groups of defined data based on one or more channels, where each _channel_ 
represents a filter and a source of flow data. In this case, the source of flow
data should not be confused with an IPFIX exporter. When a flow satisfieds
a condition of any channel of a profile, then the flow will be assigned to
the profile.

For example, let us consider that you store all flows and beside you
want to store only flows related to email communications (POP3, IMAP, SMTP).
To do this, we can create a profile "emails" with channels "pop3", "imap" and
"smtp". When a flow with POP3 communication (port 110 or 995) is classified,
it will meet condition of the "pop3" channel and will be labeled as the flow
that belong to the profile "emails".

[[https://cdn.rawgit.com/CESNET/SecurityCloud/master/ipfixcol/examples/03_Profiles/Profiles_diagram.svg|alt=profiles]]

The profiles can be nested and create a tree hierarchy (as shown in Figure 1).
Each channel in a profile uses one or more channels as a flow source. Those
channels can only use data provided by channels of the *direct* parent of the profile. 
For example, the channel "http"
in the profile "office" can use only "net1", "net2" or "net3" channels.
The exception is the highest level i.e. "live" profile. This profile must be
always present and its channels collect all flow data intended for profiling.

## Supported plugins

For now, following plugins support profiling:

* **[lnfstore](https://github.com/CESNET/ipfixcol/tree/devel/plugins/storage/lnfstore)** - Convert and store IPFIX data into NfDump files.
For a startup configuration for IPFIXcol, see this [manual](IPFIXcol-and-distributed-environment#flow_profile), which can be also used in non-distributed environment.
* **[profilestats](https://github.com/CESNET/ipfixcol/tree/master/plugins/intermediate/profile_stats)** - Create and update RRD statistics per profile and channel.

## Configuration

This section describes parts of a configuration file for profiles. 
Example [configuration](../blob/master/ipfixcol/examples/02_Distributed_environment/subcollector_node/storage_with_profiles/profiles.xml) for an email subprofile can be found here..

Note: Profile names and channel names should match a format that corresponds to
the variables in the C language. The names matches regular expression 
`[a-zA-Z_][a-zA-Z0-9_]*`

### Profile (`<profile>`)
Each profile has a name attribute (i.e. `<name>`) for identification
among other profiles. The attribute must be unique only among a group of
profiles those belong to the common parent profile. In the definition of 
each profile **must** be exactly one definition of following elements:

* `<type>` - Profile type (_normal_ or _shadow_). _Normal_ profile stores all
data records and metadata. _Shadow_ profile stores only metadata.
* `<directory>` - _Absolute_ path to a directory.
All data records and metadata that belong to the profile will be stored here.
* `<channelList>` - List of one or more channels (see the section about channels)

Optionally, each profile can contain up to one definition of an element:

* `<subprofileList>` - List of subprofiles. The list can be empty.

### Channel (`<channel>`)

Each channel has a name attribute (i.e. `<name>`) for unique identification
among other channels within a profile. Each channel must have exactly one
definition of:

* `<sourceList>` - List of flow sources i.e. channels from a parent profile.
Each source must be specified in an element `<source>`. If the channel receives
data from all parent channels, the list of channels can replaces with only one
source: `<source>*</source>`. Channels in the "live" profile always have to
use this notation.

Each channel within any _shadow_ profile must receive from all channels from
a parent profile. It is due to the fact that for later evaluation of queries
over shadow profiles (for example by fdistdump or other tools) is information
about channels belonging to every flow already lost.

Optionally, each channel may contain one:

* `<filter>` - A flow filter expression. If the filter is not defined, the
expression is always evaluated as true.

In the expression you can use:

* IPFIX element from the **ipfix-elements.xml** or manualy as eXXidYY (where
XX is an Enterprise number and YY is an Element number)
* logical operator (`AND`, `OR`)
* comparison operator (`>`, `<`, `=`, `==`, `=>`, `<=`, `>=`, `=>`, `!=`)
* bracket `(`, `)`
* number (with optional suffix k, m, g, t)
* hexa number in format `0x...`
* IPv4/IPv6 address or prefix
* timestamp in format `%Y/%m/%d.%H:%M:%S`
* keywords `NOT` and `EXISTS` (test for a presence of an element in a flow record)

