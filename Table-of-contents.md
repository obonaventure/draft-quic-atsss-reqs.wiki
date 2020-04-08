Please provide a brief description for a proposed table of contents for the draft

Spencer is suggesting 

# Abstract
# Introduction
# What ATSSS is intended to do (in Release 16?)
(Spencer believes the scope of ATSSS is a lot more limited than "sharing bandwidth appropriately across multiple arbitrary paths", which is probably what's driving the people in QUIC who are worried about general multipath solutions)

(Markus: An important fact of ATSSS and Hybrid Access architecture is, that MP protocols are not implemented E2E, rather they are terminated between UE/RG and operator network. MPTCP in this respect is easy to handle, since it can be terminated/converted by a TCP proxy. (MP-)QUIC put the challenge that it is intended to work E2E, without any opportunity to intercept in between.
# How ATSSS uses MP-TCP
# What problems 3GPP is encountering using MP-TCP
Are any of these problems unique to 3GPP usage in ATSSS?