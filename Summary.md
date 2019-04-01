## Introduction
CoAP is a Representational State Transfer style (RESTful) protocol developed for constrained devices that allows
interactions between clients and servers over the Internet. For simplicity, CoAP uses UDP as the transport protocol
by default. Since UDP does not implement end-to-end reliability but this may be required by the application, CoAP introduces optional application layer end-to-end acknowledgements (ACKs). By setting the confirmable (CON) flag in an outgoing CoAP message, an end-to-end ACK is requested from the destination node. If no ACK is received within the retransmission timeout (RTO) interval, a retransmission is initiated for the outstanding transaction.

## Contiki OS and the Cooja Simulator