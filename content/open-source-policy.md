# Commonwealth of Virginia Open Source Policy
### Table of Contents
1. [Authority](https://github.com/Virginia-Digital-Service/github-guide/new/github-management-policy/content#authority)
2. [Introduction](https://github.com/Virginia-Digital-Service/github-guide/new/github-management-policy/content#2-introduction)
3. [Overview](https://github.com/Virginia-Digital-Service/github-guide/new/github-management-policy/content#3-overview)
4. [Scope](https://github.com/Virginia-Digital-Service/github-guide/new/github-management-policy/content#4-scope)
5. [Strategy](https://github.com/Virginia-Digital-Service/github-guide/new/github-management-policy/content#5-strategy)
6. [Benefits](https://github.com/Virginia-Digital-Service/github-guide/new/github-management-policy/content#6-benefits)
7. [Risks](https://github.com/Virginia-Digital-Service/github-guide/new/github-management-policy/content#7-risks)
8. [Exceptions and Exemptions](https://github.com/Virginia-Digital-Service/github-guide/new/github-management-policy/content#8-exceptions-and-exemptions)
9. Inbound
9.1 Adoption and Procurement
9.2 Custom Development and Contribution
10. Outbound
10.1 Community and Upstream Contributions
10.2 Licenses
10.3 Public Disclosure Repository Review
11. Recommended Practices
11.1 Appendix A: Acceptable List of Licenses
11.2 Appendix B: Inbound Review Checklist
11.3 Appendix C: Outbound Review Checklist
12. Future Changes
13. Acknowledgements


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

__Open Source Software Definition__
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
the agency’s systems or personnel; or an identifiable risk to agency mission, programs, or operations; or
* The Secretary of Administration or Chief Data Officer believes it is in the Commonwealth’s interest
to exempt sharing the source code. For excepted software, agencies must provide a brief narrative 
justification for each exception, with redactions as appropriate.
