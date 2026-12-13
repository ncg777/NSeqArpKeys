# NSeqArpKeys 1.6.1

- Fixed dropped key releases when a host delivers MIDI in a zero-sample audio callback. The release is processed at the start of the next audio block.
- Simultaneous hits on the same MIDI channel and pitch now send one attack, including when Time Warp folds or quantizes steps together. Each gate still owns its duration. Releasing the last trigger stops the pitch.
- Time Warp displays the selected preset's formula in a read-only, copyable field. Switching back to Custom expression restores the editable formula.
