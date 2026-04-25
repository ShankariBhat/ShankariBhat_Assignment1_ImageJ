# ShankariBhat_Assignment1_ImageJ

This repository contains image analysis and data of FNBP1 and discrete fluorescence


#**Introduction: FNBP1**#

FNBP1 (Formin-Binding Protein 1) is a key membrane-associated protein that belongs to the F-BAR (Fes/CIP4 Homology-Bin/Amphiphysin/Rvs) family. Proteins in this family are characterized by their ability to bind to phospholipid membranes and induce curvature, which is essential for various cellular processes such as endocytosis, vesicle formation, intracellular trafficking, and membrane remodeling. FNBP1 plays an important role in linking membrane deformation to the actin cytoskeleton, thereby coordinating structural and dynamic changes within the cell.

Functionally, FNBP1 interacts with actin-regulating proteins and contributes to processes like cell motility, membrane invagination, and cytoskeletal organization. Due to these roles, FNBP1 is not uniformly distributed within the cell. Instead, it localizes in the form of discrete puncta or short tubular structures, which correspond to active sites of membrane remodeling or protein accumulation.

Fluorescence microscopy enables visualization of these localization patterns by tagging FNBP1 with a fluorescent marker. The resulting images show bright punctate signals against a darker background. Quantifying these puncta is important because it provides insights into protein distribution, cellular activity, and functional organization. In this study, I performed a systematic image analysis to detect and count FNBP1-positive puncta, thereby generating both qualitative and quantitative data about its intracellular localization.


#**Image Information**#

Protein: FNBP1 (Formin binding protein 1)
Source: Opencell database (https://opencell.sf.czbiohub.org/) 
Raw image link: https://opencell.sf.czbiohub.org/target/CID000528
Image format: TIF
What is being counted: dicrete fluorescence signals (the white dots/spots-particles), not cells



#**Steps to analyze**#

#Step 1: Opening and Preserving the Raw Image
I began the analysis by opening the fluorescence image in ImageJ using the File → Open option. Immediately after loading the image, I saved a duplicate copy in TIFF format as Raw_Image.tif without making any modifications. This step was essential to preserve the integrity of the original data and to ensure that I could always return to the unaltered image if needed. Maintaining a raw version of the dataset is a critical aspect of scientific analysis, as it allows for transparency, reproducibility, and verification of results at any stage of the workflow.

#Step 2: Channel Separation
After loading the image, I separated the individual fluorescence channels using Image → Color → Split Channels. This process generated separate grayscale images corresponding to each fluorescent signal. I selected only the channel representing the FNBP1 signal and discarded or ignored the others. This step was necessary because the presence of multiple channels can interfere with analysis. By isolating the FNBP1 channel, I ensured that only the relevant protein signal was processed, thereby improving the specificity and accuracy of the analysis.

#Step 3: Conversion to 16-bit Format
Next, I converted the selected FNBP1 channel into an 8-bit grayscale image using Image → Type → 16-bit. This conversion standardizes the image into intensity values ranging from 0 to 255, where 0 represents black and 255 represents maximum brightness. This step is important because many image processing functions in ImageJ, including thresholding and particle analysis, require the image to be in 8-bit format. It also simplifies the data, making it easier to distinguish between background and signal.

#Step 4: Background Subtraction
To improve the quality of the image, I performed background subtraction using Process → Subtract Background with a rolling ball radius of 30 pixels. This algorithm removes uneven background illumination and low-intensity noise that may otherwise interfere with particle detection. I chose a radius of 30 pixels because it is sufficiently larger than the size of individual puncta, ensuring that true signal is preserved while background variations are eliminated. This step significantly enhances the contrast between puncta and background.

#Step 5: Adjustment of Brightness and Contrast
Following background subtraction, I adjusted the brightness and contrast using Image → Adjust → Brightness/Contrast → Auto, followed by minor manual refinement. This step enhanced the visibility of the puncta, making them more distinguishable from the surrounding background. Proper contrast adjustment is important for accurate thresholding, as it ensures that the signal is clearly defined without artificially altering the data.

#Step 6: Thresholding
I then applied thresholding using Image → Adjust → Threshold and selected the Otsu method. The lower threshold was set to approximately 25, while the upper threshold remained at 255. I carefully adjusted the threshold values until all visible puncta were highlighted without including background noise. After confirming the selection, I applied the threshold to convert the image into a binary format. This step is one of the most critical in the workflow, as it determines which pixels are classified as signal and which are considered background.

#Step 7: Binary Image Generation
Once the threshold was applied, the image was converted into a binary representation, where puncta appeared as white objects against a black background. This simplified format is essential for particle analysis, as it allows ImageJ to identify and count objects based on contrast alone. The binary image serves as the foundation for all subsequent quantitative analysis.

#Step 8: Watershed Segmentation
To ensure accurate counting, I applied the watershed function using Process → Binary → Watershed. This step separates touching or overlapping puncta by introducing boundaries between them. Without this step, closely spaced particles may be counted as a single object, leading to underestimation. Watershed segmentation improves the precision of particle detection by ensuring that each punctum is counted individually.

#Step 9: Setting Measurement Parameters
Before performing particle analysis, I defined the measurement parameters using Analyze → Set Measurements. I selected Area, Mean gray value, Centroid, Perimeter, and Shape descriptors. These parameters allowed me to capture detailed information about each particle, including its size, intensity, spatial location, and morphological characteristics. Setting these parameters beforehand ensured that the output data would be comprehensive and suitable for further analysis.

#Step 10: Particle Analysis
Finally, I performed particle analysis using Analyze → Analyze Particles. I set the size range to 3–150 pixels² and the circularity range to 0.30–1.00 to exclude noise and irregular artifacts. I enabled the options to display results, summarize data, and show outlines. This step generated a detailed results table listing each particle individually, along with a summary of total particle count and other statistical measures. Additionally, an output image with outlined particles was produced, providing visual confirmation of the analysis.

#Step 11: Saving All Outputs
After completing the analysis, I saved all relevant outputs for documentation and submission. This included the processed image, the thresholded binary image, the final outlined output image, and the CSV files containing particle-level data and summary statistics. Saving these files ensures that the entire workflow is transparent, reproducible, and well-documented.


#**Conclusion**#

Through a systematic and carefully controlled workflow in ImageJ, I successfully identified and quantified FNBP1 fluorescent puncta. Each step, from preprocessing to particle analysis, was optimized to ensure accurate detection and reliable quantification. The results provide meaningful insights into the spatial distribution and intensity of FNBP1 within the cell, demonstrating the effectiveness of image-based quantitative analysis.

