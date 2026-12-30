# Commonwealth of Virginia Open Source Policy
<details>
<summary><h2>Table of Contents</h2></summary>

1. [Authority](#1-authority)
2. [Introduction](#2-introduction)
3. [Overview](#3-overview)
4. [Scope](#4-scope)
5. [Strategy](#5-strategy)
6. [Benefits](#6-benefits)
7. [Risks](#7-risks)
8. [Exceptions and Exemptions](#8-exceptions-and-exemptions)
9. [Inbound](#9-inbound)
    - [9.1 Adoption and Procurement](#91-adoption-and-procurement)
    - [9.2 Custom Development and Contribution](#92-custom-development-and-contribution)
10. [Outbound](#10-outbound)
    - [10.1 Community and Upstream Contributions](#101-community-and-upstream-contributions)
    - [10.2 Licenses](#102-licenses)
    - [10.3 Public Disclosure Repository Review](#103-public-disclosure-repository-review)
11. [Recommended Practices](#11-recommended-practices)
    - [Appendix A: Acceptable List of Licenses](#appendix-a-acceptable-list-of-licenses)
    - [Appendix B: Inbound Review Checklist](#appendix-b-inbound-review-checklist)
    - [Appendix C: Outbound Review Checklist](#appendix-c-outbound-review-checklist)
12. [Future Changes](#12-future-changes)
13. [Acknowledgements](#13-acknowledgements)

</details>

## 1. Authority
* [Code of Virginia, §2.2-2006](https://law.lis.virginia.gov/vacode/title2.2/partC/section2.2-2006/), 
definitions.
* [Code of Virginia, §2.2-2007](https://law.lis.virginia.gov/vacode/title2.2/chapter20.1/section2.2-2007/), 
powers of the CIO.
* [Code of Virginia, §2.2-2007.1](https://law.lis.virginia.gov/vacode/title2.2/chapter20.1/section2.2-2007.1/), 
additional duties of the CIO relating to information technology (IT) planning and budgeting.
* [Code of Virginia, § 2.2-2009](https://law.lis.virginia.gov/vacode/title2.2/chapter20.1/section2.2-2009/), 
additional duties of the CIO relating to security of government information.
* [Code of Virginia, § 2.2-2012](https://law.lis.virginia.gov/vacode/title2.2/chapter20.1/section2.2-2012/), 
additional powers and duties related to the procurement of IT.
* [Code of Virginia, § 2.2-203.2:4](https://law.lis.virginia.gov/vacode/title2.2/chapter2/section2.2-203.2:4/), 
responsibilities and definitions of the Chief Data Officer:
  1. Establish business rules, guidelines, and best practices for the use of data, 
  including open data, in the Commonwealth. Such rules, guidelines, and best practices 
  shall address, at a minimum, (i) the sharing of data between state, regional, and 
  local public entities and public institutions of higher education, and, when appropriate, 
  private entities; (ii) data storage; (iii) data security; (iv) privacy; 
  (v) compliance with federal law; (vi) the de-identification of data for research purposes; 
  and (vii) the appropriate access to and presentation of open data and datasets to the public;
  2. Assist state, regional, and local public entities, public institutions of higher education, 
  and employees thereof, with the application of the Government Data Collection and 
  Dissemination Practices Act ([§ 2.2-3800](https://law.lis.virginia.gov/vacode/2.2-3800/) et. seq.) 
  and understanding the applicability of federal laws governing privacy and access to data 
  to the data sharing practices of the Commonwealth;
* [Code of Virginia, § 2.2-2822](https://law.lis.virginia.gov/vacode/2.2-2822/), 
secretary of Admin (subject to approval by Gov) creates policies that can authorize 
state agencies to release all potentially copyrightable materials under 
the Creative Commons or Open Source Initiative licensing system, as appropriate
* [Code of Virginia, §2.2-603(F)](https://law.lis.virginia.gov/vacode/title2.2/chapter6/section2.2-603/), 
authority of agency directors, with respect to IT and data security and risk management.
* [Virginia Freedom of Information Act](https://law.lis.virginia.gov/vacodepopularnames/virginia-freedom-of-information-act/)

## 2. Introduction
The Virginia Digital Service (VDS) collaborates with agencies across the Commonwealth 
to strengthen the Commonwealth's digital capabilities, improve public service delivery, 
and build a modern government that better serves every Virginian. As part of this mission, 
this policy describes the acceptable use, development, and publishing of 
open source software (OSS) for all entities within the Commonwealth of Virginia (COVA).

## 3. Overview
This policy identifies the authorities under which an open source policy is enacted, 
the scope to which that policy applies, the benefits and risks of enacting (or not enacting) 
an open source policy, the considerations for inbound and outbound open source code, 
and recommended business practices for implementing an open source policy.

## 4. Scope
This policy applies to code created or modified by the Commonwealth, whether developed 
in-house by government staff or through contracts negotiated by the Commonwealth.

<strong><ins>Open Source Software Definition</strong></ins>

Open Source Software is source code that anyone can study, use, modify, and distribute, 
under Licenses that meet the Open Source Definition and are approved by the Open Source Initiative.

## 5. Strategy
This policy enacts authorities as defined above, implemented as business rules and 
recommendations. As an open source policy, this is a living document, and changes 
to this policy itself are handled via issues and pull requests in the GitHub repository.

## 6. Benefits
Open sourcing software includes the following benefits:
* Offer cost savings in software purchasing and maintenance.
* Enable transparency of implementation to support and enable modification.
* Achieve Interoperability and accessibility across systems through open standards.
* Inform direction through public input to maximize utility and usability for the community it serves.
* Facilitate early adoption to help keep the commonwealth abreast of emerging technology.

## 7. Risks
An open source approach can address the following challenges:
* __Reduce Duplicate Costs__ through stewarding and reusing existing software to reduce fragmentation and proliferation.
* __Reduce Duplicate Work__  through customization and enhancement of existing software.
* __Reduce Security Risks__ through broad peer review and iteration to improve quality and reliability, and remediate vulnerabilities.
* __Reduce Continuity Risks__ through minimizing vendor lock-in through flexibility and extensibility of solutions. 

## 8. Exceptions and Exemptions
Source code that should be excepted or exempted from the open source policy includes, but is not limited to:
* Source code is restricted by law or regulation, including—but not limited to—Export Administration Regulations, 
International Traffic in Arms Regulations (ITAR), Regulations of the Transportation Security Administration 
related to the protection of sensitive information, Federal laws and regulations governing the sharing of classified information.
* Source code primarily for use in national security systems, as defined in Section 11103 of title 40, USC; 
created by an agency or part of an agency that is an element of the intelligence community, as defined in 
section 3(4) of the National Security Act of 1947; or exempt under section 552(b) of title 5, USC 
(commonly known as the "Freedom of Information Act") or “The Virginia Freedom of Information Act”.
* Source code that when shared would create an identifiable risk to the stability, security, or integrity of 
the agency’s systems or personnel; or an identifiable risk to agency mission, programs, or operations.
* The Secretary of Administration or Chief Data Officer believes it is in the Commonwealth’s interest
to exempt sharing the source code. For excepted software, agencies must provide a brief narrative 
justification for each exception, with redactions as appropriate.

## 9. Inbound

<h3><ins>9.1 Adoption and Procurement</ins></h3>

Agencies shall use OSS when it meets business, architectural, security, licensing, operational, and lifecycle requirements.
At minimum, OSS must meet these five (5) conditions to be reviewed:
1. The software must be free to use.
2. The source code of the software must be publicly available on the Internet.
3. The license to use the software must be approved by the Open Source Initiative and/or listed in [Appendix A: Pre-Screened Open Source Licenses](#appendix-a-acceptable-list-of-licenses).
4. The user is not required to agree to terms or conditions prior to the download, or the agency’s legal or procurement office has approved those terms.
5. The software adheres to inbound review processes as defined by the Virginia IT Agency and the Virginia Digital Service (See [Appendix B](#appendix-b-inbound-review-checklist)).

Agencies shall obtain OSS only from trusted sources.

<h3><ins>9.2 Custom Development and Contribution</ins></h3>

Government employees may contribute to existing OSS projects (including being the primary maintainer) 
as part of their official duties, so long as they consult with their supervisor first to ensure a 
common-sense approach for contributions that preserve Operations Security (OPSEC) and 
further the Government's interests. 

Contractors may contribute to OSS projects at government expense when the government task monitor 
authorizes such activity as being in the Government’s interest, subject to the scope and provisions of the contract.

Creating a separate, Commonwealth-specific version of any OSS project, for any reason, increases support risk 
and should be avoided whenever possible. Creating such a Commonwealth-specific fork creates risk by 
requiring separate maintenance, reducing access to software capabilities from the OSS community, 
and may require the agency to assume full management responsibility of the software’s source code, thereby increasing costs.

The Commonwealth encourages upstream contributions to OSS projects. Any improvements or new capabilities 
added to an OSS project whether it be code, commentary, bug reports, feature requests, 
or overall strategic direction should be contributed back to the upstream open source project 
via pull/merge request, in accordance with the processes used by that project.

## 10. Outbound

<h3><ins>10.1 Community and Upstream Contributions</ins></h3>

The Commonwealth encourages contributions to its own and upstream open source projects, 
whether it be code, commentary, bug reports, feature requests, or overall strategic direction.

<h3><ins>10.2 Licenses</ins></h3>

Refer to [Appendix A](#appendix-a-acceptable-list-of-licenses) for the acceptable list of licenses.

<h3><ins>10.3 Public Disclosure Repository Review</ins></h3>

Public repositories shall not contain:
* Credentials
* Secrets/API keys
* PII
* Confidential information
* Sensitive security information
* Production configuration
* Internal network information
* Non-public architecture information
* Agency-restricted data

For a complete review list, see [Appendix C](#appendix-c-outbound-review-checklist).

## 11. Recommended Practices
<h3><ins>Appendix A: Acceptable List of Licenses</ins></h3>

The following licenses have been pre-screened and do not introduce unacceptable legal, 
contractual, or intellectual-property risk to the Commonwealth.

| LICENSE | SPDX IDENTIFIER | PURPOSE | URL |
| --- | --- | --- | --- |
| GNU Affero General Public License v3.0 | AGPL-3.0 | Source Code | https://opensource.org/license/agpl-3-0 |
| GNU General Public License v3.0 | GPL-3.0 | Source Code | https://opensource.org/license/gpl-3-0 |
| Apache License 2.0 | Apache-2.0 | Source Code | https://opensource.org/license/apache-2-0 |
| BSD + Patent | BSD-2-Clause-Patent | Source Code | https://opensource.org/license/bsd-2-clause-patent |
| Eclipse Public License 2.0 | EPL-2.0 | Source Code | https://opensource.org/license/EPL-2.0 |
| Mozilla Public License 2.0 | MPL-2.0 | Source Code | https://opensource.org/license/MPL-2.0 |
| Creative Commons Attribution 4.0 | CC-BY-4.0 | Content | https://creativecommons.org/licenses/by/4.0/ |
| Creative Commons Attribution Share Alike 4.0 | CC-BY-SA-4.0 | Content | https://creativecommons.org/licenses/by-sa/4.0/ |
| Creative Commons Zero v1.0 | CC0-1.0 | Content | https://creativecommons.org/publicdomain/zero/1.0/ |


<h3><ins>Appendix B: Inbound Review Checklist</ins></h3>

(This section is currently a work in progress.)

<h3><ins>Appendix C: Outbound Review Checklist</ins></h3>

(This section is currently a work in progress.)

## 12. Future Changes
This policy is a living document, and changes to this policy in the future will be handled 
via issues and pull requests in the [Open Source Policy GitHub repository](https://github.com/Virginia-Digital-Service/github-guide/).

## 13. Acknowledgements
The Commonwealth of Virginia would like to thank the following agencies for 
their inspirational work in the use of Free/Open Source Software:
* [California Open Source Portal Policy](https://code.ca.gov/Handbook?Tab=2)
* [Centers for Medicare and Medicaid Services Technical Reference Architecture](https://security.cms.gov/policy-guidance/cms-technical-reference-architecture#open-source-software)
* [Cybersecurity and Infrastructure Security Agency Open Source Policy](https://github.com/cisagov/development-guide/blob/develop/open-source-policy/policy.md)
* [Department of Homeland Security Open Source Release Process](https://www.dhs.gov/scip)
* [M-16-12 Federal Source Code Policy](https://obamawhitehouse.archives.gov/sites/default/files/omb/memoranda/2016/m_16_21.pdf)
* [New York State Information Technology Policy](https://its.ny.gov/system/files/documents/2025/02/its-p19-005-open-source.pdf)
* [18F Open Source Policy](https://github.com/18F/open-source-policy/blob/master/policy.md)



