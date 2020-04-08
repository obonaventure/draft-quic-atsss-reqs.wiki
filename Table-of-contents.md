Please provide a brief description for a proposed table of contents for the draft

Spencer is suggesting 

Anna: added suggestions in Spencers TOC, marking them as such.

Andreas: added suggestions, marking them as such.
Ditto Stephen

# Abstract
# Introduction
(Stephen: I think the intro should include operator motivation and requirements for ATSSS. This probably covers some of the "What ATSSS is intended to do" section. The operator motivation is largely to have the ability to deliver the best possible user experience to the end customer by using both the fixed and mobile access networks. The requirements are driven by the two primary operator use cases: fixed hybrid access for the residential gateway and the nomadic mobile device. The main requirements are: failover, boosted throughput (i.e. topping up the operator's preferred access with capacity from the secondary access to achieve the desired throughput), and fast seamless handover for real time services)

# Concept and terminology (Addition suggested by Andreas)
(Andreas: start with terminology that defines terms later used, and the main concepts. Then we can go in the details of what Reliable 16 and Reliable 17 puts in following separate sections, which can be parts of what Anna proposed)
# High level overview of ATSSS (Addition suggested by Anna)
(Anna: I suggest to start with a high level overview of ATSSS and then go into the functionality in Release 16 and the target for Release 17. This high level overview may also be done as introductory text if we choose to make the Rel16, use of MPTCP and Rel17 parts subsections.)
# What ATSSS is intended to do (in Release 16?)
(Spencer believes the scope of ATSSS is a lot more limited than "sharing bandwidth appropriately across multiple arbitrary paths", which is probably what's driving the people in QUIC who are worried about general multipath solutions)

(Markus: An important fact of ATSSS and Hybrid Access architecture is, that MP protocols are not implemented E2E, rather they are terminated between UE/RG and operator network. MPTCP in this respect is easy to handle, since it can be terminated/converted by a TCP proxy. (MP-)QUIC put the challenge that it is intended to work E2E, without any opportunity to intercept in between.
# ATSSS Requirements
(Andreas: Here can be the list of requirements that are analysed based on the Concept and ATSSS architecture.)
# How ATSSS uses MP-TCP
(Anna: I assume this should still refer to Release 16. I suggest to make this clear in the title or it could be a subsection of the one above.)

(Stephen: Somewhere we need to cover the fact that ATSSS has two multipath delivery frameworks: MPTCP and ATSSS-LL. Rel 17 is trying to identify a solution that covers use cases that cannot be satisfied by either of these frameworks)
# What ATSSS extensions are targeted in Release 17 (Addition suggested by Anna)
# What problems 3GPP is encountering using MP-TCP
Are any of these problems unique to 3GPP usage in ATSSS?
(Anna: Perhaps phrase title as limitations rather than problems.)
(Anna: This should be tied to the target for Release 17 and the requirements that poses.)