# Superdense Coding Messenger

### Quantum Communication Using Entanglement

**Internship Project – 1M1B Quantum Computing Virtual Internship**

## Project Overview

This project demonstrates the Superdense Coding protocol using Python and Qiskit. It explores how two classical bits can be communicated by transmitting one qubit using a previously shared entangled Bell pair.

## Technologies Used

- Python
- Qiskit 2.6.3
- Qiskit Aer
- NumPy
- Matplotlib
- Google Colab

## Implementation

1. Bell pair generation using Hadamard and CNOT gates.
2. Alice's message encoding using Pauli-X and Pauli-Z gates.
3. Bob's message decoding using CNOT and Hadamard gates.
4. Measurement of both qubits.
5. Text transmission using UTF-8 binary and repeated two-bit packets.
6. Noise analysis using a depolarizing noise model.

## Experimental Results

### Ideal Simulator

All four two-bit messages (00, 01, 10 and 11) were decoded with 100% accuracy using 1,024 shots per message.

### Noisy Simulator

| Message | Accuracy |
|---|---:|
| 00 | 100.00% |
| 01 | 99.32% |
| 10 | 99.12% |
| 11 | 97.95% |

Overall accuracy: approximately 99.10%.

## Execution

Install the dependencies:

```bash
pip install qiskit qiskit-aer numpy matplotlib
```

Open the Jupyter notebook in Google Colab or a compatible Jupyter environment and run the cells sequentially.

## Limitations

- The implementation was tested using a quantum simulator.
- No real quantum hardware execution was performed.
- Text transmission uses repeated two-bit packet simulations.

## References

- Qiskit Superdense Coding Tutorial: https://github.com/Qiskit/textbook/blob/main/notebooks/ch-algorithms/superdense-coding.ipynb
- AbirQu Tutorials: https://github.com/Abiress/abirqu/blob/master/tutorials/INDEX.md
- Qiskit Documentation: https://docs.quantum.ibm.com/

## AI Assistance Acknowledgement

AI tools assisted with concept explanations, code development, debugging and documentation. The implementation was executed and tested using Qiskit AerSimulator, and the results were checked by the student.

**Note:** All experimental results reported here are from simulation, not real quantum hardware.
