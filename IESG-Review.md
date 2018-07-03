[TODO](#todo)

[DONE](#done)
* [EKR](#eric-rescorla)
* [AR](#adam-roach)
* [BC](#ben-campbell)
* [MK](#mirja-kuhlewind)
* [KM](#kathleen-moriarty)

# TODO

\-\-

-------------------------------------------------------------------------

# Done

## Eric Rescorla

_Note: see [thread in mailing list](https://mailarchive.ietf.org/arch/browse/core/?gbt=1&index=Xpkw4Tbc5XkP5Cusu23o0pGOH48) for answer to this review following v-11 update (archived at: https://mailarchive.ietf.org/arch/msg/core/Xpkw4Tbc5XkP5Cusu23o0pGOH48). The following answer adds link to sections and is valid for v-13_


https://mozphab-ietf.devsvcdev.mozaws.net/D3075

DISCUSS
My overall concern with this document is that I am unable to evaluate
the security properties of the system. I have described a number of
issues below, but the basic problem is that this sort of partial
protection is extremely hard to reason about and the security
considerations do not do an adequate job of evaluating the impact of
proxies modifying these values. I am similarly concerned about the
HTTP mapping and link section which seems extremely sketchy and has
essentially no security analysis, and yet potentially have a lot
of landmines.

_FIX_: [Appendix D](https://core-wg.github.io/oscoap/draft-ietf-core-object-security.html#rfc.appendix.D) added + answer to Martin Thomson ( [mailing list](https://mailarchive.ietf.org/arch/msg/ietf/euaPYDi9_8wckTB6nXredU88oyI) and [wiki](https://github.com/core-wg/oscoap/wiki/Other-Reviews) )

----

At minimum, this document needs to walk through the implications
of modifications by the proxy to every unprotected field in
the pure CoAP context as well as the HTTP context (if you want
to retain that binding).

_ANSWER_: [Appendix D](https://core-wg.github.io/oscoap/draft-ietf-core-object-security.html#rfc.appendix.D) walks through the unprotected CoAP headers and the
role of the HTTP headers.

_Done_ 


---------------------------------------------------


>    are given in Appendix A.  OSCORE does not depend on underlying
>    layers, and can be used anywhere where CoAP or HTTP can be used,
>    including non-IP transports (e.g., [I-D.bormann-6lo-coap-802-15-ie]).
   
IMPORTANT: This document claims to be applicable to protocols other
than COAP, in particular HTTP. Has this been reviewed by the HTTP
working group? Martin Thomson's review suggests that this is out of
step with HTTP practice.

_ANSWER_: No, prior to Martin’s review we did not have an HTTP expert review so
we are grateful for his review.

_Done_

-------------------------------------------------------------------------

>    IDs MUST be long uniformly random distributed byte strings such that
>    the probability of collisions is negligible.

IMPORTANT: I don't understand how this paragraph and the previous
paragraph interact. You say that the maximum length is 7 octets in the
previous paragraph, which I don't think qualifies as "long".

_FIX_: The WG did not confirm interest in random IDs so we dropped that and
rewrote this text accordingly.

_Done_

-------------------------------------------------------------------------


                     |   1 | If-Match        | x |   |
                     |   3 | Uri-Host        |   | x |
                     |   4 | ETag            | x |   |

IMPORTANT: Why do you think that it's not important to have integrity protection for Uri-Host and Uri-port?

_FIX_: Describe consequence in "Unprotected Header Section" + sub-section for how to process these options specifically added [Section 4.1.3.2](https://core-wg.github.io/oscoap/draft-ietf-core-object-security.html#uri-host)

_Done_

-------------------------------------------------------------------------


>    Outer option message fields (Class U or I) are used to support proxy
>    operations.

IMPORTANT: This seems problematic because the proxy cannot verify class I fields.

_ANSWER_: class I fields are not intended to verify proxy operations but to allow proxies to read end-to-end integrity protected messages.

_FIX_:  Change "support" to "enable". Clarify in [Appendix D.1](https://core-wg.github.io/oscoap/draft-ietf-core-object-security.html#supp-proxy-op)

_Done_

-------------------------------------------------------------------------

>    layer only, and not the Messaging Layer (Section 2 of [RFC7252]), so
>    fields such as Type and Message ID are not protected with OSCORE.
   
IMPORTANT: This seems extremely hard to reason about. What are the
implications of the proxy being able to change these?

_ANSWER_: These are UDP binding parameters which a proxy is entitled to change
so cannot be integrity protected end-to-end. 

_FIX_: Discussed in the new [Appendix D.4](https://core-wg.github.io/oscoap/draft-ietf-core-object-security.html#rfc.appendix.D.4)

_Done_

-------------------------------------------------------------------------

>    o  request_piv: contains the value of the 'Partial IV' in the COSE
>       object of the request (see Section 5).


IMPORTANT: I think what I am getting here is that the request_piv is
used to verify that the request and response match. However, I do not
see this explicitly stated anywhere, and it's not clear to me how the
client is supposed to recover the request_piv and the text is pretty
unclear here? Is the external_aad carried somewhere in the message? Am
I supposed to reconstruct it from the message id?

_ANSWER_:  request_piv is included in the aad and stored by client 

_FIX_: clarify in [Section 8](https://core-wg.github.io/oscoap/draft-ietf-core-object-security.html#rfc.section.8) (second paragraph) that request_piv is stored by the client

_Done_

-------------------------------------------------------------------------

>    For responses, the message binding guarantees that a response is not
>    older than its request.  For responses without Observe, this gives
   
IMPORTANT: I am not sure that this is true. What happens of the
counterparty lies? What is your threat model?

_ANSWER_: The client and server are assumed to be honest. This mechanism is
intended to address attacks from other parties. 

_FIX_: Clarify in [Appendix D.1](https://core-wg.github.io/oscoap/draft-ietf-core-object-security.html#rfc.appendix.D.1) third paragaph

_Done_

-------------------------------------------------------------------------

>    An extension of OSCORE may also be used to protect group
>    communication for CoAP [I-D.tiloca-core-multicast-oscoap].  The use
>    of OSCORE does not affect the URI scheme and OSCORE can therefore be
>    used with any URI scheme defined for CoAP or HTTP.  The application
>    decides the conditions for which OSCORE is required.

This is pretty surprising to just drop in here. Multicast has totally different
security properties from non-multicast.

_FIX_: Remove

_Done_

-------------------------------------------------------------------------

>    but is also able to eavesdrop on, or manipulate any part of the
>    message payload and metadata, in transit between the endpoints.  The
>    proxy can also inject, delete, or reorder packets since they are no

Nit: you want
"eavesdrop on, or manipulate any part of, the message payload and metadata in transit"

I.e., move the second comma

_Done_

-------------------------------------------------------------------------


>    the endpoints, and those are therefore processed as defined in
>    [RFC7252].  Additionally, since the message formats for CoAP over
>    unreliable transport [RFC7252] and for CoAP over reliable transport

Nit: "OSCORE protects neither .... nor...."

_Done_

-------------------------------------------------------------------------

                         

>       Salt.  Length is determined by the AEAD Algorithm.  Its value is
>       immutable once the security context is established.

Nit: you might just say above or below this list that all the values are immutable,

_Done_

-------------------------------------------------------------------------

>    different operations.  One mechanism enabling this is specified in
>    [I-D.ietf-core-echo-request-tag].

Is this a security condition?

_FIX_ : This information is redundant and removed, since that draft updates
RFC7959, which is referenced in the previous paragraph.

_Done_

-------------------------------------------------------------------------


>       of [RFC7252], where the delta is the difference to the previously
>       included class I option.

Is the delta here the previously included Class I option or the previously included instance of the same option, as it appears to say in S 3.1.

_FIX_: Instance

_Done_

-------------------------------------------------------------------------

>          compressed COSE object.  The values n = 6 and n = 7 are
>          reserved.

How can Partial IV not be present? it's the sequence number. Is the answer that it is the 0 value?

_ANSWER_: Partial IV is omitted from the response.

_FIX_: Clarify in [Section 5.2](https://core-wg.github.io/oscoap/draft-ietf-core-object-security.html#rfc.section.5.2) (see 3rd paragraph)

_Done_

-------------------------------------------------------------------------


>    response.  The server therefore needs to store the kid and Partial IV
>    of the request until all responses have been sent.

It was my understanding that the kid was needed to look up the key. Why are kid substitution attacks an issue?

_ANSWER_: As is stated in the preceding sentence: "OSCORE binds responses to the requests by including the kid and Partial IV of the request in the AAD of the response." The kid has multiple uses.

_Done_

-------------------------------------------------------------------------


>    The maximum Sender Sequence Number is algorithm dependent (see
>    Section 11), and no greater than 2^40 - 1.  If the Sender Sequence
>    Number exceeds the maximum, the endpoint MUST NOT process any more

If you take my suggestion about removing senderID from the nonce you will be able to relax this.

_ANSWER_: Yes, that is an alternative, but there seems to be no
need for more messages.

_Done_

-------------------------------------------------------------------------

>    After boot, an endpoint MAY reject to use existing security contexts
>    from before it booted and MAY establish a new security context with

Nit: this is ungrammatical

_Done_

------------------------------------------------------------------------

>        included in the message.  If the AEAD nonce from the request was
>        used, the Partial IV MUST NOT be included in the message.

IMPORTANT: You are now violating the invariant of using the same nonce twice. That's fine in this case, because you have per-sender keys but it demonstrates that it is unnecessary to encode the sender_id in the nonce field.

_ANSWER_: The use of sender_id in the nonce is to handle notifications and client-server role change with the same construction as is analysed in the new [Appendix D.3](https://core-wg.github.io/oscoap/draft-ietf-core-object-security.html#rfc.appendix.D.3)

_FIX_: [Appendix D.3](https://core-wg.github.io/oscoap/draft-ietf-core-object-security.html#rfc.appendix.D.3)

_Done_

-------------------------------------------------------------------------


>    Security level here means that an attacker can recover one of the m
>    keys with complexity 2^(k + n) / m.  Protection against such attacks
>    can be provided by increasing the size of the keys or the entropy of

This paragraph is extremely hard to follow but I am not persuaded that it is correct. Do you have a citation for the claim that you can add the key entropy and the nonce entropy like this.

_ANSWER_: The reference is: McGrew, D. and S. Fluhrer, "Attacks on Encryption of
Redundant Plaintext and Implications on Internet Security", 2010. But on
second thought, we removed this data point since that is just one attack
and it can give the impression that the is a guaranteed security level.

-------------------------------------------------------------------------

>    style of padding means that all values need to be padded.  Similar
>    arguments apply to other message fields such as resource names.

The PKCS#7 padding scheme at minimum has potential timing channels

_FIX_: Remove padding discussion. More general text (see last paragraph of [Section 12.8](https://core-wg.github.io/oscoap/draft-ietf-core-object-security.html#privacy-considerations) ).

_Done_

-------------------------------------------------------------------------


>    The server verifies that the Partial IV has not been received before.
>    The client verifies that the response is bound to the request.

How does the client verify this

_ANSWER_: If ciphertext decrypts, the request PIV has been used in the
external_aad by the server. Again, binding here means protecting against
other parties besides client and server.

---------------------------------------------------------------------------

>        Partial IV (in network byte order) with zeroes to exactly nonce
>        length - 6 bytes,
       
IMPORTANT: I don't understand the reason for this construction. You
already require that the key be derived via HKDF from the |master key|
and |sender ID| therefore, it is not necessarily to separately encode
the sender ID in the nonce. This would ordinarily not be a large
issue, but as it requires very extreme restrictions on the sender ID
(and essentially precludes random sender IDs) I believe it is worth
considering changing, but it's ultimately a WG decision, hence not
in my discuss.

_FIX_: The construction is to address the additional case of client and
server changing roles as well as omitting nonce in simple responses, as is
analysed in [Appendix D.3](https://core-wg.github.io/oscoap/draft-ietf-core-object-security.html#rfc.appendix.D.3).

_Done_

-------------------------------------------------------------------------

## Adam Roach

Edit: Thank you for addressing my DISCUSS and comments.

I continue to support EKR's DISCUSS and Martin Thomson's list of issues .

***

Old:

I support EKR's DISCUSS.

Martin Thompson raises a number of fairly important points in his review (see
). I
recognize that many of these are fundamental to the design in the document. It
is still worthwhile thinking through them and trying to suss out whether a
redesign by the working group is warranted.

_Done_

I do want to put a little more meat on Martin's assertion "This doesn't appear
to have any supporting security analysis," as this was something I was going
to highlight myself (and this is related to EKR's DISCUSS as well). Given that
this document seems to be putting together security primitives in a de novo
fashion, I would expect to see something equivalent to draft-ietf-tls-tls13's
Appendix E.

_FIX_: New appendix on security properties

_Done_

Specific comments follow.

-------------------------------------------------------------------------

§1:

>  ([RFC6347]) for security.  CoAP and HTTP proxies require (D)TLS to be
>  terminated at the proxy

Presumably, this means "CoAP-to-HTTP proxies"? Otherwise, the assertion is
wrong: HTTP proxies do not terminate TLS connections.

_Done_

---------------------------------------------------------------------------
§1:

>  An implementation supporting this specification MAY only implement
>  the client part, MAY only implement the server part, or MAY only
>  implement one of the proxy parts

Replace "MAY only implement" with "MAY implement only" (in three places)

_Done_

---------------------------------------------------------------------------

§1.1:

>  The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
>  "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this
>  document are to be interpreted as described in [RFC2119].  These
>  words may also appear in this document in lowercase, absent their
>  normative meanings.

This is almost, but not quite, the RFC 8174 boilerplate. Please fix it to match
RFC 8174.

_Done_

---------------------------------------------------------------------------

§2:

>  +-----+---+---+---+---+-----------------+--------+--------+---------+
>  | No. | C | U | N | R | Name            | Format | Length | Default |
>  +-----+---+---+---+---+-----------------+--------+--------+---------+
>  | TBD | x |   |   |   | Object-Security |  (*)   | 0-255  | (none)  |
>  +-----+---+---+---+---+-----------------+--------+--------+---------+
>      C = Critical,   U = Unsafe,   N = NoCacheKey,   R = Repeatable
>      (*) See below.
>
>                  Figure 3: The Object-Security Option

I get the impression that this is supposed to be extending a table that already
exists somewhere. This document should say which table.

_Done_

---------------------------------------------------------------------------

§4.1:

>  The CoAP Payload, if present in the original CoAP message, SHALL be
>  encrypted and integrity protected and is thus an Inner message field.
>  See Figure 5.
>
>                      +------------------+---+---+
>                      | Field            | E | U |
>                      +------------------+---+---+
>                      | Payload          | x |   |
>                      +------------------+---+---+
>
>                E = Encrypt and Integrity Protect (Inner)
>                U = Unprotected (Outer)
>
>                  Figure 5: Protection of CoAP Payload

The figure adds nothing to the prose; and is, in fact, harder to understand than
the prose. I would recommend removing it.

_Done_

---------------------------------------------------------------------------

§4.3:

>  The other CoAP Header fields are Unprotected (Class U).

Presumably this should say "The other currently defined CoAP Header fields...",
right?

_Done_

---------------------------------------------------------------------------

§5:

>  As specified in [RFC5116], plaintext denotes the data that is
>  encrypted and integrity protected...

Traditionally, data that is encrypted is called "cipher text." I gather from
context that this should probably say "...the data that is to be encrypted...",
right?

_Done_

---------------------------------------------------------------------------

§5.2:

>  responses, which reduces the size.  For processing instructions (see
>  Section 8).

This final fragment can be turned into a sentence by removing the parentheses.

_Done_

---------------------------------------------------------------------------

§6 and its subsections:

The use of a bespoke profile of COSE adds implementation complexity to
ostenstibly resource-limited device for what appears to be very little gain. In
the examples given, savings of 4 to 7 bytes are demonstrated, which seems to
hardly warrant the addition of this mechanism. These do not appear to be
degenerate cases, so I can't imagine that compression performance under
real-world conditions would be much better.  Was there an explicit discussion
in the working group regarding this complexity/wire-size trade-off?

_ANSWER_: Yes

---------------------------------------------------------------------------

§6.3.1:

>  1.  Request with kid = 25 and Partial IV = 5

The base of the numbers above isn't indicated, and the reasonable reader may
take it to be 10. Please either change the above line to "...kid = 0x25...",
or change the hex encodings in the examples to h'19'.

_Done_

---------------------------------------------------------------------------

§7.3:

>  For requests, OSCORE provides weak absolute freshness as the only

The meaning of "weak absolute freshness" doesn't appear to be given anywhere,
and is not evident by combining the normal meanings of those three words. Please
describe the property of "weak absolute freshness" in more detail (or, if this
is a term of art defined elsewhere, a citation would be sufficient).

_Done_

--------------------------------------------------------------------------

§10.3:

>  o  "" (empty string) if the CoAP Object-Security option is empty, or

Which is it? Is this an empty string on the wire, or is it a string consisting
of "" (that is, the two-byte sequence 0x22 0x22)?

_Done_

---------------------------------------------------------------------------

§10.3:

>[HTTP request -- Before client object security processing]

This line should be indented to match the rest of the example.

_Done_

---------------------------------------------------------------------------

§10.3:

>  o  the value of the CoAP Object-Security option (Section 6.1) in
>     base64url encoding (Section 5 of [RFC4648]) without padding (see
>     [RFC7515] Appendix C for implementation notes for this encoding).

...

>    POST http://proxy.url/hc/?target_uri=coap://server.url/ HTTP/1.1
>    Content-Type: application/oscore
>    CoAP-Object-Security: 09 25

The first block of text defines CoAP-Object-Security as a Base64 string. The
second shows an example string of hex digits. Please either redefine the
syntax in the first block, or show a matching syntax in the examples.

This comment applies to §10.4 also.

_Done_

---------------------------------------------------------------------------

§5 contains the following uses of "SHOULD NOT":

>     *  The 'Partial IV' parameter.  The value is set to the Sender
>        Sequence Number.  All leading zeroes SHALL be removed when
>        encoding the Partial IV.  The value 0 encodes to the byte
>        string 0x00.  This parameter SHALL be present in requests.  In
>        case of Observe (Section 4.2.3.4) the Partial IV SHALL be
>        present in responses, and otherwise the Partial IV SHOULD NOT
>        be present in responses.  (A non-Observe example where the
>        Partial IV is included in a response is provided in
>        Section 7.5.2.)
>
>     *  The 'kid' parameter.  The value is set to the Sender ID.  This
>        parameter SHALL be present in requests and SHOULD NOT be
>        present in responses.  An example where the Sender ID is
>        included in a response is the extension of OSCORE to group
>        communication [I-D.tiloca-core-multicast-oscoap].

As far as I can tell, both "SHOULD NOT" instances describe behavior that is
unnecessary but benign. This usage is inconsistent with the definition of
"SHOULD NOT" in RFC 2119:

4. SHOULD NOT   This phrase, or the phrase "NOT RECOMMENDED" mean that
   there may exist valid reasons in particular circumstances when the
   particular behavior is acceptable or even useful, but the full
   implications should be understood and the case carefully weighed
   before implementing any behavior described with this label.

If the implications are simply "this is unnecessary but benign," then
implementors have no real implications to weigh, and the described behavior
doesn't rise to the level of "SHOULD NOT". If the implications are stronger
than that, then *this* document doesn't contain enough information for
implementors to perform such an evaluation.

In the former case, you can clear this discuss by changing "SHOULD NOT" to "will
not typically". In the latter case, you can clear this discuss by adding enough
information for implementors to be able to make an educated weighing of
implications. I'm also open to other proposals that remedy this use of 2119
language.

_Done_

## Ben Campbell

Comment (2018-03-07)
I’m balloting “yes”, but I have a few very minor comments:

---------------------------------------------------------------------------
Substantive Comments:

§4.2.2, last paragraph: Why not specify that directly, rather than put a normative requirements on new specifications?

_Done_

---------------------------------------------------------------------------

Editorial and Nits:

§4.2.3.1, 2nd to last paragraph:
Last sentence is hard to parse.

_Done_

---------------------------------------------------------------------------

§5, third paragraph:
I don’t think that spec claims “plaintext” means “data that is encrypted and integrity protected”. I think it means “ the clear text input that will be encrypted and integrity protected” (This could probably be fixed by changing “data that is” to “data to be”.)

_Done_

---------------------------------------------------------------------------

§8.1, last paragraph: The SHALL seems more like a statement of fact than a requirement.

_Done_


## Mirja Kühlewind

This sentence in the intro sounds rather speculative to me:
"An extension of OSCORE may also be used to protect group
   communication for CoAP [I-D.tiloca-core-multicast-oscoap]. "
Maybe just remove it?

_Done_

## Kathleen Moriarty

I strongly support an object level security solution to provide end-to-end security when traffic traverses proxies or is relayed in the case of many IoT scenarios.  There are billions of devices in the IoT space with different constraints and operating requirements.  As such, I support and appreciate your work on this draft.  I had already known that this work was decoupled from EDHOC and appreciate that it can now be used either with TLS, EDHOC, or some other transport security protocol to offer object level security and protection in transit for data.

Thanks for addressing the OpsDir review a couple of weeks ago that pointed out where the work for provisioning the master secret, use of pre-shared keys in some scenarios, the use of profiles for algorithm agility, and the candidate key exchange protocols are done and other questions on security considerations and MTI.  Since EKR's review pointed some of these same things out, having the pointers more clearly stated in the draft would be beneficial to the reader and implementer.  Perhaps a longer discussion is needed in the draft. Where there are still multiple candidate drafts, you may not want to name one yet, but rather point to existing work.  Thanks again!

_FIX_: The references to candidate key exchange protocols are removed.

_Done_
