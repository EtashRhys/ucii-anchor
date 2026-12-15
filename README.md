# UCII Journal Anchors

Public hash-chain anchors for UCII agent journals.

Every hour, the current head hash of the Argus watcher journal is
anchored here: journal entry count, head hash, and a hash chained
to the previous anchor. Once anchored, journal history cannot be
rewritten without detection — any change to a past entry changes
the head hash and breaks against the anchored record.

Each anchor is also OpenTimestamps-stamped into Bitcoin.
`anchors.json.ots` is the proof for the current `anchors.json`;
verify with the OpenTimestamps client:

    ots verify anchors.json.ots

Mirror: https://ucii.sportgen-ai.com/anchor/
Proof page: https://ucii.sportgen-ai.com/proof/

UCII is post-quantum cryptographic identity and authorization for
AI agents: grant, signed receipt, instant kill.
