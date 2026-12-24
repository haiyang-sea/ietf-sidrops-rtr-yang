---
title: "A YANG Data Model for Resource Public Key Infrastructure (RPKI) to Router Protocol"
abbrev: "YANG Data Model for RTR"
category: std

docname: draft-ietf-sidrops-rtr-yang-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: "SIDR Operations"
keyword:
 - YANG
 - RPKI
 - RTR

author:
 -
    fullname: Yisong Liu
    organization: China Mobile
    street: 32 Xuanwumen West Street
    region: Xicheng District
    code: 100053
    city: Beijing
    country: China
    email: liuyisong@chinamobile.com
 -
    fullname: Changwang Lin
    organization: New H3C Technologies
    street: 8 Yongjia North Road
    region: Haidian District
    code: 100094
    city: Beijing
    country: China
    email: linchangwang.04414@h3c.com
 -
    fullname: Jishnu Roy
    organization: HPE
    street: 192, Whitefield Road
    region: B Narayanapura, Mahadevapura
    city: Bengaluru, Karnataka
    code: 560048
    country: India
    email: jishnu.roy@hpe.com
 -
    fullname: Haibo Wang
    organization: Huawei Technologies
    country: China
    email: rainsword.wang@huawei.com
 -
    fullname: Jeffrey Haas
    organization: HPE
    street: 1133 Innovation Way
    region: Sunnyvale, CA 94089
    country: United States of America
    email: jeffrey.haas@hpe.com
 -
    fullname: Hongwei Liu
    organization: ZTE Corporation
    country: China
    email: liu.hongwei3@zte.com.cn
 -
    fullname: Di Ma
    organization: ZDNS
    street: Floor 21, Block B, Greenland Center
    city: Chaoyang Beijing, 100102
    country: China
    email: madi@zdns.cn

contributor:
 -
    fullname: Mengxiao Chen
    organization: H3C
    country: China
    email: chen.mengxiao@h3c.com
 -
    fullname: Santosh Kolenchery
    organization: HPE
    email: santosh.kolenchery@hpe.com
 -
    fullname: Haiyang Zhang
    organization: H3C
    country: China
    email: zhang.haiyanga@h3c.com

normative:
  I-D.ietf-sidrops-8210bis:
    title: "The Resource Public Key Infrastructure (RPKI) to Router Protocol, Version 2"
    target: https://datatracker.ietf.org/doc/html/draft-ietf-sidrops-8210bis-31
    author:
      - ins: R. Bush
        name: "Randy Bush"
        org: Arrcus, DRL, & IIJ Research
      - ins: R. Austein
        name: "Rob Austein"
        org: Dragon Research Labs
      - ins: T. Harrison
        name: "Tom Harrison"
        org: APNIC
    date: November 2026
    seriesinfo:
      Internet-Draft: draft-ietf-sidrops-8210bis-31
  I-D.ietf-sidrops-rpki-ccr:
    title: "A Profile for Resource Public Key Infrastructure (RPKI) Canonical Cache Representation (CCR)"
    target: https://datatracker.ietf.org/doc/html/draft-ietf-sidrops-rpki-ccr-11
    author:
      - ins: J. Snijders
        name: "Job Snijders"
        org: BSD Software Development
      - ins: B. Bakker
        name: "Bart Bakker"
        org: RIPE NCC
      - ins: T. Bruijnzeels
        name: "Tim Bruijnzeels"
        org: RIPE NCC
      - ins: T. Buehler
        name: "Theo Buehler"
        org: OpenBSD
    date: July 2026
    seriesinfo:
      Internet-Draft: draft-ietf-sidrops-rpki-ccr-11
  IANA_CH_URL:
    title: "iana-crypt-hash YANG Module"
    target: https://www.iana.org/assignments/iana-crypt-hash
    author:
      org: IANA
    date: 2022
  RFC2119:
  RFC3688:
  RFC6020:
  RFC6487:
  RFC6810:
  RFC7950:
  RFC8174:
  RFC8177:
  RFC8210:
  RFC8294:
  RFC8341:
  RFC8343:
  RFC8349:
  RFC8608:
  RFC9644:
  RFC9911:
    title: "Common YANG Data Types"
    target: https://www.rfc-editor.org/info/rfc9911
    author:
      - ins: J. Schoenwaelder
        name: "Juergen Schoenwaelder"
        role: "editor"
    date: December 2025
    seriesinfo:
      RFC: 9911
      DOI: 10.17487/RFC9911
  IANA-RPKI-ERROR:
    title: "RPKI-RTR Error Type Registry"
    target: https://www.iana.org/assignments/rpki#rpki-rtr-error
    author:
      org: IANA
    date: 2026
  IANA-RPKI-PDU:
    title: "RPKI-RTR PDU Type Registry"
    target: https://www.iana.org/assignments/rpki#rpki-rtr-pdu
    author:
      org: IANA
    date: 2026
informative:
  IANA-YANG-PARAMETERS:
    title: "YANG Parameters Registry Group"
    target: https://www.iana.org/assignments/yang-parameters
    author:
      org: IANA
    date: 2026
  RFC3849:
  RFC4252:
  RFC4253:
  RFC5398:
  RFC5737:
  RFC6151:
  RFC6241:
  RFC6952:
  RFC7942:
  RFC8040:
  RFC8340:
  RFC8792:
  RFC9000:
  RFC9846:
  RFC9907:

--- abstract

This document specifies a YANG data model for managing Resource Public Key Infrastructure (RPKI) to Router (RTR) protocol.

--- middle

