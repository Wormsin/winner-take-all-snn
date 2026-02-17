<div align="center">
<img width="279" height="273" alt="веса" src="https://github.com/user-attachments/assets/4648c9b7-fa36-415d-b915-8182df78779a" />
<h1 align="center">WTA Network Simulation</h1>
This repository contains a Jupyter Notebook (wta.ipynb) implementing a Winner-Takes-All (WTA) spiking neural network for clustering datasets. The network uses spike-timing-dependent plasticity (STDP) for learning and includes lateral inhibition to enforce competition among excitatory neurons using Brian2.
</div>

---

## Key Features

- **Data Generation**  
  Generates synthetic clustered datasets (e.g., line clusters, square clusters) using NumPy.  

- **Network Architecture**  
  - Excitatory (E) and inhibitory (I) neurons  
  - Lateral inhibition for WTA dynamics  
  - Configurable number of neurons, layers, and synaptic connections  

- **Learning Mechanism**  
  - STDP-based synaptic weight updates  
  - Competitive Hebbian learning  

- **Noise Integration**  
  To enhance robustness and exploration:  
  - **Weights**: stochastic perturbations  
  - **Neuron Model**: membrane potential variability  
  - **Architecture**: optional random connectivity or neuron dropout  

- **Evaluation & Visualization**  
  - Training and testing workflows  
  - Weight and spike visualization (e.g., adjacency heatmaps)  
  - Saving results and parameters using NumPy  

---

## Usage

1. Open the notebook `wta.ipynb` in a Python environment.  
2. Ensure the required dependencies are installed.  
3. Adjust parameters as needed:
   - Number of excitatory/inhibitory neurons  
   - Noise levels  
   - Dataset size or shape  
4. Run the notebook to train and visualize the WTA network.  

---

## Dependencies

- **NumPy** – for data generation and matrix operations  
- **Matplotlib** – for plotting and visualization  
- **Brian2** – for spiking neuron simulations  

---

## Notes

- Increasing the number of input kernels or excitatory neurons improves clustering resolution for complex datasets (e.g., spiral, square).  
- Stronger lateral inhibition enforces WTA, but too much may suppress weight growth; STDP parameters may need adjustment accordingly.  
- Noise can improve learning by preventing dead neurons and encouraging exploration of synaptic space.  

