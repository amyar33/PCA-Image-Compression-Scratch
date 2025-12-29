# Image Compression via Principal Component Analysis (PCA)

## Overview
This repository implements **Principal Component Analysis (PCA)** from scratch using NumPy to achieve image compression. By decomposing an image into localized patches and projecting them onto a lower-dimensional eigenspace, the project demonstrates the trade-off between data dimensionality and reconstructed signal quality.

## Technical Methodology
- **Patch-Based Processing:** Divided grayscale imagery into $12 \times 12$ patches to treat localized textures as individual data vectors.
- **Covariance Analysis:** Computed the sample covariance matrix to identify the directions of maximum variance.
- **Eigen-Decomposition:** Utilized `np.linalg.eigh` to extract the principal components (eigenvectors).
- **Compression Ratio:** Analyzed the impact of retaining $k$ components on the Mean Squared Error (MSE) of the reconstructed image.

## Results
- **Variance Preservation:** Successfully reconstructed the source image using only the top 16 eigenvectors, retaining critical spatial features while discarding high-frequency noise.
- **Eigen-patch Visualization:** Extracted patterns representing gradients, edges, and textures, proving the algorithm's ability to model the "building blocks" of visual data.



## Structure
- `Patch_Based_Image_Compression_PCA.ipynb`: Core implementation and analysis.
- `image.jpg`: Source image used for compression analysis.
