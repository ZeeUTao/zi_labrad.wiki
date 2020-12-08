Welcome to the zi_labrad wiki!

# General

The abbreviations used in the wiki are listed: 

- arbitrary wave generator (AWG)
- dictionary (dict)

# Registry 

A key-value database to store experimental parameters, like a large dict.

## qubit (dict)

Define the parameters used in experiment, such as, `f10`, `piAmp`, `readout_amp`, `channels` ...

In general, the qubit (dict) is located in the directory of Registry like `Registry\user.dir\sample.dir`, and we assign a dict to each qubit, q1, q2, q3...

In the scripts, we can load the dicts of all qubits as a list `qubits`, where `qubits` is `[q1,q2,q3...]`, and do some stuff like

```python
for qubit in qubits:
	do_some_thing(qubit)
```



## channels

The wiring of AWG is defined in channels as an item of a `qubit`, `qubit['channels']`, with a structure of

```python
[(channel,(device_name, device_index)),...]
```

such as

```python
[('xy_I',('hd_1',1)),('xy_Q',('hd_1',2)),('dc',('hd_1',4)),('z',('hd_1',3))]
```

