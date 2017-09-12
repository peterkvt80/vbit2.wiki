A command interface is available via a network port. There are two types of message that can be sent. Newfor subtitle messages and MRG style ATP620/DTP620 commands. The port number is hard wired to 5570. Ideally it should be settable using the configuration file but this is not currently implemented.

For subtitles the Newfor protocol is used. This is detailed in the Polistream Nufor document. See also my project newfor-subtitles for a client code example.

For MRG style inserter control, the commands are simple text strings. These allow a client to create, update and delete pages. Telnet, Putty or netcat can be used as terminals. Very little of the command set is implemented.

    P<mppss>

Page Identity. Takes up to five digits, all of which can be wildcarded with *. Trailing digits default to 0. This is used to select a page or page range for the other commands to use.

    MD

Delete pages 

    L<rr><text>

rr=two digit row number text=teletext text up to 40 characters. Set row rr to text.

    R<rr>

Read back row rr from the first selected page.   

## Examples
; This sets line 1 of page 100

    P100
    LI01This is some text on page 100 row 1

; This deletes all of magazine 2

    P2****
    MD

; This reads row 8 of page 200

    P200
    R08

; This returns the device model number and software version.

    Y
