> [!WARNING]
> **This repository is obsolete.** Please use [OpenSeCura/abstract-user-spec](https://github.com/OpenSeCura/abstract-user-spec) for a rewrite of this repo with proofs of thread isolation, confidentiality, and noninterference.
# cheriot-abstract-spec

A formalization of the CHERIoT+RTOS model. 

## Organization
The abstract model is in `src/Spec.v`, various validation lemmas and corollaries are in `src/SpecLemmas.v`, and properties about the system are in `src/Properties.v`. 

## Dependencies
This project depends on [Rocq](https://rocq-prover.org/).