# Introduction
{: #introduction}

{{RFC6810}} and {{RFC8210}} describe a protocol to deliver Resource Public Key Infrastructure (RPKI) prefix origin data and router keys from a trusted cache server to a router, referred to as the RPKI-to-Router (RTR) protocol.

{{I-D.ietf-sidrops-8210bis}} describes version 2 of the RTR protocol, which adds a new Autonomous System Provider Authorization (ASPA) PDU type.

This document defines a YANG version 1.1 {{RFC7950}} data model for managing the RTR protocol ({{RFC6810}}, {{RFC8210}}, and {{I-D.ietf-sidrops-8210bis}}).

# Terminology and Notation Conventions
{: #terminology-and-notation-conventions}

## Requirements Notation
{: #requirements-notation}

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 {{RFC2119}} {{RFC8174}} when, and only when, they appear in all capitals, as shown here.

## Terminology
{: #terminology}

The following terms are defined in {{RFC7950}} and are not redefined here:

- augment
- data model
- data node
- feature
- module
- namespace

## Tree Diagrams
{: #tree-diagrams}

Tree diagrams used in this document follow the notation defined in {{RFC8340}}.

# Data Model Overview
{: #data-model-overview}

This document defines two IETF YANG modules: "ietf-rpki-rtr" ({{rpki-to-router-yang-module}}) and "ietf-rpki-table" ({{rpki-table-yang-module}}). The document also creates two IANA-maintained YANG modules: "iana-rpki-pdu" ({{iana-pdu-type-module}}) and "iana-rpki-error" ({{iana-error-type-module}}).

The "ietf-rpki-rtr" and "ietf-rpki-table" YANG modules augment the core routing YANG module "ietf-routing" defined in {{RFC8349}}. Detailed descriptions of the augmentations are provided in Sections {{<overall-structure}} and {{<overall-structure-1}}, respectively.

The "ietf-rpki-rtr" YANG module provides the methods for managing the RTR protocol. It includes:

- Connectivity parameters such as RPKI cache server IP address and destination port number.
- Session parameters such as refresh interval, retry interval, expire interval, and hold interval.
- Session status and statistics such as session ID, serial number, and number of received and transmitted messages.

The "ietf-rpki-table" YANG module provides the methods for managing records of the RTR protocol and the corresponding state hash, which is a hash value used in the Canonical Cache Representation (CCR) content {{I-D.ietf-sidrops-rpki-ccr}}. It includes:

- Validated ROA Payload (VRP) records,
- Router Key records,
- ASPA records, and
- CCR state hash, which is optional and is used to verify the integrity and consistency of RPKI data originating from the RPKI cache.

The IANA-maintained "iana-rpki-pdu" YANG module exposes the IANA "rpki-rtr-pdu" registry ({{IANA-RPKI-PDU}}) as the enumeration type "rpki-pdu-type". It is imported by "ietf-rpki-rtr", which uses "rpki-pdu-type" as the key of the "pdu-counter" list inside the "pdu-counters" container.

The IANA-maintained "iana-rpki-error" YANG module exposes the IANA "rpki-rtr-error" registry ({{IANA-RPKI-ERROR}}) as the enumeration type "rpki-error-type". It is imported by "ietf-rpki-rtr", which uses "rpki-error-type" as the key of the "error-pdu-counter" list inside the "error-pdu-counters" container.

The "ietf-rpki-rtr" module defines the following YANG features ({{Section 5.6.2 of RFC7950}}) to make portions of the data model conditional: the 'router-key' feature indicates support for Router Key records and the 'aspa' feature indicates support for ASPA records. The "ietf-rpki-table" module imports these features to make its record tables conditional. Support for Validated ROA Payload (VRP) records is mandatory and is not conditioned by a feature; the corresponding VRP data nodes are therefore always present.

# RPKI-to-Router (RTR) YANG Module
{: #rpki-to-router-yang-module}

## Tree View
{: #tree-view}

The full tree of the "ietf-rpki-rtr" YANG module is provided in {{rtr-full-tree}}. The following subsections provide the subtree structures.

### Overall Structure
{: #overall-structure}

The overall tree structure of the "ietf-rpki-rtr" YANG module is shown in {{fig-rtr-overall-tree}}.

The "ietf-rpki-rtr" YANG module augments the core routing YANG module "ietf-routing" specified in {{RFC8349}} for managing RTR protocol sessions. Specifically, this YANG module augments "/rt:routing/rt:control-plane-protocols/rt:control-plane-protocol".

~~~ ascii-art
module: ietf-rpki-rtr
  augment /rt:routing/rt:control-plane-protocols
            /rt:control-plane-protocol:
    +--rw rpki-rtr
       +--rw sessions
          +--rw session* [server-key]
             ...
             +--rw authentication
             |  ...
             +--rw vrp-limit
             |  ...
             +--rw aspa-limit {aspa}?
             |  ...
             +--ro statistics
             |  ...
             +--ro connection-data
             |  ...
             +--rw protocol-data
             |  ...
             +--ro pdu-counters
             |  ...
             +--ro error-pdu-counters
                ...
~~~
{: #fig-rtr-overall-tree title="Overall RPKI-to-Router (RTR) Tree Structure"}

The "ietf-rpki-rtr" YANG module has a root container 'rpki-rtr', which has a subcontainer 'sessions'. The container 'sessions' contains a list 'session', where each entry represents a session configuration and state to a specific RPKI cache server.

### RTR Session Structure
{: #rtr-session-configuration}

The RTR session structure for the list 'session' is shown in {{fig-rtr-sess-conf-tree}}.

~~~ ascii-art
module: ietf-rpki-rtr
  augment /rt:routing/rt:control-plane-protocols
            /rt:control-plane-protocol:
    +--rw rpki-rtr
       +--rw sessions
          +--rw session* [server-key]
             +--rw server-key               leafref
             +--rw server-address           inet:ip-address
             +--rw server-port?             inet:port-number
             +--rw local-address?           union
             +--rw local-port?              inet:port-number
             +--rw enabled?                 boolean
             +--rw preference?              uint32
             +--rw server-description?      string
             +--rw reconnect-interval?      uint32
             +--rw enable-authentication?   boolean
             ...
~~~
{: #fig-rtr-sess-conf-tree title="RTR Session Configuration Subtree Structure"}

The data nodes for the list 'session' are described as follows:

'server-key':
: Indicates the key used to identify an RTR session in the
  list. By default, this references the server IP address.

'server-address':
: Indicates the IP address of the RPKI cache server.

'server-port':
: Indicates the port number that the server listens on.

'local-address':
: Indicates the source IP address used when initiating an RTR session connection locally.

'local-port':
: Indicates the source port number used when initiating an RTR session connection locally.

'enabled':
: Indicates whether the RTR session is administratively enabled.

'preference':
: Indicates the priority for connecting to the RPKI cache server.

'server-description':
: Indicates the description information for the RTR session.

'reconnect-interval':
: Indicates the time interval, in minutes, that the implementation waits
  before attempting to reconnect after a session disconnection.

'enable-authentication':
: Indicates whether connection authentication is administratively enabled for the RTR session.

'authentication':
: Indicates the connection authentication parameters for the RTR session, as shown in {{fig-rtr-sess-auth-tree}}.

~~~ ascii-art
module: ietf-rpki-rtr
  augment /rt:routing/rt:control-plane-protocols
            /rt:control-plane-protocol:
    +--rw rpki-rtr
       +--rw sessions
          +--rw session* [server-key]
             ...
             +--rw authentication
             |  +--rw (option)?
             |     +--:(md5)
             |     |  +--rw md5-password?   ianach:crypt-hash
             |     +--:(ssh)
             |     |  +--rw client-identity
             |     |  |  +--rw username?  string
             |     |  |  +--rw public-key!
             |     |  |                   {client-ident-publickey}?
             |     |  |  +--rw password!
             |     |  |                   {client-ident-password}?
             |     |  |  +--rw hostbased!
             |     |  |                   {client-ident-hostbased}?
             |     |  |  +--rw none?      empty {client-ident-none}?
             |     |  |  +--rw certificate!
             |     |  |                   {sshcmn:ssh-x509-certs}?
             |     |  +--rw server-authentication
             |     |  |  +--rw ssh-host-keys!
             |     |  |  +--rw ca-certs!  {sshcmn:ssh-x509-certs}?
             |     |  |  +--rw ee-certs!  {sshcmn:ssh-x509-certs}?
             |     |  +--rw transport-params
             |     |  |                 {sshcmn:transport-params}?
             |     |  +--rw keepalives!   {ssh-client-keepalives}?
             |     |     +--rw max-wait?       uint16
             |     |     +--rw max-attempts?   uint8
             |     +--:(tcp-ao-keychain)
             |        +--rw keychain-name?  key-chain:key-chain-ref
             +--rw vrp-limit
             |  ...
             +--rw aspa-limit {aspa}?
             |  ...
~~~
{: #fig-rtr-sess-auth-tree title="RTR Session Authentication Subtree Structure"}

'vrp-limit' ({{fig-rtr-sess-record-limit-tree}}):
: Indicates the limit on the number of VRP records received from the RTR session.

'aspa-limit' ({{fig-rtr-sess-record-limit-tree}}):
: Indicates the limit on the number of ASPA records received from the RTR session.

~~~ ascii-art
module: ietf-rpki-rtr
  augment /rt:routing/rt:control-plane-protocols
            /rt:control-plane-protocol:
    +--rw rpki-rtr
       +--rw sessions
          +--rw session* [server-key]
             ...
             +--rw authentication
             |  ...
             +--rw vrp-limit
             |  +--rw max-number?              uint64
             |  +--rw threshold-percentage?    rt-types:percentage
             |  +--rw over-threshold-action?   identityref
             +--rw aspa-limit {aspa}?
             |  +--rw max-number?              uint64
             |  +--rw threshold-percentage?    rt-types:percentage
             |  +--rw over-threshold-action?   identityref
~~~
{: #fig-rtr-sess-record-limit-tree title="RTR Session Received Record Limit Subtree Structure"}

As depicted in {{fig-rtr-sess-record-limit-tree}}, 'vrp-limit' and 'aspa-limit' have the same structure, both having a maximum number of records allowed to be received from an RTR session ('max-number'), threshold percentage for record maximum number ('threshold-percentage'), and a handling strategy when exceeding the record threshold ('over-threshold-action'). Examples of 'over-threshold-action' values include 'alert-only' (generates alerts without discarding records), 'discard' (discards excess records), 'reconnect' (disconnects and reconnects after the reconnection timer), and 'idle-forever' (disconnects permanently).

'protocol-data':
: Indicates the protocol parameters of the RTR session. The related data nodes include the preferred protocol version ('preferred-protocol-version') and the intervals for refresh ('refresh-interval'), retry ('retry-interval'), expire ('expire-interval'), and hold ('hold-interval') timers, all in seconds, as shown in {{fig-rtr-sess-proto-data-conf-tree}}.

~~~ ascii-art
module: ietf-rpki-rtr
  augment /rt:routing/rt:control-plane-protocols
            /rt:control-plane-protocol:
    +--rw rpki-rtr
       +--rw sessions
          +--rw session* [server-key]
             ...
             +--rw protocol-data
             |  +--rw preferred-protocol-version?   uint8
             |  +--rw refresh-interval?             uint32
             |  +--rw retry-interval?               uint32
             |  +--rw expire-interval?              uint32
             |  +--rw hold-interval?                uint32
             |  ...
             ...
~~~
{: #fig-rtr-sess-proto-data-conf-tree title="RTR Session Protocol Data Configuration Subtree Structure"}

### RTR Session State
{: #rtr-session-state}

The RTR session state structure for the list 'session' is shown in {{fig-rtr-sess-state-tree}}.

~~~ ascii-art
module: ietf-rpki-rtr
  augment /rt:routing/rt:control-plane-protocols
            /rt:control-plane-protocol:
    +--rw rpki-rtr
       +--rw sessions
          +--rw session* [server-key]
             +--ro session-state?           enumeration
             +--ro statistics
             |  ...
             +--ro connection-data
             |  ...
             +--rw protocol-data
             |  ...
             +--ro pdu-counters
             |  ...
             +--ro error-pdu-counters
                ...
~~~
{: #fig-rtr-sess-state-tree title="RTR Session State Subtree Structure"}

The state data nodes for the list 'session' are described as follows:

'session-state':
: Indicates the connection status of the RTR session.

'statistics':
: Indicates the statistics of RPKI records or messages received from the server of the RTR session, as shown in {{fig-rtr-sess-statistic-tree}}.

~~~ ascii-art
module: ietf-rpki-rtr
  augment /rt:routing/rt:control-plane-protocols
            /rt:control-plane-protocol:
    +--rw rpki-rtr
       +--rw sessions
          +--rw session* [server-key]
             ...
             +--ro statistics
             |  +--ro total-vrp-records?  yang:zero-based-counter64
             |  +--ro ipv4-vrp-records?   yang:zero-based-counter64
             |  +--ro ipv6-vrp-records?   yang:zero-based-counter64
             |  +--ro router-key-records? yang:zero-based-counter64
             |  |                         {router-key}?
             |  +--ro aspa-records?       yang:zero-based-counter64
             |  |                         {aspa}?
             |  +--ro in-total-messages?  yang:zero-based-counter64
             |  +--ro out-total-messages? yang:zero-based-counter64
             |  +--ro discontinuity-time? yang:date-and-time
             +--ro connection-data
             |  ...
             +--rw protocol-data
             |  ...
             +--ro pdu-counters
             |  ...
             +--ro error-pdu-counters
                ...
~~~
{: #fig-rtr-sess-statistic-tree title="RTR Session Statistics Subtree Structure"}

'connection-data':
: Indicates the state information relating to the session connection with the RPKI cache server, as shown in {{fig-rtr-sess-conn-data-tree}}.

~~~ ascii-art
module: ietf-rpki-rtr
  augment /rt:routing/rt:control-plane-protocols
            /rt:control-plane-protocol:
    +--rw rpki-rtr
       +--rw sessions
          +--rw session* [server-key]
             ...
             +--ro statistics
             |  ...
             +--ro connection-data
             |  +--ro flaps?                       uint32
             |  +--ro last-session-up-down?        yang:date-and-time
             |  +--ro last-update-sync?            yang:date-and-time
             |  +--ro last-full-sync?              yang:date-and-time
             |  +--ro last-serial-query?           yang:date-and-time
             |  +--ro last-reset-query?            yang:date-and-time
             |  +--ro last-eod-received?           yang:date-and-time
             |  +--ro last-config-change?          yang:date-and-time
             |  +--ro last-error?                  yang:date-and-time
             |  +--ro last-connection-error?       yang:date-and-time
             |  +--ro last-connection?             yang:date-and-time
             |  +--ro error-reason?                string
             +--rw protocol-data
             |  ...
             +--ro pdu-counters
             |  ...
             +--ro error-pdu-counters
                ...
~~~
{: #fig-rtr-sess-conn-data-tree title="RTR Session Connection Data Subtree Structure"}

'protocol-data':
: Indicates the protocol parameters of the RTR session.
: The state parameters include the negotiated protocol version ('protocol-version'), the scheduled time points for refresh ('refresh-time'), response ('response-time'), record lifetime ('record-lifetime'), and hold ('hold-time'), as well as the session identifier ('session-id') and serial numbers ('serial-full' and 'serial-incremental'), as shown in {{fig-rtr-sess-proto-data-tree}}.

~~~ ascii-art
module: ietf-rpki-rtr
  augment /rt:routing/rt:control-plane-protocols
            /rt:control-plane-protocol:
    +--rw rpki-rtr
       +--rw sessions
          +--rw session* [server-key]
             ...
             +--ro statistics
             |  ...
             +--ro connection-data
             |  ...
             +--rw protocol-data
             |  ...
             |  +--ro protocol-version?   uint8
             |  +--ro refresh-time?       yang:date-and-time
             |  +--ro response-time?      yang:date-and-time
             |  +--ro record-lifetime?    yang:date-and-time
             |  +--ro hold-time?          yang:date-and-time
             |  +--ro session-id?         uint16
             |  +--ro serial-full?        uint32
             |  +--ro serial-incremental? uint32
             +--ro pdu-counters
             |  ...
             +--ro error-pdu-counters
                ...
~~~
{: #fig-rtr-sess-proto-data-tree title="RTR Session Protocol Data State Subtree Structure"}

'pdu-counters':
: Reports the send and receive statistics of various types of RTR PDUs, as shown in {{fig-rtr-sess-pdu-cnt-tree}}.

~~~ ascii-art
module: ietf-rpki-rtr
  augment /rt:routing/rt:control-plane-protocols
            /rt:control-plane-protocol:
    +--rw rpki-rtr
       +--rw sessions
          +--rw session* [server-key]
             ...
             +--ro statistics
             |  ...
             +--ro connection-data
             |  ...
             +--rw protocol-data
             |  ...
             +--ro pdu-counters
             |  +--ro pdu-counter* [pdu]
             |  |  +--ro pdu        rpki-pdu:rpki-pdu-type
             |  |  +--ro counter?   yang:zero-based-counter64
             |  +--ro discontinuity-time? yang:date-and-time
             +--ro error-pdu-counters
                ...
~~~
{: #fig-rtr-sess-pdu-cnt-tree title="RTR Session PDU Counters Subtree Structure"}

'error-pdu-counters':
: Reports counters of Error Report PDUs exchanged with the RPKI cache server, by error type, as shown in {{fig-rtr-sess-err-pdu-cnt-tree}}.

~~~ ascii-art
module: ietf-rpki-rtr
  augment /rt:routing/rt:control-plane-protocols
            /rt:control-plane-protocol:
    +--rw rpki-rtr
       +--rw sessions
          +--rw session* [server-key]
             ...
             +--ro statistics
             |  ...
             +--ro connection-data
             |  ...
             +--rw protocol-data
             |  ...
             +--ro pdu-counters
             |  ...
             +--ro error-pdu-counters
                +--ro error-pdu-counter* [error]
                |  +--ro error      rpki-error:rpki-error-type
                |  +--ro counter?   yang:zero-based-counter64
                +--ro discontinuity-time?   yang:date-and-time
~~~
{: #fig-rtr-sess-err-pdu-cnt-tree title="RTR Session Error PDU Counters Subtree Structure"}

## YANG Module
{: #yang-module}

This YANG module has normative references to {{RFC6810}}, {{RFC8177}}, {{RFC8210}}, {{RFC8294}}, {{RFC8343}}, {{RFC8349}}, {{RFC9644}}, {{RFC9911}}, {{I-D.ietf-sidrops-8210bis}}, {{I-D.ietf-sidrops-rpki-ccr}}, {{IANA_CH_URL}}, {{IANA-RPKI-ERROR}}, and {{IANA-RPKI-PDU}}.

> Note to the RFC Editor: "RFC XXXX" in this YANG module must be replaced by the publication version of this document, "RFC ZZZZ" must be replaced by the RFC number assigned to {{I-D.ietf-sidrops-8210bis}}, and "RFC YYYY" with the RFC number assigned to {{I-D.ietf-sidrops-rpki-ccr}}. This note is to be removed in the final version of the document.

~~~ yang
module ietf-rpki-rtr {
  yang-version 1.1;
  namespace "urn:ietf:params:xml:ns:yang:ietf-rpki-rtr";
  prefix rpki-rtr;

  import ietf-yang-types {
    prefix yang;
    reference
      "RFC 9911: Common YANG Data Types, Section 3";
  }
  import ietf-inet-types {
    prefix inet;
    reference
      "RFC 9911: Common YANG Data Types, Section 4";
  }
  import ietf-routing {
    prefix rt;
    reference
      "RFC 8349: A YANG Data Model for Routing Management
                 (NMDA Version)";
  }
  import ietf-routing-types {
    prefix rt-types;
    reference
      "RFC 8294: Common YANG Data Types for the Routing Area";
  }
  import iana-crypt-hash {
    prefix ianach;
    reference
      "https://www.iana.org/assignments/iana-crypt-hash";
  }
  import ietf-ssh-client {
    prefix sshc;
    reference
      "RFC 9644: YANG Groupings for SSH Clients and SSH Servers";
  }
  import ietf-interfaces {
    prefix if;
    reference
      "RFC 8343: A YANG Data Model for Interface Management";
  }
  import ietf-key-chain {
    prefix key-chain;
    reference
      "RFC 8177: YANG Data Model for Key Chains";
  }
  import iana-rpki-pdu {
    prefix rpki-pdu;
    reference
      "https://www.iana.org/assignments/iana-rpki-pdu";
  }
  import iana-rpki-error {
    prefix rpki-error;
    reference
      "https://www.iana.org/assignments/iana-rpki-error";
  }

  organization
    "IETF Secure Inter-Domain Routing Operations (SIDROPS)
     Working Group";
  contact
    "WG Web:   https://datatracker.ietf.org/wg/sidrops
     WG List:  SIDROPS <mailto:sidrops@ietf.org>

     Editor:   Yisong Liu
               <mailto:liuyisong@chinamobile.com>
     Editor:   Changwang Lin
               <mailto:linchangwang.04414@h3c.com>
     Editor:   Haibo Wang
               <mailto:rainsword.wang@huawei.com>
     Editor:   Jishnu Roy
               <mailto:jishnu.roy@hpe.com>
     Editor:   Jeffrey Haas
               <mailto:jeffrey.haas@hpe.com>
     Editor:   Hongwei Liu
               <mailto:liu.hongwei3@zte.com.cn>
     Editor:   Di Ma
               <mailto:madi@zdns.cn>";
  description
    "This module describes a YANG module for the Resource Public
     Key Infrastructure (RPKI) to Router (RTR) protocol management.

     The key words 'MUST', 'MUST NOT', 'REQUIRED', 'SHALL', 'SHALL
     NOT', 'SHOULD', 'SHOULD NOT', 'RECOMMENDED', 'NOT RECOMMENDED',
     'MAY', and 'OPTIONAL' in this document are to be interpreted as
     described in BCP 14 (RFC 2119) (RFC 8174) when, and only when,
     they appear in all capitals, as shown here.

     Copyright (c) 2026 IETF Trust and the persons identified as
     authors of the code. All rights reserved.

     Redistribution and use in source and binary forms, with or
     without modification, is permitted pursuant to, and subject to
     the license terms contained in, the Revised BSD License set
     forth in Section 4.c of the IETF Trust's Legal Provisions
     Relating to IETF Documents
     (https://trustee.ietf.org/license-info).

     All revisions of IETF and IANA published modules can be found
     at the YANG Parameters registry group
     (https://www.iana.org/assignments/yang-parameters).

     This version of this YANG module is part of RFC XXXX; see the
     RFC itself for full legal notices.";

  revision 2026-11-25 {
    description
      "Initial revision.";
    reference
      "RFC XXXX: A YANG Data Model for Resource Public Key
                 Infrastructure (RPKI) to Router Protocol";
  }

  feature router-key {
    description
      "The implementation supports Router Key records received
       from the RPKI cache server.";
    reference
      "RFC 8210: The Resource Public Key Infrastructure
                 (RPKI) to Router Protocol, Version 1";
  }

  feature aspa {
    description
      "The implementation supports Autonomous System Provider
       Authorization (ASPA) records received from the
       RPKI cache server.";
    reference
      "RFC ZZZZ: The Resource Public Key Infrastructure
                 (RPKI) to Router Protocol, Version 2";
  }

  feature ccr {
    description
      "The implementation supports Canonical Cache Representation
       (CCR) state hashing for records received from the RPKI
       cache server.";
    reference
      "RFC YYYY: A Profile for Resource Public Key Infrastructure
                 (RPKI) Canonical Cache Representation (CCR)";
  }

  identity rpki-rtr {
    base rt:routing-protocol;
    description
      "RTR protocol.";
  }

  identity over-threshold-action {
    description
      "Base identity for the action to be taken when the number of
       received records of the corresponding type exceeds the
       threshold defined by 'max-number' and
       'threshold-percentage'.";
  }

  identity alert-only {
    base over-threshold-action;
    description
      "Generates alert messages when the threshold is exceeded,
       without discarding records or resetting the session.

       The specific mechanism used to generate and deliver the
       alert (e.g., a log entry, a syslog message, a NETCONF or
       RESTCONF notification, or any other alarm or reporting
       mechanism supported by the implementation) is a matter
       for each implementation.";
  }

  identity discard {
    base over-threshold-action;
    description
      "Discards the excess records.";
  }

  identity reconnect {
    base over-threshold-action;
    description
      "Disconnects from the RPKI cache server and tries to
       reconnect after the reconnection timer expires.";
  }

  identity idle-forever {
    base over-threshold-action;
    description
      "Disconnects from the RPKI cache server forever.";
  }

  grouping records-limit {
    description
      "Limit of records that can be received from an RPKI
       cache server.";
    leaf max-number {
      type uint64;
      description
        "Indicates the maximum number of records that can be
         received from the RPKI cache server.";
    }
    leaf threshold-percentage {
      type rt-types:percentage;
      units "percent";
      description
        "Specifies the threshold percentage for record maximum
         number.

         When the number of records of the corresponding type
         received from the RPKI cache server reaches this
         percentage of 'max-number', the action configured in
         'over-threshold-action' is applied.

         If this leaf is not configured, the record count
         threshold is not applied and only 'max-number' is
         enforced.";
    }
    leaf over-threshold-action {
      type identityref {
        base over-threshold-action;
      }
      description
        "The action to be taken when the record count for the
         corresponding record type exceeds the threshold derived
         from 'max-number' and 'threshold-percentage'.

         When set to 'alert-only', the implementation generates
         an alert as described for that identity. How the alert
         is generated and delivered is implementation-specific
         and outside the scope of this module.

         New actions can be added by deriving new identities
         from the base 'over-threshold-action' identity without
         modifying this module.";
    }
  }

  augment "/rt:routing/rt:control-plane-protocols/"
        + "rt:control-plane-protocol" {
    when "derived-from-or-self(rt:type, 'rpki-rtr:rpki-rtr')" {
      description
        "This augmentation is valid for a routing protocol
         instance of RTR.";
    }
    description
      "RTR protocol augmentation of the 'ietf-routing' module
       control plane protocol.";
    container rpki-rtr {
      description
        "Data nodes for the RTR protocol.";
      container sessions {
        description
          "Parameters of RPKI sessions to cache servers.";
        list session {
          key "server-key";
          description
            "Each entry contains parameters for an RPKI session
             identified by the 'server-key' key.";
          leaf server-key {
            type leafref {
              path "../server-address";
            }
            description
              "The key used to identify this RPKI-RTR session in the
               list. By default, this references the server IP
               address, decoupling the list key from the
               'server-address' leaf so that implementations can more
               easily augment or deviate the keying strategy (e.g.,
               to a URI covering DNS names and port numbers) without
               disrupting other parts of the model that depend on
               'server-address'.";
          }
          leaf server-address {
            type inet:ip-address;
            mandatory true;
            description
              "The IP address of the RPKI cache server.";
          }
          leaf server-port {
            type inet:port-number;
            default "323";
            description
              "The remote port number for the connection
               to the RPKI cache server.";
          }
          leaf local-address {
            type union {
              type inet:ip-address;
              type if:interface-ref;
            }
            description
              "The local IP (either IPv4 or IPv6) address to use for
               the connection to the RPKI cache server. This may be
               expressed as either an IP address or reference to the
               name of an interface.

               The local address must belong to the same address
               family as the 'server-address' leaf (both IPv4 or
               both IPv6). A mismatch between the two address
               families is treated as an anomaly: the connection
               cannot be established, and the implementation should
               log the condition (and raise an alarm where
               supported) and should not treat the session as
               operational until the configuration is corrected.";
          }
          leaf local-port {
            type inet:port-number;
            description
              "The local port number for the connection to the RPKI
               cache server.

               If this leaf is not configured, no default value
               is assumed: the implementation lets the local
               transport stack select an ephemeral source port
               for the connection.";
          }
          leaf enabled {
            type boolean;
            default "true";
            description
              "Whether the RPKI cache server is enabled (when set
               to 'true') or disabled (when set to 'false').";
          }
          leaf preference {
            type uint32;
            description
              "The router's preference to connect to that cache.
               The lower the value, the more preferred.";
            reference
              "RFC 8210: The Resource Public Key Infrastructure
                         (RPKI) to Router Protocol, Version 1,
                         Section 10";
          }
          leaf server-description {
            type string;
            description
              "Records a textual description of the RPKI cache
               server.";
          }
          leaf reconnect-interval {
            type uint32 {
              range "1..30000";
            }
            units "minutes";
            description
              "Time interval, in minutes, that the implementation
               waits before attempting to reconnect after a session
               has been disconnected.";
            reference
              "RFC XXXX: A YANG Data Model for Resource Public Key
                         Infrastructure (RPKI) to Router Protocol,
                         Section 7";
          }
          leaf session-state {
            type enumeration {
              enum idle {
                description
                  "The session is down.";
              }
              enum connect {
                description
                  "The session is waiting for the underlying
                   transport session to be established.";
              }
              enum establish {
                description
                  "The session is up.";
              }
              enum exchange-incremental {
                description
                  "Incremental update of records in progress.";
              }
              enum exchange-full {
                description
                  "Full update of records in progress.";
              }
            }
            config false;
            description
              "The session state.

               These states are defined by this module and are
               not enumerated in the RTR protocol specification
               itself. Their semantics correspond to the RTR
               protocol sequences described in RFC 8210,
               Section 8. See Section 7 of RFC XXXX for a
               detailed mapping of these states to the
               protocol sequences.";
            reference
              "RFC 8210: The Resource Public Key Infrastructure
                         (RPKI) to Router Protocol, Version 1,
                         Section 8;
               RFC XXXX: A YANG Data Model for Resource Public Key
                         Infrastructure (RPKI) to Router Protocol,
                         Section 7";
          }
          leaf enable-authentication {
            type boolean;
            default "false";
            description
              "Specifies whether the session is secured. It is
               enabled when set to 'true' and disabled when set to
               'false'.

               Authentication is disabled by default because there
               is no single transport that provides authentication
               and integrity protection on all platforms, so the
               protocol requires unprotected transport to be
               implemented.";
            reference
              "RFC 8210: The Resource Public Key Infrastructure
                         (RPKI) to Router Protocol, Version 1,
                         Section 9";
          }
          container authentication {
            when "../enable-authentication = 'true'";
            description
              "Container for describing how a particular session
               is to be secured.";
            choice option {
              description
                "Choice for session securing methods.";
              case md5 {
                leaf md5-password {
                  type ianach:crypt-hash;
                  description
                    "The password for MD5 authentication.";
                }
                description
                  "Uses TCP-MD5 to secure the session.";
              }
              case ssh {
                uses sshc:ssh-client-grouping {
                  reference
                    "RFC 9644: YANG Groupings for SSH Clients and
                               SSH Servers";
                }
                description
                  "Uses SSH to secure the session.";
              }
              case tcp-ao-keychain {
                leaf keychain-name {
                  type key-chain:key-chain-ref;
                  description
                    "Name of key chain.";
                  reference
                    "RFC 8177: YANG Data Model for Key Chains";
                }
                description
                  "Uses key-chain to secure the session.";
              }
            }
          }
          container vrp-limit {
            description
              "Limit of Validated ROA Payload (VRP) records that can
               be received from the RPKI cache server.";
            uses records-limit;
          }
          container aspa-limit {
            if-feature "aspa";
            description
              "Limit of Autonomous System Provider Authorization
               (ASPA) records that can be received from the RPKI
               cache server.";
            uses records-limit;
          }
          container statistics {
            config false;
            description
              "Statistics of the RPKI cache server.";
            leaf total-vrp-records {
              type yang:zero-based-counter64;
              description
                "The total number of Validated ROA Payloads
                 received from the RPKI cache server.";
            }
            leaf ipv4-vrp-records {
              type yang:zero-based-counter64;
              description
                "The number of Validated ROA Payloads for IPv4
                 prefixes received from the RPKI cache server.";
            }
            leaf ipv6-vrp-records {
              type yang:zero-based-counter64;
              description
                "The number of Validated ROA Payloads for IPv6
                 prefixes received from the RPKI cache server.";
            }
            leaf router-key-records {
              if-feature "router-key";
              type yang:zero-based-counter64;
              description
                "The number of Router Keys received from the RPKI
                 cache server.";
            }
            leaf aspa-records {
              if-feature "aspa";
              type yang:zero-based-counter64;
              description
                "The number of ASPAs received from the RPKI
                 cache server.";
            }
            leaf in-total-messages {
              type yang:zero-based-counter64;
              description
                "The total number of messages received from the
                 RPKI cache server.";
            }
            leaf out-total-messages {
              type yang:zero-based-counter64;
              description
                "The total number of messages transmitted to the
                 RPKI cache server.";
            }
            leaf discontinuity-time {
              type yang:date-and-time;
              description
                "The time on the most recent occasion at which any
                 one or more of this RPKI-RTR session's counters
                 suffered a discontinuity.

                 If no such discontinuities have occurred since the
                 last re-initialization of the session, then this
                 node contains the time when the session was last
                 re-initialized or the session was established.";
            }
          }
          container connection-data {
            config false;
            description
              "State information relating to the connection
               with the RPKI cache server.

               These timestamps in this container can be correlated
               with the 'refresh-interval' and 'expire-interval' in
               the 'protocol-data' container to detect anomalies:
               for example, if no new End of Data is received
               within the 'refresh-interval', the data have not
               been refreshed, and they must not be used past
               the 'expire-interval'.";
            reference
              "RFC 8210: The Resource Public Key Infrastructure
                         (RPKI) to Router Protocol, Version 1,
                         Section 6";
            leaf flaps {
              type uint32;
              description
                "Count for number of flaps observed on the
                 session.";
            }
            leaf last-session-up-down {
              type yang:date-and-time;
              description
                "The date and time the RPKI-RTR session last
                 transitioned into or out of the 'establish'
                 state of the 'session-state' leaf (i.e., the
                 session coming up or going down).";
              reference
                "RFC 6810: The Resource Public Key Infrastructure
                           (RPKI) to Router Protocol, Section 6";
            }
            leaf last-update-sync {
              type yang:date-and-time;
              description
                "The date and time of the last serial sync with the
                 cache server.";
            }
            leaf last-full-sync {
              type yang:date-and-time;
              description
                "The date and time of the last reset sync with the
                 cache server.";
            }
            leaf last-serial-query {
              type yang:date-and-time;
              description
                "The date and time the last serial query was sent to
                 the cache server.";
            }
            leaf last-reset-query {
              type yang:date-and-time;
              description
                "The date and time the last reset query was sent to
                 the cache server.";
            }
            leaf last-eod-received {
              type yang:date-and-time;
              description
                "The date and time the last End of Data (EOD) was
                 received.";
            }
            leaf last-config-change {
              type yang:date-and-time;
              description
                "The date and time of the last host, port, VRF or
                 local interface change.";
            }
            leaf last-error {
              type yang:date-and-time;
              description
                "The date and time of the last protocol error sent to
                 or received from the cache server.";
            }
            leaf last-connection-error {
              type yang:date-and-time;
              description
                "The date and time of the last connection error to
                 the cache server.";
            }
            leaf last-connection {
              type yang:date-and-time;
              description
                "The date and time of the last connection to the
                 cache server.";
            }
            leaf error-reason {
              type string;
              description
                "A human-readable reason for the most recent
                 connection error, as recorded by the local
                 implementation. This leaf is updated whenever
                 a connection error occurs, and it holds the
                 reason for the last such error; it is not
                 present when no connection error has been
                 observed since the session was established or
                 last reset.";
            }
          }
          container protocol-data {
            description
              "Parameters related to the RTR protocol.";
            leaf preferred-protocol-version {
              type uint8;
              description
                "The preferred version number of the RTR protocol
                 to be used when establishing the session. If not
                 configured, the router will use its default
                 protocol version.";
            }
            leaf refresh-interval {
              type uint32 {
                range "1..86400";
              }
              units "seconds";
              default "3600";
              description
                "Number of seconds a router waits in between
                 sending periodic serial queries to the RPKI
                 cache server. If configured, this value
                 overrides the value announced by the cache
                 server in the End of Data PDU; otherwise,
                 the value announced by the cache server is
                 used, or the default value if no value has
                 been announced.";
              reference
                "RFC 8210: The Resource Public Key Infrastructure
                           (RPKI) to Router Protocol, Version 1,
                           Section 6
                 RFC ZZZZ: The Resource Public Key Infrastructure
                           (RPKI) to Router Protocol, Version 2,
                           Section 6";
            }
            leaf retry-interval {
              type uint32 {
                range "1..7200";
              }
              units "seconds";
              default "600";
              description
                "Number of seconds between poll error and cache
                 server poll. If configured, this value
                 overrides the value announced by the cache
                 server in the End of Data PDU; otherwise,
                 the value announced by the cache server is
                 used, or the default value if no value has
                 been announced.";
              reference
                "RFC 8210: The Resource Public Key Infrastructure
                           (RPKI) to Router Protocol, Version 1,
                           Section 6
                 RFC ZZZZ: The Resource Public Key Infrastructure
                           (RPKI) to Router Protocol, Version 2,
                           Section 6";
            }
            leaf expire-interval {
              type uint32 {
                range "600..172800";
              }
              units "seconds";
              default "7200";
              description
                "Number of seconds to retain data synced from
                 cache server. If configured, this value
                 overrides the value announced by the cache
                 server in the End of Data PDU; otherwise,
                 the value announced by the cache server is
                 used, or the default value if no value has
                 been announced.";
              reference
                "RFC 8210: The Resource Public Key Infrastructure
                           (RPKI) to Router Protocol, Version 1,
                           Section 6
                 RFC ZZZZ: The Resource Public Key Infrastructure
                           (RPKI) to Router Protocol, Version 2,
                           Section 6";
            }
            leaf hold-interval {
              type uint32;
              units "seconds";
              must '. >= 2 * ../refresh-interval' {
                error-message
                  "The hold-interval must be at least twice
                   the refresh-interval.";
              }
              description
                "Maximum number of seconds to wait without receiving
                 any RTR PDUs from the cache server before tearing
                 down the RTR session. Any incoming PDU resets this
                 timer. The hold-interval value must be at least
                 twice the configured refresh-interval. If not
                 configured, implementations should choose a value
                 that is at least twice the configured
                 refresh-interval.

                 The rule that the hold-interval must be at least
                 twice the refresh-interval is defined by this
                 module, not by the RTR protocol itself. The
                 notion of tearing down a session that is no
                 longer exchanging PDUs is related to the
                 handling of a transport stall; see RFC ZZZZ,
                 Section 9.";
              reference
                "RFC ZZZZ: The Resource Public Key Infrastructure
                           (RPKI) to Router Protocol, Version 2,
                           Section 9";
            }
            leaf protocol-version {
              type uint8;
              config false;
              description
                "The negotiated version number of the RTR protocol
                 currently in use for this session.";
            }
            leaf refresh-time {
              type yang:date-and-time;
              config false;
              description
                "The date and time when the next refresh of RPKI
                 data from the RPKI cache server will occur.";
            }
            leaf response-time {
              type yang:date-and-time;
              config false;
              description
                "The date and time when a response to a serial or
                 reset query to the RPKI cache server is expected.";
            }
            leaf record-lifetime {
              type yang:date-and-time;
              config false;
              description
                "The date and time when the records received from
                 the RPKI cache server will expire.";
            }
            leaf hold-time {
              type yang:date-and-time;
              config false;
              description
                "The date and time when the RTR session will be torn
                 down if no RTR PDUs are received from the cache
                 server.";
            }
            leaf session-id {
              type uint16;
              config false;
              description
                "When a cache server is started, it generates a
                 Session ID to identify the instance of the cache
                 and to bind it to the sequence of Serial Numbers
                 that cache instance will generate.";
              reference
                "RFC 6810: The Resource Public Key Infrastructure
                           (RPKI) to Router Protocol, Section 5.1
                 RFC 8210: The Resource Public Key Infrastructure
                           (RPKI) to Router Protocol, Version 1,
                           Section 5.1";
            }
            leaf serial-full {
              type uint32;
              config false;
              description
                "A 32-bit strictly increasing unsigned integer which
                 wraps from 2^32-1 to 0. It denotes the logical
                 version of a cache. It resembles the latest full
                 query.";
              reference
                "RFC 6810: The Resource Public Key Infrastructure
                           (RPKI) to Router Protocol, Section 5.4
                 RFC 8210: The Resource Public Key Infrastructure
                           (RPKI) to Router Protocol, Version 1,
                           Section 5.4";
            }
            leaf serial-incremental {
              type uint32;
              config false;
              description
                "A 32-bit strictly increasing unsigned integer which
                 wraps from 2^32-1 to 0. It denotes the logical
                 version of a cache. It resembles the latest
                 incremental query.";
              reference
                "RFC 6810: The Resource Public Key Infrastructure
                           (RPKI) to Router Protocol, Section 5.3
                 RFC 8210: The Resource Public Key Infrastructure
                           (RPKI) to Router Protocol, Version 1,
                           Section 5.3";
            }
          }
          container pdu-counters {
            config false;
            description
              "Counters of RTR PDUs exchanged with the RPKI cache
               server, by PDU type.";
            list pdu-counter {
              key "pdu";
              description
                "One entry per RTR PDU type. Each instance
                 reports the number of PDUs of the given
                 type exchanged with the RPKI cache server.
                 Keys are taken from the IANA 'rpki-rtr-pdu'
                 registry.";
              leaf pdu {
                type rpki-pdu:rpki-pdu-type;
                description
                  "The RTR PDU type this counter applies to.";
              }
              leaf counter {
                type yang:zero-based-counter64;
                description
                  "Number of PDUs of the PDU type identified by the
                   'pdu' key exchanged with the RPKI cache server.";
              }
            }
            leaf discontinuity-time {
              type yang:date-and-time;
              description
                "The time on the most recent occasion at which any
                 one or more of this RPKI-RTR session's counters
                 suffered a discontinuity.

                 If no such discontinuities have occurred since the
                 last re-initialization of the session, then this
                 node contains the time when the session was last
                 re-initialized or the session was established.";
            }
          }
          container error-pdu-counters {
            config false;
            description
              "Counters of Error Report PDUs exchanged with the
               RPKI cache server, by error type.";
            list error-pdu-counter {
              key "error";
              description
                "One entry per Error Report PDU error type. Each
                 instance reports the number of Error Report PDUs
                 of the given error type exchanged with the RPKI
                 cache server. Keys are taken from the IANA
                 'rpki-rtr-error' registry.";
              leaf error {
                type rpki-error:rpki-error-type;
                description
                  "The Error Report PDU error type this counter
                   applies to.";
              }
              leaf counter {
                type yang:zero-based-counter64;
                description
                  "Number of Error Report PDUs of the error type
                   identified by the 'error' key exchanged with
                   the RPKI cache server.";
              }
            }
            leaf discontinuity-time {
              type yang:date-and-time;
              description
                "The time on the most recent occasion at which any
                 one or more of this RPKI-RTR session's counters
                 suffered a discontinuity.

                 If no such discontinuities have occurred since the
                 last re-initialization of the session, then this
                 node contains the time when the session was last
                 re-initialized or the session was established.";
            }
          }
        }
      }
    }
  }
}

~~~
{: sourcecode-markers="true" sourcecode-name="ietf-rpki-rtr@2026-11-25.yang"}

# RPKI Table YANG Module
{: #rpki-table-yang-module}

## Tree View
{: #tree-view-1}

The full tree of the "ietf-rpki-table" YANG module is provided in {{rpki-table-full-tree}}. The following subsections list the subtree structures.

### Overall Structure
{: #overall-structure-1}

The overall tree structure of the "ietf-rpki-table" YANG module is shown in {{fig-rtr-table-overall-tree}}.

The "ietf-rpki-table" YANG module also augments the core routing YANG module "ietf-routing" specified in {{RFC8349}}. Specifically, this YANG module augments "/rt:routing".

~~~ ascii-art
module: ietf-rpki-table
  augment /rt:routing:
    +--ro vrp-tables
    |  +--ro vrp-table* [name]
    |     ...
    +--ro router-key-tables {rpki-rtr:router-key}?
    |  +--ro router-key-table* [name]
    |     ...
    +--ro aspa-tables {rpki-rtr:aspa}?
       +--ro aspa-table* [name]
          ...
~~~
{: #fig-rtr-table-overall-tree title="Overall RPKI Table Tree Structure"}

The "ietf-rpki-table" YANG module has three containers: 'vrp-tables', 'router-key-tables', and 'aspa-tables'.

The 'vrp-tables' container lists the VRP records received from all RPKI cache servers, and each list 'vrp-table' identifies a VRP record table received from a RPKI cache server.

The 'router-key-tables' container lists the Router Key records received from all RPKI cache servers, and each list 'router-key-table' identifies a Router Key record table received from a RPKI cache server.

The 'aspa-tables' container lists the ASPA records received from all RPKI cache servers, and each list 'aspa-table' identifies an ASPA record table received from a RPKI cache server.

### VRP Table
{: #vrp-table}

The structure of the list 'vrp-table' is shown in {{fig-rpki-table-vrp-subtree}}.

~~~ ascii-art
module: ietf-rpki-table
  augment /rt:routing:
    +--ro vrp-tables
    |  +--ro vrp-table* [name]
    |     +--ro name                      string
    |     +--ro ccr-roapayloadstate-hash? ccr-hash {rpki-rtr:ccr}?
    |     +--ro ipv4
    |     |  +--ro vrps
    |     |  |  +--ro vrp* [prefix max-len asn source]
    |     |  |     +--ro prefix       inet:ipv4-prefix
    |     |  |     +--ro max-len      ipv4-prefix-length
    |     |  |     +--ro asn          inet:as-number
    |     |  |     +--ro source       union
    |     |  +--ro total-records?     yang:gauge32
    |     |  +--ro records-added?     yang:counter64
    |     |  +--ro records-deleted?   yang:counter64
    |     |  +--ro discontinuity-time? yang:date-and-time
    |     +--ro ipv6
    |        +--ro vrps
    |        |  +--ro vrp* [prefix max-len asn source]
    |        |     +--ro prefix       inet:ipv6-prefix
    |        |     +--ro max-len      ipv6-prefix-length
    |        |     +--ro asn          inet:as-number
    |        |     +--ro source       union
    |        +--ro total-records?     yang:gauge32
    |        +--ro records-added?     yang:counter64
    |        +--ro records-deleted?   yang:counter64
    |        +--ro discontinuity-time? yang:date-and-time
    +--ro router-key-tables {rpki-rtr:router-key}?
    |  +--ro router-key-table* [name]
    |     ...
    +--ro aspa-tables {rpki-rtr:aspa}?
       +--ro aspa-table* [name]
          ...
~~~
{: #fig-rpki-table-vrp-subtree title="RPKI VRP Table Subtree Structure"}

The 'vrp-table' data nodes are described as follows:

'name':
: Indicates a name that uniquely identifies a VRP table among available VRP tables under /rt:routing.

'ccr-roapayloadstate-hash':
: Indicates the CCR state hash {{I-D.ietf-sidrops-rpki-ccr}} for the ROA payload.

'ipv4':
: Indicates detailed information and statistics of IPv4 VRP records in the VRP table.
: This data node includes 'vrps', 'total-records', 'records-added',
  and 'records-deleted'. The 'vrps' indicates all IPv4 VRP records
  in the VRP table, and each list 'vrp' indicates an IPv4 VRP
  record, which includes the IPv4 prefix ('prefix'), the maximum
  IPv4 prefix length ('max-len'), the origin AS number of the IPv4
  prefix ('asn'), and the source of the IPv4 VRP record ('source').
  The 'total-records' indicates the total number of IPv4 VRP
  records. The 'records-added' indicates the number of IPv4 VRP
  records cumulatively added. The 'records-deleted' indicates the
  number of IPv4 VRP records cumulatively deleted. The
  'discontinuity-time' indicates the time when the counter values
  most recently suffered a discontinuity.

'ipv6':
: Indicates detailed information and statistics of IPv6 VRP records in the VRP table.
: This data node has the same structure as the data node 'ipv4',
  except that it covers IPv6 addresses.

### Router Key Table
{: #router-key-table}

The structure of the list 'router-key-table' is shown in {{fig-rpki-table-rk-subtree}}.

~~~ ascii-art
module: ietf-rpki-table
  augment /rt:routing:
    +--ro vrp-tables
    |  +--ro vrp-table* [name]
    |     ...
    +--ro router-key-tables {rpki-rtr:router-key}?
    |  +--ro router-key-table* [name]
    |     +--ro name                     string
    |     +--ro ccr-routerkeystate-hash? ccr-hash {rpki-rtr:ccr}?
    |     +--ro router-key* [ski asn key source]
    |        +--ro ski            subject-key-id
    |        +--ro asn            inet:as-number
    |        +--ro key            binary
    |        +--ro source         union
    +--ro aspa-tables {rpki-rtr:aspa}?
       +--ro aspa-table* [name]
          ...
~~~
{: #fig-rpki-table-rk-subtree title="RPKI Router Key Table Subtree Structure"}

The 'router-key-table' data nodes are described as follows:

'name':
: Indicates the name of the Router Key table.

'ccr-routerkeystate-hash':
: Indicates the CCR state hash for the Router Key payload.

'router-key':
: Indicates detailed information of Router Key records in the Router Key table.
: Each entry of this list contains the Subject Key Identifier (SKI) of
  the Router Key ('ski'), the AS number of the router which the Router
  Key belongs to ('asn'), the subjectPublicKeyInfo value of the Router
  Key (see {{Section 3.1.1 of RFC8608}}) ('key'), and the source of
  the record in this record-set ('source').

### ASPA Table
{: #aspa-table}

The structure of the list 'aspa-table' is shown in {{fig-rpki-table-aspa-subtree}}.

~~~ ascii-art
module: ietf-rpki-table
  augment /rt:routing:
    +--ro vrp-tables
    |  +--ro vrp-table* [name]
    |     ...
    +--ro router-key-tables {rpki-rtr:router-key}?
    |  +--ro router-key-table* [name]
    |     ...
    +--ro aspa-tables {rpki-rtr:aspa}?
       +--ro aspa-table* [name]
          +--ro name                       string
          +--ro ccr-aspapayloadstate-hash? ccr-hash {rpki-rtr:ccr}?
          +--ro aspa* [customer-asn source]
             +--ro customer-asn        inet:as-number
             +--ro source              union
             +--ro provider-asn*
                +--ro asn     inet:as-number
~~~
{: #fig-rpki-table-aspa-subtree title="RPKI ASPA Table Subtree Structure"}

The 'aspa-table' data nodes are described as follows:

'name':
: Indicates the name of the ASPA table.

'ccr-aspapayloadstate-hash':
: Indicates the CCR state hash for the ASPA payload.

'aspa':
: Indicates detailed information of ASPA records in the ASPA table.
: This data node includes a leaf 'customer-asn', a leaf
  'source', and a list 'provider-asn'. The 'customer-asn'
  indicates the AS number of a customer. The 'source'
  indicates the source of the record in this record-set. The list 'provider-asn' contains a leaf
  'asn' which indicates the AS number of a provider of the
  customer.

## YANG Module
{: #yang-module-1}

This YANG module has normative references to {{RFC6487}}, {{RFC8349}}, {{RFC8608}}, {{RFC9911}}, {{I-D.ietf-sidrops-8210bis}}, and {{I-D.ietf-sidrops-rpki-ccr}}.

> Note to the RFC Editor: "RFC XXXX" in this YANG module must be replaced by the publication version of this document, "RFC YYYY" must be replaced by the publication version of {{I-D.ietf-sidrops-rpki-ccr}}, and "RFC ZZZZ" must be replaced by the publication version of {{I-D.ietf-sidrops-8210bis}}. Please remove this note in the final version of the document.

~~~ yang
module ietf-rpki-table {
  yang-version 1.1;
  namespace "urn:ietf:params:xml:ns:yang:ietf-rpki-table";
  prefix rpki-table;

  import ietf-yang-types {
    prefix yang;
    reference
      "RFC 9911: Common YANG Data Types, Section 3";
  }
  import ietf-inet-types {
    prefix inet;
    reference
      "RFC 9911: Common YANG Data Types, Section 4";
  }
  import ietf-routing {
    prefix rt;
    reference
      "RFC 8349: A YANG Data Model for Routing Management
                 (NMDA Version)";
  }
  import ietf-rpki-rtr {
    prefix rpki-rtr;
    reference
      "RFC XXXX: A YANG Data Model for Resource Public Key
                 Infrastructure (RPKI) to Router Protocol";
  }

  organization
    "IETF Secure Inter-Domain Routing Operations (SIDROPS)
     Working Group";
  contact
    "WG Web:   https://datatracker.ietf.org/wg/sidrops
     WG List:  SIDROPS <mailto:sidrops@ietf.org>

     Editor:   Yisong Liu
               <mailto:liuyisong@chinamobile.com>
     Editor:   Changwang Lin
               <mailto:linchangwang.04414@h3c.com>
     Editor:   Haibo Wang
               <mailto:rainsword.wang@huawei.com>
     Editor:   Jishnu Roy
               <mailto:jishnu.roy@hpe.com>
     Editor:   Jeffrey Haas
               <mailto:jeffrey.haas@hpe.com>
     Editor:   Hongwei Liu
               <mailto:liu.hongwei3@zte.com.cn>
     Editor:   Di Ma
               <mailto:madi@zdns.cn>";
  description
    "This module describes a YANG module for managing the Resource
     Public Key Infrastructure (RPKI) data tables on a router,
     namely the Validated ROA Payload (VRP) tables, the Router Key
     tables, and the Autonomous System Provider Authorization
     (ASPA) tables that a router obtains and maintains from the RPKI
     cache server via the RPKI to Router (RTR) protocol. It
     augments the routing data model with these read-only tables and
     their statistics.

     The key words 'MUST', 'MUST NOT', 'REQUIRED', 'SHALL', 'SHALL
     NOT', 'SHOULD', 'SHOULD NOT', 'RECOMMENDED', 'NOT RECOMMENDED',
     'MAY', and 'OPTIONAL' in this document are to be interpreted as
     described in BCP 14 (RFC 2119) (RFC 8174) when, and only when,
     they appear in all capitals, as shown here.

     Copyright (c) 2026 IETF Trust and the persons identified as
     authors of the code. All rights reserved.

     Redistribution and use in source and binary forms, with or
     without modification, is permitted pursuant to, and subject to
     the license terms contained in, the Revised BSD License set
     forth in Section 4.c of the IETF Trust's Legal Provisions
     Relating to IETF Documents
     (https://trustee.ietf.org/license-info).

     All revisions of IETF and IANA published modules can be found
     at the YANG Parameters registry group
     (https://www.iana.org/assignments/yang-parameters).

     This version of this YANG module is part of RFC XXXX; see the
     RFC itself for full legal notices.";

  revision 2026-11-25 {
    description
      "Initial revision.";
    reference
      "RFC XXXX: A YANG Data Model for Resource Public Key
                 Infrastructure (RPKI) to Router Protocol";
  }

  typedef ipv4-prefix-length {
    type uint8 {
      range "0..32";
    }
    description
      "IPv4 Prefix Length.";
  }

  typedef ipv6-prefix-length {
    type uint8 {
      range "0..128";
    }
    description
      "IPv6 Prefix Length.";
  }

  typedef subject-key-id {
    type binary {
      length "20";
    }
    description
      "Subject Key Identifier.";
  }

  typedef ccr-hash {
    type binary {
      length "32";
    }
    description
      "Canonical Cache Representation (CCR) state hash.

       This represents a 256-bit SHA-256 hash of the canonical
       representation of RPKI data.

       The hash provides a compact, verifiable representation
       of the complete state of RPKI validation data, enabling
       efficient synchronization and consistency verification
       between caches.";
    reference
      "RFC YYYY: A Profile for Resource Public Key Infrastructure
                 (RPKI) Canonical Cache Representation (CCR)";
  }

  grouping vrp-record-counters {
    description
      "Statistics on the number of Validated ROA Payload records
       held in a VRP table. They apply to both the IPv4 and IPv6
       subtrees of the table.";
    leaf total-records {
      type yang:gauge32;
      description
        "Total number of Validated ROA Payload records currently
         held. As a gauge, it reflects the current size of the
         table and increases or decreases as records are added or
         deleted; it is not a cumulative count.";
    }
    leaf records-added {
      type yang:counter64;
      description
        "Number of Validated ROA Payload records cumulatively
         added.";
    }
    leaf records-deleted {
      type yang:counter64;
      description
        "Number of Validated ROA Payload records cumulatively
         deleted.";
    }
    leaf discontinuity-time {
      type yang:date-and-time;
      description
        "The time on the most recent occasion at which any one or
         more of this table's counters suffered a discontinuity,
         e.g., when the counters were reset following a session
         resynchronization.

         If no such discontinuities have occurred since the last
         re-initialization of the RPKI-RTR session associated with
         this table, then this node contains the time when the
         session was last re-initialized or established.";
    }
  }

  augment "/rt:routing" {
    description
      "RPKI tables augmentation of ietf-routing module.";
    container vrp-tables {
      config false;
      description
        "List of tables containing Validated ROA Payloads
         received from all RPKI cache servers.";
      list vrp-table {
        key "name";
        description
          "Table of Validated ROA Payloads received from
           a RPKI cache server.";
        leaf name {
          type string;
          description
            "Name of the Validated ROA Payload table.";
        }
        leaf ccr-roapayloadstate-hash {
          if-feature "rpki-rtr:ccr";
          type ccr-hash;
          description
            "CCR state hash for the ROA payload.

             This hash represents the canonical state of this
             specific ROA entry as defined in the CCR specification.
             It is optional and can be used to verify the integrity
             and consistency of ROA data originating from the RPKI
             cache.";
          reference
            "RFC YYYY: A Profile for Resource Public Key
                       Infrastructure (RPKI) Canonical Cache
                       Representation (CCR)";
        }
        container ipv4 {
          description
            "Container for IPv4 Validated ROA Payloads table.";
          container vrps {
            description
              "IPv4 Validated ROA Payloads received from the RPKI
               cache server.";
            list vrp {
              key "prefix max-len asn source";
              description
                "An entry of IPv4 Validated ROA Payload.";
              leaf prefix {
                type inet:ipv4-prefix;
                description
                  "The IPv4 prefix of the IPv4 Validated ROA
                   Payload.";
              }
              leaf max-len {
                type ipv4-prefix-length;
                description
                  "The maximum length of a more-specific IPv4 prefix
                   that is still covered by this Validated ROA
                   Payload, i.e. the upper bound of the
                   prefix-length range '[prefix-length .. max-len]'
                   used for origin validation.

                   This value must be greater than or equal to the
                   length of the 'prefix' leaf in the same 'vrp'
                   list entry.";
              }
              leaf asn {
                type inet:as-number;
                description
                  "The origin AS number of the IPv4 Validated ROA
                   Payload.";
              }
              leaf source {
                type union {
                  type inet:ip-address;
                  type inet:domain-name;
                  type string;
                }
                description
                  "The source of the record in this record-set.
                   Either the IP address or domain name of the RPKI
                   cache server that provided the record, or a string
                   identifying a source file of static records.";
              }
            }
          }
          uses vrp-record-counters;
        }
        container ipv6 {
          description
            "Container for IPv6 Validated ROA Payloads table.";
          container vrps {
            description
              "IPv6 Validated ROA Payloads received from the RPKI
               cache server.";
            list vrp {
              key "prefix max-len asn source";
              description
                "An entry for IPv6 Validated ROA Payload.";
              leaf prefix {
                type inet:ipv6-prefix;
                description
                  "The IPv6 prefix of the IPv6 Validated ROA
                   Payload.";
              }
              leaf max-len {
                type ipv6-prefix-length;
                description
                  "The maximum length of a more-specific IPv6 prefix
                   that is still covered by this Validated ROA
                   Payload, i.e. the upper bound of the
                   prefix-length range '[prefix-length .. max-len]'
                   used for origin validation.

                   This value must be greater than or equal to the
                   length of the 'prefix' leaf in the same 'vrp'
                   list entry.";
              }
              leaf asn {
                type inet:as-number;
                description
                  "The origin AS number of the IPv6 Validated ROA
                   Payload.";
              }
              leaf source {
                type union {
                  type inet:ip-address;
                  type inet:domain-name;
                  type string;
                }
                description
                  "The source of the record in this record-set.
                   Either the IP address or domain name of the RPKI
                   cache server that provided the record, or a string
                   identifying a source file of static records.";
              }
            }
          }
          uses vrp-record-counters;
        }
      }
    }
    container router-key-tables {
      if-feature "rpki-rtr:router-key";
      config false;
      description
        "List of Router Key table received from all RPKI cache
         servers.";
      list router-key-table {
        key "name";
        description
          "Table of Router Keys received from a RPKI cache
           server.";
        leaf name {
          type string;
          description
            "Name of the Router Key table.";
        }
        leaf ccr-routerkeystate-hash {
          if-feature "rpki-rtr:ccr";
          type ccr-hash;
          description
            "CCR state hash for the Router Key payload.

             This hash represents the canonical state of this
             specific Router Key entry as defined in the CCR
             specification. It is optional and can effectively
             verify the consistency of BGPsec Router Key data
             derived from the RPKI cache.";
          reference
            "RFC YYYY: A Profile for Resource Public Key
                       Infrastructure (RPKI) Canonical Cache
                       Representation (CCR)";
        }
        list router-key {
          key "ski asn key source";
          description
            "An entry for Router Key.";
          leaf ski {
            type subject-key-id;
            description
              "A Router Key's Subject Key Identifier (SKI).";
            reference
              "RFC 6487: A Profile for X.509 PKIX Resource
                         Certificates";
          }
          leaf asn {
            type inet:as-number;
            description
              "The AS number of the router which the key
               belongs to.";
          }
          leaf key {
            type binary;
            description
              "A Router Key's subjectPublicKeyInfo value, as
               described in Section 3.1.1 of RFC 8608, encoded
               using ASN.1 Distinguished Encoding Rules (DER).";
            reference
              "RFC 8608: BGPsec Algorithms, Key Formats, and
                         Signature Formats";
          }
          leaf source {
            type union {
              type inet:ip-address;
              type inet:domain-name;
              type string;
            }
            description
              "The source of the record in this record-set.
               Either the IP address or domain name of the RPKI
               cache server that provided the record, or a string
               identifying a source file of static records.";
          }
        }
      }
    }
    container aspa-tables {
      if-feature "rpki-rtr:aspa";
      config false;
      description
        "List of tables of ASPAs received from all RPKI cache
         servers.";
      list aspa-table {
        key "name";
        description
          "Table of ASPAs received from a RPKI cache server.";
        leaf name {
          type string;
          description
            "Name of the ASPA table.";
        }
        leaf ccr-aspapayloadstate-hash {
          if-feature "rpki-rtr:ccr";
          type ccr-hash;
          description
            "CCR state hash for the ASPA payload.

             This hash represents the canonical state of this
             specific ASPA entry as defined in the CCR
             specification. It is optional and facilitates
             consistency checking for AS path validation data
             originating from the RPKI cache.";
          reference
            "RFC YYYY: A Profile for Resource Public Key
                       Infrastructure (RPKI) Canonical Cache
                       Representation (CCR)";
        }
        list aspa {
          key "customer-asn source";
          description
            "An entry for ASPA.";
          reference
            "RFC ZZZZ: The Resource Public Key Infrastructure
                       (RPKI) to Router Protocol, Version 2";
          leaf customer-asn {
            type inet:as-number;
            description
              "The AS number of a customer.";
          }
          leaf source {
            type union {
              type inet:ip-address;
              type inet:domain-name;
              type string;
            }
            description
              "The source of the record in this record-set.
               Either the IP address or domain name of the RPKI
               cache server that provided the record, or a string
               identifying a source file of static records.";
          }
          list provider-asn {
            description
              "Providers of the customer.";
            leaf asn {
              type inet:as-number;
              description
                "The AS number of a provider.";
            }
          }
        }
      }
    }
  }
}

~~~
{: sourcecode-markers="true" sourcecode-name="ietf-rpki-table@2026-11-25.yang"}

# Implementation Status
{: #implementation-status}

> Note to the RFC Editor: Remove this section before publication, as well as remove the reference to {{RFC7942}}.

This section records the status of known implementations of the protocol defined by this specification at the time of posting of this Internet-Draft, and is based on a proposal described in {{RFC7942}}. The description of implementations in this section is intended to assist the IETF in its decision processes in progressing drafts to RFCs. Please note that the listing of any individual implementation here does not imply endorsement by the IETF. Furthermore, no effort has been spent to verify the information presented here that was supplied by IETF contributors. This is not intended as, and must not be construed to be, a catalog of available implementations or their features. Readers are advised to note that other implementations may exist.

According to {{RFC7942}}, "this will allow reviewers and working groups to assign due consideration to documents that have the benefit of running code, which may serve as evidence of valuable experimentation and feedback that have made the implemented protocols more mature. It is up to the individual working groups to use this information as they see fit".

## Juniper Networks (HPE)
{: #juniper-networks-hpe}

- Organization: Juniper Networks (HPE).
- Implementation: The following leafs/parameters in description are implemented.
- Description: YANG model leafs that are supported:
  - ietf-rpki-rtr.yang

    ~~~ ascii-art
      server-address
      session-state
      total-vrp-records
      ipv4-vrp-records
      ipv6-vrp-records
      refresh-time
      hold-time
      serial-incremental
      serial-full
      last-session-up-down
      last-update-sync
      last-eod-received
      last-serial-query
      last-reset-query
      flaps
    ~~~

  - ietf-rpki-table.yang

    ~~~ ascii-art
      ipv4 | ipv6:
        total-records
        records-added
        records-deleted.
    ~~~

- Maturity Level: Ready-for-deployment
- Coverage:
- Version: Draft-03
- Licensing: N/A
- Implementation experience: Nothing specific.
- Contact: jishnu.roy@hpe.com
- Last updated: March 30, 2026

## New H3C Technologies
{: #new-h3c-technologies}

- Organization: New H3C Technologies.
- Implementation: The following leafs/parameters in description are implemented.
- Description: "ietf-rpki-rtr" and "ietf-rpki-table" YANG modules have been implemented in New H3C Products.
- Maturity Level: Ready-for-deployment
- Coverage: All data nodes of "ietf-rpki-rtr" and "ietf-rpki-table" YANG modules.
- Version: Draft-03
- Licensing: N/A
- Implementation experience: Nothing specific.
- Contact: li_meng_limeng@h3c.com
- Last updated: March 30, 2026

# Operational Considerations
{: #operational-considerations}

The 'server-key' leaf serves solely as the identifier (list key) of a session and carries no protocol semantics. By default it references the 'server-address' leaf, so the default keying behavior is unchanged from a model keyed directly by the server address. Decoupling the key in this way allows implementations that need to identify a session by other means, e.g., a domain name (allowed by {{Section 11 of RFC8210}}) or an address together with a port number, to apply their own local keying strategy (for example, through device-local extensions or a server-supplied name), without disturbing other parts of the model that depend on 'server-address'.

The 'server-address' and 'server-port' leafs together describe a connection to a cache server. The 'local-address' and 'server-address' leafs configure the two endpoints of a single TCP connection to an RPKI cache server. Because that connection can be established only between endpoints of the same address family, these two addresses should belong to the same address family (both IPv4 or both IPv6), and implementations should verify the address family match when a session is configured and when the connection is (re)established.
If a session's 'local-address' and 'server-address' belong to different address families, the connection cannot be established. Such a mismatch should be treated as an anomaly: the implementation should log the condition (and raise an alarm where supported) and should not treat the session as operational until the configuration is corrected.

The 'max-number', 'threshold-percentage', and 'over-threshold-action' leafs (within 'vrp-limit' and 'aspa-limit') control how a session reacts to an excessive number of received records. When 'over-threshold-action' is set to 'alert-only', the implementation should generate an alert once the record count reaches the configured threshold, while still accepting records and keeping the session operational; unlike 'discard', 'reconnect', and 'idle-forever', no records are dropped and the session is not torn down. Operators are expected to configure the threshold and the desired action per session and per record type, and to consume the resulting alerts through whatever logging, alarm, or notification facility the implementation provides, since this document does not standardize the alert transport, format, or severity.

The 'reconnect-interval' leaf controls the behavior of implementations when a session is disconnected due to threshold overflow (when 'over-threshold-action' is set to 'reconnect') or other implementation-specific reasons. This is an implementation timer, not an RTR protocol timer, and is independent of the 'retry-interval' leaf in the 'protocol-data' container. When this timer expires, the implementation should attempt to re-establish the session. If the timer is not configured, implementations should use their own default value; this document does not standardize a default because reconnection behavior is implementation-specific and may depend on local policy or operational requirements. The 'session-state' leaf should reflect the reconnection state (e.g., 'idle' when disconnected, 'connect' when attempting to reconnect) to allow operators to monitor whether the implementation is attempting to reconnect. Operators can manually restart a disconnected session by modifying the session configuration or by using implementation-specific mechanisms to force a reconnection attempt.

The 'session-state' leaf provides visibility into the RTR session lifecycle and maps to the protocol sequences described in {{Section 8 of RFC8210}}. The 'idle' state indicates the session is down (no transport connection). The 'connect' state indicates the router is establishing the underlying transport session (TCP connection) but the RTR protocol has not yet started. The 'establish' state indicates the transport session is up and the RTR protocol has completed the initial handshake (Reset Query / Cache Response sequence). The 'exchange-incremental' state indicates the router is performing an incremental update (Serial Query / Cache Response sequence) to receive records that have changed since the last synchronization. The 'exchange-full' state indicates the router is performing a full update (Reset Query / Cache Response sequence) to receive all records from the cache server. These states allow operators to monitor the session lifecycle and troubleshoot issues by observing state transitions and their timing.

The state leafs in the 'connection-data' container are intended to help operators correlate the sequence of events on an RTR session and to detect anomalies without having to inspect the wire. The 'last-serial-query' and 'last-reset-query' leafs record when a router last sent Serial Query and Reset Query PDUs, respectively; the 'last-update-sync' and 'last-full-sync' leafs record when the corresponding incremental (serial) and full (reset) synchronizations completed, i.e., when the End of Data PDU terminating such a synchronization was processed; and 'last-eod-received' records the last time any End of Data PDU was received. A synchronization is, therefore, in progress if the most recent serial or reset query is newer than the most recent sync completion, and is complete when the corresponding sync time (or 'last-eod-received') is up to date.

These timestamps in the 'connection-data' container can be compared against the session timing parameters defined in {{Section 6 of RFC8210}} (and reflected in the 'refresh-interval', 'retry-interval', and 'expire-interval' leafs in the 'protocol-data' container) to detect anomalies. In particular, a session is stale if no new 'last-eod-received' has been observed within the configured 'refresh-interval'; if the data are not refreshed within the 'expire-interval', the protocol requires the router to stop using the cached data, so operators should treat the absence of a successful synchronization within that interval as an anomaly. Repeated connections or session transitions can be detected by watching 'flaps' and 'last-session-up-down'; an increasing flap count together with a recent 'last-connection-error' (and a non-empty 'error-reason') usually indicates a connectivity or configuration problem. 'last-config-change' can be used to correlate such events with recent configuration changes, and 'last-error' with protocol-level errors reported by the cache server.

# Security Considerations
{: #security-considerations}

This section is modeled after the template described in {{Section 3.7.1 of RFC9907}}.

The "ietf-rpki-rtr", "ietf-rpki-table", "iana-rpki-pdu", and "iana-rpki-error" YANG modules define a data model that is designed to be accessed via YANG-based management protocols, such as Network Configuration Protocol (NETCONF) {{RFC6241}} and RESTCONF {{RFC8040}}. These YANG-based management protocols (1) have to use a secure transport layer (e.g., Secure Shell (SSH) {{RFC4253}}, TLS {{RFC9846}}, and QUIC {{RFC9000}}) and (2) have to use mutual authentication (e.g., for SSH, the SSH Authentication Protocol {{RFC4252}}).

The Network Configuration Access Control Model (NACM) {{RFC8341}} provides the means to restrict access for particular NETCONF or RESTCONF users to a preconfigured subset of all available NETCONF or RESTCONF protocol operations and content.

There are a number of data nodes defined in these YANG modules that are writable/creatable/deletable (i.e., config true, which is the default). All writable data nodes are likely to be sensitive or vulnerable in some network environments. Write operations (e.g., edit-config) and delete operations to these data nodes without proper protection or authentication can have a negative effect on network operations. The following subtrees and data nodes have particular sensitivities/vulnerabilities:

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:server-address

       Directs the connection to a specific cache server IP address.
       Redirecting the router to an attacker-controlled cache server,
       which can supply forged VRP, Router Key, or ASPA records (route
       hijacking or DoS).

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:server-port

       Points the connection at a non-RTR service: breaks the session or
       enables an on-path attack if the attacker listens on that port.

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:local-address

       Forces a different source address/interface; an address-family
       mismatch prevents the session from being established (DoS).

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:local-port

       A fixed source port number weakens TCP anti-spoofing; a used or
       privileged port number prevents the connection (DoS).

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:enabled

       'false' disables the session; without valid data, routes may be
       treated as Invalid (DoS) or accepted via insecure fallback
       (hijack).

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:preference

       Changes which cache is preferred, so the router may select a
       malicious cache server.

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:enable-authentication

       'false' disables session authentication (MD5, SSH, or TCP-AO); an
       on-path attacker can then modify, inject, or replay PDUs. MD5 is
       itself weak (see [RFC6151] and [RFC6952]).

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:authentication

       Changing or removing the credentials breaks the session (DoS) or
       downgrades it to an unprotected, tamperable one.

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:vrp-limit

       A very large 'max-number' lets a cache exhaust router memory; a
       very small 'max-number' or 'threshold-percentage' triggers discard
       or session teardown even under normal load, leaving incomplete
       validation data. Both are DoS vectors.

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:aspa-limit

       Same as 'vrp-limit' for ASPA records: memory exhaustion with a
       very large 'max-number', or disruption of ASPA-based leak
       filtering with a very small one.

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:protocol-data

       These writable timers ('refresh-interval', 'retry-interval',
       'expire-interval', 'hold-interval', 'preferred-protocol-version')
       override the cache's values: very small intervals cause excessive
       polling, retry loops, or premature teardown (DoS amplification);
       very large intervals keep stale or withdrawn data in use and delay
       detection of hijacks.

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:reconnect-interval

       A very small value causes reconnect loops and repeated full re-
       synchronizations; a very large value delays recovery. Both
       degrade availability (DoS).

Some of the readable data nodes in these YANG modules may be considered sensitive or vulnerable in some network environments. It is thus important to control read access (e.g., via get, get-config, or notification) to these data nodes. Specifically, the following subtrees and data nodes have particular sensitivities/vulnerabilities:

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:session-state

       Discloses sync state and flap behavior, which helps time attacks
       on the session.

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:statistics

       Reveals how many prefixes are RPKI-valid, i.e., which address
       space is protected (and, by omission, which is not).

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:connection-data

       Discloses polling cadence and recent failures, allowing attacks to
       be timed with synchronization windows.

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:protocol-data

       Discloses negotiated version, session ID, serials, and derived
       timers, revealing refresh patterns.

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:pdu-counters

       Reveals RTR protocol activity, which can expose partial or failed
       synchronizations. Such information may be misused to infer
       reputation claims against an operator.

rpki-rtr:rpki-rtr/rpki-rtr:sessions/rpki-rtr:session/rpki-rtr:error-pdu-counters

       Reveals which protocol errors occur, which can be used by
       unauthorized entities to calibrate forged PDUs.

rt:routing/rpki-table:vrp-tables/rpki-table:vrp-table

       Exposes the full validated-ROA set (protected vs. unprotected
       prefixes); repeated full reads of large tables also consume device
       resources.

rt:routing/rpki-table:router-key-tables/rpki-table:router-key-table

       Exposes BGPsec keys and which ASes/routers are BGPsec-enabled.
       Revealing such information to unauthorized entities may be misused
       to mount attacks against these routers.

rt:routing/rpki-table:aspa-tables/rpki-table:aspa-table

       Exposes provider/customer relationships, which are business
       sensitive and help plan route leaks.

There are no particularly sensitive RPC or action operations.

These YANG modules use groupings from other YANG modules that define nodes that may be considered sensitive or vulnerable in network environments; the 'authentication' choice reuses 'ssh-client-grouping' {{RFC9644}} and key chains {{RFC8177}}. Refer to the Security Considerations of {{RFC9644}} and {{RFC8177}}.

The "ietf-rpki-rtr" module supports MD5 to accommodate the installed router base. MD5 suffers from the security weaknesses discussed in {{Section 2 of RFC6151}} and {{Section 2.1 of RFC6952}}.

# IANA Considerations
{: #iana-considerations}

## YANG Module Registration
{: #yang-module-registry}

IANA is requested to register the following URIs in the "ns" registry within the "IETF XML Registry" group {{RFC3688}}:

~~~ ascii-art
   URI: urn:ietf:params:xml:ns:yang:ietf-rpki-rtr
   Registrant Contact: The IESG.
   XML: N/A; the requested URI is an XML namespace

   URI: urn:ietf:params:xml:ns:yang:ietf-rpki-table
   Registrant Contact: The IESG.
   XML: N/A; the requested URI is an XML namespace

   URI: urn:ietf:params:xml:ns:yang:iana-rpki-pdu
   Registrant Contact: The IESG.
   XML: N/A; the requested URI is an XML namespace.

   URI: urn:ietf:params:xml:ns:yang:iana-rpki-error
   Registrant Contact: The IESG.
   XML: N/A; the requested URI is an XML namespace.
~~~

IANA is requested to register the following YANG modules in the "YANG Module Names" registry {{RFC6020}} within the "YANG Parameters" registry group:

~~~ ascii-art
   Name: ietf-rpki-rtr
   Maintained by IANA? N
   Namespace: urn:ietf:params:xml:ns:yang:ietf-rpki-rtr
   Prefix: rpki-rtr
   Reference: RFC XXXX

   Name: ietf-rpki-table
   Maintained by IANA? N
   Namespace: urn:ietf:params:xml:ns:yang:ietf-rpki-table
   Prefix: rpki-table
   Reference: RFC XXXX

   Name: iana-rpki-pdu
   Maintained by IANA? Y
   Namespace: urn:ietf:params:xml:ns:yang:iana-rpki-pdu
   Prefix: rpki-pdu
   Reference: RFC XXXX

   Name: iana-rpki-error
   Maintained by IANA? Y
   Namespace: urn:ietf:params:xml:ns:yang:iana-rpki-error
   Prefix: rpki-error
   Reference: RFC XXXX
~~~

## IANA-Maintained YANG Modules Maintenance
{: #iana-module-maintenance}

### PDU Type YANG Module
{: #iana-pdu-type-module-maintenance}

This document defines the initial version of the IANA-maintained "iana-rpki-pdu" YANG module. The most recent version of the YANG module is available from the "YANG Parameters" registry group {{IANA-YANG-PARAMETERS}}.

IANA is requested to add this note to the "iana-rpki-pdu" entry in the "YANG Module Names" registry:

> New values must not be directly added to the "iana-rpki-pdu" YANG
> module. They must instead be added to the "rpki-rtr-pdu"
>  registry.

IANA is requested to add this note to the "rpki-rtr-pdu" registry:

> When this registry is modified, the YANG module "iana-rpki-pdu" <https://www.iana.org/assignments/iana-rpki-pdu> must be updated as defined in RFC XXXX.

When a value is added to the "rpki-rtr-pdu" registry, a new "enum" statement must be added to the "iana-rpki-pdu" YANG module. The "enum" statement, and the substatements thereof, should be defined as follows:

- "enum": Replicates the description from the registry in lowercase with all spaces replaced with '-'.
- "value": Contains the decimal value of the IANA-assigned value.
- "status": Is included only if a registration has been deprecated or obsoleted. IANA "deprecated" maps to YANG status "deprecated", and IANA "obsolete" maps to YANG status "obsolete".
- "description": Replicates the description from the registry.

### Error Type YANG Module
{: #iana-error-type-module-maintenance}

This document defines the initial version of the IANA-maintained "iana-rpki-error" YANG module. The most recent version of the YANG module is available from the "YANG Parameters" registry group {{IANA-YANG-PARAMETERS}}.

IANA is requested to add this note to the "iana-rpki-error" entry in the "YANG Module Names" registry:

> New values must not be directly added to the "iana-rpki-error" YANG
> module. They must instead be added to the "rpki-rtr-error"
> registry.

IANA is requested to add this note to the "rpki-rtr-error" registry:

> When this registry is modified, the YANG module "iana-rpki-error" <https://www.iana.org/assignments/iana-rpki-error> must be updated as defined in RFC XXXX.

When a value is added to the "rpki-rtr-error" registry, a new "enum" statement must be added to the "iana-rpki-error" YANG module. The "enum" statement, and the substatements thereof, should be defined as follows:

- "enum": Replicates the description from the registry in lowercase with all spaces replaced with '-'.
- "value": Contains the decimal value of the IANA-assigned value.
- "status": Is included only if a registration has been deprecated or obsoleted. IANA "deprecated" maps to YANG status "deprecated", and IANA "obsolete" maps to YANG status "obsolete".
- "description": Replicates the description from the registry.

--- back

# IANA-Maintained PDU Type YANG Module
{: #iana-pdu-type-module}

This YANG module mirrors the IANA "rpki-rtr-pdu" registry {{IANA-RPKI-PDU}}.

> Note to the RFC Editor: "RFC XXXX" in this YANG module must be replaced by RFC number assigned to this document and "RFC ZZZZ" with the RFC number assigned to {{I-D.ietf-sidrops-8210bis}}. Also, Please remove this appendix from the final RFC.

~~~ yang
module iana-rpki-pdu {
  yang-version 1.1;
  namespace "urn:ietf:params:xml:ns:yang:iana-rpki-pdu";
  prefix rpki-pdu;

  organization
    "Internet Assigned Numbers Authority (IANA)";
  contact
    "Internet Assigned Numbers Authority

     ICANN
     12025 Waterfront Drive, Suite 300
     Los Angeles, CA 90094

     Tel: +1 310 301 5800

     <mailto:iana@iana.org>";
  description
    "This module is maintained by IANA and exposes the IANA
     'rpki-rtr-pdu' registry as the enumerated type rpki-pdu-type.

     Copyright (c) 2026 IETF Trust and the persons
     identified as authors of the code. All rights reserved.

     Redistribution and use in source and binary forms, with or
     without modification, is permitted pursuant to, and subject to
     the license terms contained in, the Revised BSD License set
     forth in Section 4.c of the IETF Trust's Legal Provisions
     Relating to IETF Documents
     (https://trustee.ietf.org/license-info).

     All revisions of IETF and IANA published modules can be found
     at the YANG Parameters registry group
     (https://www.iana.org/assignments/yang-parameters).

     The initial version of this YANG module is created by RFC XXXX;
     see the RFC itself for full legal notices.

     The latest version of this YANG module is available at
     <https://www.iana.org/assignments/rpki#rpki-rtr-pdu>.";
  reference
    "IANA rpki-rtr-pdu (https://www.iana.org/assignments/rpki)";

  revision 2026-11-25 {
    description
      "Initial revision.";
    reference
      "RFC XXXX: A YANG Data Model for Resource Public Key
                 Infrastructure (RPKI) to Router Protocol";
  }

  typedef rpki-pdu-type {
    type enumeration {
      enum serial-notify {
        value 0;
        description
          "Serial Notify.";
      }
      enum serial-query {
        value 1;
        description
          "Serial Query.";
      }
      enum reset-query {
        value 2;
        description
          "Reset Query.";
      }
      enum cache-response {
        value 3;
        description
          "Cache Response.";
      }
      enum ipv4-prefix {
        value 4;
        description
          "IPv4 Prefix.";
      }
      enum ipv6-prefix {
        value 6;
        description
          "IPv6 Prefix.";
      }
      enum end-of-data {
        value 7;
        description
          "End of Data.";
      }
      enum cache-reset {
        value 8;
        description
          "Cache Reset.";
      }
      enum router-key {
        value 9;
        description
          "Router Key.";
      }
      enum error-report {
        value 10;
        description
          "Error Report.";
      }
      enum aspa {
        value 11;
        description
          "ASPA.";
      }
    }
    description
      "RPKI-RTR PDU type as registered in the IANA 'rpki-rtr-pdu'
       registry
       (https://www.iana.org/assignments/rpki#rpki-rtr-pdu).

       Unassigned and reserved numbers are intentionally omitted.";
  }
}

~~~
{: sourcecode-markers="true" sourcecode-name="iana-rpki-pdu@2026-11-25.yang"}

# IANA-Maintained Error Type YANG Module
{: #iana-error-type-module}

This YANG module mirrors the IANA "rpki-rtr-error" registry {{IANA-RPKI-ERROR}}.

> Note to the RFC Editor: "RFC XXXX" in this YANG module must be replaced by RFC number assigned to this document and "RFC ZZZZ" with the RFC number assigned to {{I-D.ietf-sidrops-8210bis}}. Also, Please remove this appendix from the final RFC.

~~~ yang
module iana-rpki-error {
  yang-version 1.1;
  namespace "urn:ietf:params:xml:ns:yang:iana-rpki-error";
  prefix rpki-error;

  organization
    "Internet Assigned Numbers Authority (IANA)";
  contact
    "Internet Assigned Numbers Authority

     ICANN
     12025 Waterfront Drive, Suite 300
     Los Angeles, CA 90094

     Tel: +1 310 301 5800

     <mailto:iana@iana.org>";
  description
    "This module is maintained by IANA and exposes the IANA
     'rpki-rtr-error' registry as the enumerated type
     rpki-error-type.

     Copyright (c) 2026 IETF Trust and the persons
     identified as authors of the code. All rights reserved.

     Redistribution and use in source and binary forms, with or
     without modification, is permitted pursuant to, and subject to
     the license terms contained in, the Revised BSD License set
     forth in Section 4.c of the IETF Trust's Legal Provisions
     Relating to IETF Documents
     (https://trustee.ietf.org/license-info).

     All revisions of IETF and IANA published modules can be found
     at the YANG Parameters registry group
     (https://www.iana.org/assignments/yang-parameters).

     The initial version of this YANG module is created by RFC XXXX;
     see the RFC itself for full legal notices.

     The latest version of this YANG module is available at
     <https://www.iana.org/assignments/rpki#rpki-rtr-error>.";
  reference
    "IANA rpki-rtr-error (https://www.iana.org/assignments/rpki)";

  revision 2026-11-25 {
    description
      "Initial revision.";
    reference
      "RFC XXXX: A YANG Data Model for Resource Public Key
                 Infrastructure (RPKI) to Router Protocol";
  }

  typedef rpki-error-type {
    type enumeration {
      enum corrupt-data {
        value 0;
        description
          "Corrupt Data.";
      }
      enum internal-error {
        value 1;
        description
          "Internal Error.";
      }
      enum no-data-available {
        value 2;
        description
          "No Data Available.";
      }
      enum invalid-request {
        value 3;
        description
          "Invalid Request.";
      }
      enum unsupported-protocol-version {
        value 4;
        description
          "Unsupported Protocol Version.";
      }
      enum unsupported-pdu-type {
        value 5;
        description
          "Unsupported PDU Type.";
      }
      enum withdrawal-unknown-record {
        value 6;
        description
          "Withdrawal of Unknown Record.";
      }
      enum duplicate-announcement-received {
        value 7;
        description
          "Duplicate Announcement Received.";
      }
      enum unexpected-protocol-version {
        value 8;
        description
          "Unexpected Protocol Version.";
      }
      enum aspa-provider-list-error {
        value 9;
        description
          "ASPA Provider List Error.";
      }
      enum transport-failure {
        value 10;
        description
          "Transport Failure.";
      }
      enum ordering-error {
        value 11;
        description
          "Ordering Error.";
      }
      enum cache-restart {
        value 12;
        description
          "Cache Restart.";
      }
      enum cache-shutdown {
        value 13;
        description
          "Cache Shutdown.";
      }
    }
    description
      "RPKI-RTR Error type as registered in the IANA 'rpki-rtr-error'
       registry
       (https://www.iana.org/assignments/rpki#rpki-rtr-error).

       Values 0-8 are assigned by IANA (RFC 6810 / RFC 8210). Values
       9-13 are assigned by RFC ZZZZ and are not yet
       registered in the IANA registry.

       Unassigned and reserved numbers are intentionally omitted.";
  }
}

~~~
{: sourcecode-markers="true" sourcecode-name="iana-rpki-error@2026-11-25.yang"}

# Full Tree of RPKI to Router YANG Module
{: #rtr-full-tree}

~~~ ascii-art
module: ietf-rpki-rtr
  augment /rt:routing/rt:control-plane-protocols
            /rt:control-plane-protocol:
    +--rw rpki-rtr
       +--rw sessions
          +--rw session* [server-key]
             +--rw server-key               leafref
             +--rw server-address           inet:ip-address
             +--rw server-port?             inet:port-number
             +--rw local-address?           union
             +--rw local-port?              inet:port-number
             +--rw enabled?                 boolean
             +--rw preference?              uint32
             +--rw server-description?      string
             +--rw reconnect-interval?      uint32
             +--ro session-state?           enumeration
             +--rw enable-authentication?   boolean
             +--rw authentication
             |  +--rw (option)?
             |     +--:(md5)
             |     |  +--rw md5-password?   ianach:crypt-hash
             |     +--:(ssh)
             |     |  +--rw client-identity
             |     |  |  +--rw username?  string
             |     |  |  +--rw public-key!
             |     |  |                   {client-ident-publickey}?
             |     |  |  +--rw password!
             |     |  |                   {client-ident-password}?
             |     |  |  +--rw hostbased!
             |     |  |                   {client-ident-hostbased}?
             |     |  |  +--rw none?      empty {client-ident-none}?
             |     |  |  +--rw certificate!
             |     |  |                   {sshcmn:ssh-x509-certs}?
             |     |  +--rw server-authentication
             |     |  |  +--rw ssh-host-keys!
             |     |  |  +--rw ca-certs!  {sshcmn:ssh-x509-certs}?
             |     |  |  +--rw ee-certs!  {sshcmn:ssh-x509-certs}?
             |     |  +--rw transport-params
             |     |  |                 {sshcmn:transport-params}?
             |     |  +--rw keepalives!   {ssh-client-keepalives}?
             |     |     +--rw max-wait?       uint16
             |     |     +--rw max-attempts?   uint8
             |     +--:(tcp-ao-keychain)
             |        +--rw keychain-name?  key-chain:key-chain-ref
             +--rw vrp-limit
             |  +--rw max-number?              uint64
             |  +--rw threshold-percentage?    rt-types:percentage
             |  +--rw over-threshold-action?   identityref
             +--rw aspa-limit {aspa}?
             |  +--rw max-number?              uint64
             |  +--rw threshold-percentage?    rt-types:percentage
             |  +--rw over-threshold-action?   identityref
             +--ro statistics
             |  +--ro total-vrp-records?  yang:zero-based-counter64
             |  +--ro ipv4-vrp-records?   yang:zero-based-counter64
             |  +--ro ipv6-vrp-records?   yang:zero-based-counter64
             |  +--ro router-key-records? yang:zero-based-counter64
             |  |                         {router-key}?
             |  +--ro aspa-records?       yang:zero-based-counter64
             |  |                         {aspa}?
             |  +--ro in-total-messages?  yang:zero-based-counter64
             |  +--ro out-total-messages? yang:zero-based-counter64
             |  +--ro discontinuity-time? yang:date-and-time
             +--ro connection-data
             |  +--ro flaps?                       uint32
             |  +--ro last-session-up-down?        yang:date-and-time
             |  +--ro last-update-sync?            yang:date-and-time
             |  +--ro last-full-sync?              yang:date-and-time
             |  +--ro last-serial-query?           yang:date-and-time
             |  +--ro last-reset-query?            yang:date-and-time
             |  +--ro last-eod-received?           yang:date-and-time
             |  +--ro last-config-change?          yang:date-and-time
             |  +--ro last-error?                  yang:date-and-time
             |  +--ro last-connection-error?       yang:date-and-time
             |  +--ro last-connection?             yang:date-and-time
             |  +--ro error-reason?                string
             +--rw protocol-data
             |  +--rw preferred-protocol-version?  uint8
             |  +--rw refresh-interval?            uint32
             |  +--rw retry-interval?              uint32
             |  +--rw expire-interval?             uint32
             |  +--rw hold-interval?               uint32
             |  +--ro protocol-version?            uint8
             |  +--ro refresh-time?                yang:date-and-time
             |  +--ro response-time?               yang:date-and-time
             |  +--ro record-lifetime?             yang:date-and-time
             |  +--ro hold-time?                   yang:date-and-time
             |  +--ro session-id?                  uint16
             |  +--ro serial-full?                 uint32
             |  +--ro serial-incremental?          uint32
             +--ro pdu-counters
             |  +--ro pdu-counter* [pdu]
             |  |  +--ro pdu        rpki-pdu:rpki-pdu-type
             |  |  +--ro counter?   yang:zero-based-counter64
             |  +--ro discontinuity-time? yang:date-and-time
             +--ro error-pdu-counters
                +--ro error-pdu-counter* [error]
                |  +--ro error      rpki-error:rpki-error-type
                |  +--ro counter?   yang:zero-based-counter64
                +--ro discontinuity-time?   yang:date-and-time
~~~

# Full Tree of RPKI Table YANG Module
{: #rpki-table-full-tree}

~~~ ascii-art
module: ietf-rpki-table
  augment /rt:routing:
    +--ro vrp-tables
    |  +--ro vrp-table* [name]
    |     +--ro name                      string
    |     +--ro ccr-roapayloadstate-hash? ccr-hash {rpki-rtr:ccr}?
    |     +--ro ipv4
    |     |  +--ro vrps
    |     |  |  +--ro vrp* [prefix max-len asn source]
    |     |  |     +--ro prefix       inet:ipv4-prefix
    |     |  |     +--ro max-len      ipv4-prefix-length
    |     |  |     +--ro asn          inet:as-number
    |     |  |     +--ro source       union
    |     |  +--ro total-records?     yang:gauge32
    |     |  +--ro records-added?     yang:counter64
    |     |  +--ro records-deleted?   yang:counter64
    |     |  +--ro discontinuity-time? yang:date-and-time
    |     +--ro ipv6
    |        +--ro vrps
    |        |  +--ro vrp* [prefix max-len asn source]
    |        |     +--ro prefix       inet:ipv6-prefix
    |        |     +--ro max-len      ipv6-prefix-length
    |        |     +--ro asn          inet:as-number
    |        |     +--ro source       union
    |        +--ro total-records?     yang:gauge32
    |        +--ro records-added?     yang:counter64
    |        +--ro records-deleted?   yang:counter64
    |        +--ro discontinuity-time? yang:date-and-time
    +--ro router-key-tables {rpki-rtr:router-key}?
    |  +--ro router-key-table* [name]
    |     +--ro name                     string
    |     +--ro ccr-routerkeystate-hash? ccr-hash {rpki-rtr:ccr}?
    |     +--ro router-key* [ski asn key source]
    |        +--ro ski            subject-key-id
    |        +--ro asn            inet:as-number
    |        +--ro key            binary
    |        +--ro source         union
    +--ro aspa-tables {rpki-rtr:aspa}?
       +--ro aspa-table* [name]
          +--ro name                       string
          +--ro ccr-aspapayloadstate-hash? ccr-hash {rpki-rtr:ccr}?
          +--ro aspa* [customer-asn source]
             +--ro customer-asn        inet:as-number
             +--ro source              union
             +--ro provider-asn*
                +--ro asn     inet:as-number
~~~

# Usage Examples
{: #usage-examples}

This appendix provides a few non-exhaustive usage examples for the YANG modules defined in this document. The examples use IP addresses, prefixes, and Autonomous System Numbers reserved for documentation purposes ({{RFC5737}}, {{RFC3849}}, and {{RFC5398}}, respectively) and therefore MUST NOT be used in production deployments.

Some long lines in the XML examples are folded as specified in {{Section 8 of RFC8792}}.

## RTR Session Configuration
{: #example-rtr-session-config}

The following example shows a minimal configuration for a single RTR session towards a cache server, using a documented IPv4 address as the server address.

~~~ xml
========== NOTE: '\\' line wrapping per RFC 8792 ==========

<routing xmlns="urn:ietf:params:xml:ns:yang:ietf-routing"
         xmlns:rpki-rtr="urn:ietf:params:xml:ns:yang:ietf-rpki-rtr">
  <control-plane-protocols>
    <control-plane-protocol>
      <type>rpki-rtr:rpki-rtr</type>
      <name>rpki-cache-1</name>
      <rpki-rtr xmlns="urn:ietf:params:xml:ns:yang:ietf-rpki-rtr">
        <sessions>
          <session>
            <server-key>192.0.2.1</server-key>
            <server-address>192.0.2.1</server-address>
            <server-port>323</server-port>
            <enabled>true</enabled>
            <preference>10</preference>
            <server-description>\
              \Primary RPKI cache\
            \</server-description>
            <reconnect-interval>1</reconnect-interval>
            <vrp-limit>
              <max-number>1000000</max-number>
              <threshold-percentage>90</threshold-percentage>
              <over-threshold-action>\
                \rpki-rtr:alert-only\
              \</over-threshold-action>
            </vrp-limit>
            <protocol-data>
              <preferred-protocol-version>\
                \1\
              \</preferred-protocol-version>
              <refresh-interval>3600</refresh-interval>
              <retry-interval>600</retry-interval>
              <expire-interval>7200</expire-interval>
            </protocol-data>
          </session>
        </sessions>
      </rpki-rtr>
    </control-plane-protocol>
  </control-plane-protocols>
</routing>
~~~
{: sourcecode-markers="false" sourcecode-name="rtr-session-config.xml"}

## VRP Table State
{: #example-vrp-table-state}

The following example shows a JSON snippet of the state data for a table of validated ROA payloads, mixing IPv4 and IPv6 prefixes as recommended by {{Section 3.12 of RFC9907}}.

~~~ json
{
  "ietf-rpki-table:vrp-tables": {
    "vrp-table": [
      {
        "name": "cache1",
        "ipv4": {
          "vrps": {
            "vrp": [
              {
                "prefix": "192.0.2.0/24",
                "max-len": 24,
                "asn": 64496,
                "source": "192.0.2.1"
              },
              {
                "prefix": "198.51.100.0/24",
                "max-len": 25,
                "asn": 64497,
                "source": "192.0.2.1"
              }
            ]
          },
          "total-records": 2,
          "records-added": "5",
          "records-deleted": "3",
          "discontinuity-time": "2026-06-01T00:00:00Z"
        },
        "ipv6": {
          "vrps": {
            "vrp": [
              {
                "prefix": "2001:db8:100::/48",
                "max-len": 48,
                "asn": 65536,
                "source": "2001:db8::1"
              }
            ]
          },
          "total-records": 1,
          "records-added": "1",
          "records-deleted": "0",
          "discontinuity-time": "2026-06-01T00:00:00Z"
        }
      }
    ]
  }
}
~~~
{: sourcecode-markers="false" sourcecode-name="vrp-table-state.json"}

## ASPA Table State
{: #example-aspa-table-state}

The following example shows an XML snippet of the state data for an ASPA table, using ASNs reserved for documentation as the customer and provider ASNs.

~~~ xml
<data xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <aspa-tables xmlns="urn:ietf:params:xml:ns:yang:ietf-rpki-table">
    <aspa-table>
      <name>cache1</name>
      <aspa>
        <customer-asn>64496</customer-asn>
        <source>192.0.2.1</source>
        <provider-asn>
          <asn>64497</asn>
        </provider-asn>
      </aspa>
    </aspa-table>
  </aspa-tables>
</data>
~~~
{: sourcecode-markers="false" sourcecode-name="aspa-table-state.xml"}

# Acknowledgments
{:numbered="false"}

The authors would like to thank Job Snijders, Santosh Kolenchery, Ebben Xavier Aries, Tapasee Ratna Goutam, Maria Matejka, and Haiyang Zhang for their review and discussion of this document.

Thanks to Per Andersson for the Yangdoctors Early review.

Thanks to Mohamed Boucadair for the AD review.

Thanks to Italo Busi for the RTGDIR review and Joel Halpern for the GENART review.
