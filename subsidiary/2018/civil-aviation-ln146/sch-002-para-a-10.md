# SECOND SCHEDULE Regulation 49(a), para_a_10
(a) those Mode S DATA packets that have been transmitted to the peer XDCE shall be removed from the window;
(b) those Mode S DATA packets that are not transmitted to the peer XDCE but are contained in an M-bit sequence for which some packets have been transmitted shall be deleted from the queue of DATA packets awaiting transmission;
(c) those Mode S DATA packets received from the peer XDCE that are part of an incomplete M-bit sequence shall be discarded;
(d) the lower window edge shall be set to 0 and the next packet sent shall have a sequence number (PS) of 0;
(e) any outstanding Mode S INTERRUPT packets to or from the peer XDCE shall be left unconfirmed;
(f) any Mode S INTERRUPT packet awaiting transfer shall be discarded;
(g) data packets awaiting transfer shall not be discarded (unless they are part of a partially transferred M-bit sequence); and
(h) the transition to d1 shall also include a transition to i1, j1, f 1 and g1.
