# CSMX 1.0

This document describes the *Commodore Scene Mailbox eXtensions* protocol. For
now, it contains a single extension adding an optional challenge-response
based login mechanism.

### Terms and definitions

* *Commodore Scene*: A community of enthusiasts, gamers, crackers, coders and
  artists around Commodore home computers, especially the Commodore 64, that
  developed initially around cracking commercial games and distributing these
  cracked *releases*, but widened its scope later, e.g. by creating *demos*
  and holding corresponding *competitions*, and remains active to the day.
* *Mailbox*: Also called *BBS* (Bulletin Board System), a communication system
  that allows interaction via message boards, private messaging, and file
  exchange using protocols like *Xmodem*, *Zmodem* and *Punter*. Clients
  function as simple remote *terminals*, just based on Commodore's PETSCII
  character set instead of standard ASCII.
* *POTS*: Plain Old Telephony System, the classic analog telephone lines that
  were initially used to connect a client to a Mailbox, using a modem (or
  previously, acoustic couplers).
* *TCP*: The standard reliable transport protocol of the internet (IP, the
  internet protocol suite), used as a replacement for POTS lines these days.
* *nonce*: "Number used once", a number (or sequence of bytes) that is
  randomly generated for single usage, typically used to prevent replay
  attacks.

## 1. Introduction

The *Scene* historically used mailboxes for most of their communication.
Although today, other modern channels are used a lot, mailboxes still prevail,
especially for distributing scene releases. Back in the days when mailboxes
were contacted via POTS, the private direct line ensured confidentiality. But
long since, these were replaced by TCP connections over the internet, which
might be eavesdropped trivially. The most sensitive information that could be
eavesdropped is the user's credentials during traditional *in-band* login on a
server-provided prompt.

The Commodore Mailbox protocol is basically a simple *terminal*, just based on
PETSCII instead of ASCII. To address issues like the one just described, it
needs backwards-compatible extension points that allow clients and servers to
negotiate and use extensions. CSMX suggests a scheme for server-side
advertising of extensions, together with a first extension offering an
improved login method by applying some *challenge-response* scheme that is
feasible to implement on a MOS 6502 CPU. Given the limits of this CPU, it
can't provide state of the art security, but at least avoid exposing the
credentials in clear text, making them trivial to eavesdrop. For more details,
see the *security considerations* in the chapter describing the login
extension.

## 2. Protocol description

### 2.1 Extension identifiers

Every extension gets assigned a unique identifier consisting of one or more
unshifted alphanumeric PETSCII characters (codepoint ranges `0x30-0x39` and
`0x41-0x5A`). The first character MUST be a letter.

    <extid>     ::= <alphachar> | <alphachar> <alnumseq>
    <alnumseq>  ::= <alnumchar> | <alnumchar> <alnumseq>
    <alphachar> ::= a | b | c | ... | z
    <alnumchar> ::= <alphachar> | 0 | 1 | 2 | ... | 9

### 2.2 Known extensions

* `CRA`: Challenge-response login method

### 2.3 Extensions advertisement

A CSMX-enabled mailbox server MUST send an advertisement to a connecting
client early on, before any login is possible. This advertisement MUST have
the following form:

    <advertisement> ::= `[CSMX:` <verspec> `:` <extensions> `]`
    <verspec>       ::= [ `[` <minversion> , ] <version>
    <minversion>    ::= <version>
    <version>       ::= 1
    <extensions>    ::= <extspec> [ , <extensions> ]
    <extspec>       ::= <extid> [ ; <extargs> ]
    <extargs>       ::= <argchar> [ <extargs> ]
    <argchar>       ::= <alnumchar> | '='

For version 1 advertising the challenge-response login method, this would look
like this:

    [CSMX:1:CRA]

The CSMX-enabled mailbox server MAY attempt to hide this advertisement from a
human user by sending control characters such that it is overwritten on the
screen immediately, for example by outputting a full-screen "banner" after
sending a `HOME` control code (`0x13`), or by just sending enough `DEL`
(`0x14`) control codes immediately following the advertisement to remove it
from the screen again.

### 2.4 Extensions request

A CSMX-enabled mailbox client MAY request activation of an extension by
sending a sequence starting with a `NUL` byte looking like this:

    <extreq> ::=    <NUL> `CSMX:` <version> `:` <extspec>

When exactly a specific extension may be requested depends on the individual
extension. The client MUST never request a CSMX version or an extension the
server did not previously advertise.

An example request for the challenge-response login method would look like
this:

    \0CSMX:1:CRA

## 3. Extensions

### 3.1 CRA - Challenge Response Authentication

The CRA extension offers an improved method for login to a mailbox, avoiding
to transmit the unencrypted password. It starts with the client issuing the
extension request after receiving the classic login prompt. The server then
answers with a random *nonce*. The client locally allows entry of username and
password, then concatenates the username, password and nonce and hashes the
resulting string with 64bit FNV-1a. This hash, together with the username in
clear text, is sent to the server, which verifies the login by doing the same
hash (using its stored password) again.

