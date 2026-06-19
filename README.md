Independent Component Analysis (ICA) via Non-Gaussianity Maximization

Kurtosis Optimization on Toy Datasets: Evaluated the effects of a linear mixing matrix across three distinct source distributions (Uniform, Gaussian, and Laplacian). After applying a whitening transformation to sphere the mixed data, the project implements a grid search over rotation angles to maximize or minimize absolute kurtosis, successfully reconstructing the non-Gaussian source channels.

The Gaussian Limitation Proof: Demonstrated both analytically and visually that when the underlying true sources are Gaussian, the whitened data forms a perfectly symmetric joint distribution that is completely invariant to rotation. This highlights why traditional ICA frameworks fail to separate purely Gaussian mixtures.

Mathematical Invariance of Negentropy: Formulated analytical proofs demonstrating that while differential entropy alters under linear coordinate scaling, Negentropy remains strictly scale-invariant under any invertible linear transformation. This establishes Negentropy as a mathematically robust objective function for independent source separation.

Repository Structure

Sheet06_most_priciple_component.pdf: The complete academic report containing rigorous mathematical proofs, differential entropy derivations, and comparative optimization plots across different statistical distributions.

Jupyter Notebook: The practical Python implementation utilizing SciPy, NumPy, and Seaborn to execute data whitening, rotational grid searches, and joint-distribution visualizations.
