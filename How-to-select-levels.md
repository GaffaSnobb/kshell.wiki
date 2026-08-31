# Selecting states in `kshell_ui.py`

The UI prompt accepts the number of states, parity, and optionally total angular momentum J.

```text
J, parity, number of lowest states
(ex. 10          for 10 +parity, 10 -parity states w/o J-proj. (default)
     -5           for lowest five -parity states,
     0+3, 2+1     for lowest three 0+ states and one 2+ states,
     1.5-1, 3.5+3 for lowest one 3/2- states and three 7/2+ states
     range        for a range of states):
```

Current input rules:

- `10` requests ten non-J-projected states for positive parity and ten for negative parity. A parity with no valid configurations is removed.
- `+10` or `-5` requests non-J-projected states of one parity.
- `0+3` requests the three lowest `0+` states.
- `0+3, 2+1` combines selections.
- Half-integer J is written as a decimal: `1.5-1` means one `3/2-` state and `3.5+3` means three `7/2+` states.
- `range` opens four more prompts: start J, inclusive end J, number of states per J, and parity (`+`, `-`, or `both`). J advances in steps of one.

For example:

```text
range
Start spin: 0
End spin (included): 3
Number of states per spin: 10
Parity (+, -, both): +
Chosen states: ['0+10', '1+10', '2+10', '3+10']
```

The UI removes integer/half-integer choices incompatible with the valence-particle count and checks requested J-projected counts against the J-scheme dimensions. Inspect its messages rather than assuming every requested state exists.
