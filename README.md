# LinAlgLabProject
# How Much of a Photo Can You Throw Away?
![Original photo and three compressed versions](figures/hero.png)
**Images can be represented as matrices. By using SVD compression, we found that an 800x533 image can be compressed to be 16.82x smaller than the original while keeping distorition under 10%. However, any nonmultiple of 90 degree rotation makes it drastically harder to compress (i.e. 45 deg = 65% harder).**
## The question
We wanted to find out how computers store and represent images through Singular Value Decomposition. By testing the different rank approximations (k-values) on a photo,  our goal was to determine the trade-off between reducing file storage space and preserving visual recognizability.
## The idea
A grayscale image is a matrix of brightness values. The singular
value decomposition (SVD) writes any matrix as a sum of simple
rank-one pieces, ordered from most to least important:
$$A = \sigma_1 u_1 v_1^T + \sigma_2 u_2 v_2^T + \cdots$$
Keeping only the first k pieces needs k(m + n + 1) numbers
instead of mn. The Eckart-Young theorem says no other choice of
k pieces gives a smaller error.
## Results
1. **[Storage vs. quality.]** The same rank can behave differently depending on the image as such as how a 10% relative error threshold allows the camera image to be stored 13-14x more efficiently, but the text image reaches the same threshold at only around an 8x smaller compression ratio.
![Error vs. compression](figures/error_vs_ratio.png)
2. **SVD liked the image at 0 deg rotation the most.** Any nonmultiple of 90 degree rotation explodes the k necessary to preserve the image. Local minima generally appear on 10 and especially 30 degree intervals, although angles near 45 are the worst overall
![Same stripes, different angles](figures/angles.png)
## Limitations
- Even though our calculated error may be small, it may not reflect visually to the human eye. This is exemplified in Notebook 3 (Milestone 3) where our 800x5233 image can be as low as k = 19 to be limited to 10% distortion, but the image was considerably blurry to us. Instead, we preferred the look of the image at k = 50 where the compression maintained the visual integrity of the image.
## How to run it
- We also found that text images are more difficult to compress efficiently compared to picture images because text relies on sharp, high-contrast details. SVD struggles to compress these edges and needs a higher rank to keep it readable.
Open any notebook in `notebooks/`, click "Open in Colab", then
Runtime -> Run all. Our functions are in `src/compress.py`.
## Data and references
- Test images: scikit-image (`skimage.data`), BSD license.
- `data/my_photo.png`: taken by us.
- C. Eckart and G. Young (1936), The approximation of one matrix
by another of lower rank, Psychometrika 1, 211-218.
## Use of AI tools
N/a
## About
Zephanae Liis, Davis Breci, Thomas Zwetsloot MATH 344L, University of South Carolina, Fall 2026.