#### 3.1.1 Requesting CRA

A client MUST only request CRA as described in section 2.4 after receiving the
initial advertisement by the server and before any successful login was
performed. A server that advertised CSMX capabilities with CRA support MAY
choose to reject traditional logins. This MUST be done by directly rejecting
any manually entered user name, without ever issuing a password prompt.

#### 3.1.2 The nonce

Upon receiving a request for CRA from the client, the server MUST answer with
a nonce reply in the following format:

    <noncereply> ::= 'CRAN:' <nonce> <CR>
    <nonce>      ::= <noncechar> [ <nonce> ]
    <noncechar>  ::= [^<NUL><CR>]
 
The length of the nonce is freely chosen by the server. The server SHOULD
attempt to generate nonces as randomly as possible. If sources of external
entropy are available, these SHOULD be mixed in.

#### 3.1.3 The authentication request

The client MUST allow the user to locally enter username and password. Once it
received a nonce reply by the server, it must construct an authentication
string in the following format:

    <authstring> ::= <username> '\1' <password> '\1' <nonce>

Here, `\1` means the unused control character with codepoint `0x01`. Then,
this string is hashed using the 64bit FNV-1a algorithm, like in the following
C reference function:

    uint64_t fnv1a(const char *s) {
        uint64_t h = 0xcbf29ce484222325ul;
        unsigned char c;
        while ((c = (unsigned char) *s++)) {
            h ^= c;
            h *= 0x100000001b3ul;
        }
        return h;
    }

An example implementation in MOS 6502 assembly can be found here:
[Zirias/c64_fnv1a](https://github.com/Zirias/c64_fnv1a/blob/master/fnv1a.s)

The complete authentication request then looks like this:

    <authreq> ::= <username> '\1' <hash> <CR>
 
where `<hash>` is the hashing result formatted as a hexadecimal number.

Example: For a user named `TEST` with a password `EXAMPLE` after the server
gave a nonce of `ABC`, all unshifted PETSCII characters, the `<hash>` for the
authentication request would read `18A586432A839347`.

#### 3.1.4 Verification and authentication reply

An authentication request MUST be verified by the server by performing the
exact same hashing, but using its stored password and comparing the hashes.

It is recommended that a server does the same hashing even when it doesn't
know the username supplied, using some dummy password instead, as well as
doing the comparisons of the hashes for *every* byte, regardless of
differences spotted early on. These recommendations mitigate potential timing
attacks.

The server MUST finally send an authentication reply back to the client:

    <authreply> ::= <authok> | <autherr>
    <authok>    ::= 'CRAA:OK'
    <autherr>   ::= 'CRAA:ERR'

After a failed auth request, the server MAY render a login prompt again. After
receiving an `<autherr>` reply, a client MAY request CRA again to restart the
process.

#### 3.1.5 Security considerations

The CRA extension is designed to provide a more secure login mechanism
compared to the traditional clear-text password transmission. However, due to
the inherent limitations of the Commodore 64 platform, it cannot offer the
same level of security as modern cryptographic techniques.

Furthermore, the CRA extension only covers improving the *login* process,
while setting or changing user passwords remains an unsolved issue.

**Eavesdropping Attacks**:

The primary threat the CRA extension aims to mitigate is eavesdropping on the
authentication process. By hashing the username, password, and nonce, the
actual password is never transmitted in clear-text, making it much harder for
an attacker to intercept and misuse the credentials. However, if an attacker
is able to eavesdrop on the entire authentication session, they could still
potentially perform an offline brute-force attack on the hashed authentication
string to obtain the password.

**Brute-Force Attacks**:

The security of the CRA extension relies heavily on the strength of the
user-chosen passwords. An attacker with access to modern hardware could
potentially brute-force even long passwords, given enough time. Estimates
suggest that an 8-character password using the full C64 character set could be
brute-forced in around 5 minutes on modern hardware, while a 10-character
password would take approximately 5 hours, and a 12-character password around
15 days.

**Mitigation Strategies**:

To help mitigate these risks, operators of CSMX-enabled mailboxes should
encourage their users to create long, complex passwords using the full range
of characters available on the C64 keyboard. Educating users on the importance
of strong passwords is crucial, as the CRA extension cannot provide the same
level of protection as modern cryptographic techniques.

Furthermore, because password management is not covered by this extension, it
is recommended that this is done outside the mailbox system via other secure
channels. Another possibility could be that the operator *assigns* passwords
to the users, ideally using some generation tool.

While the CRA extension does not offer the same level of security as
state-of-the-art authentication methods, it still represents a significant
improvement over the traditional clear-text password transmission. By
requiring an attacker to perform a potentially time-consuming brute-force
attack, the CRA extension raises the bar for successful compromises, providing
better protection for the users of CSMX-enabled mailboxes.
