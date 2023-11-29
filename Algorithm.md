## Algorithm 

PopAllele use the distribution of Molecular Markers to encode a QR code whether the type of Marker used, the size of data generated.
PopAllele Encodes the data into these steps:

<img src="https://github.com/RaafatA/PopAllele/blob/main/Fig/Workflow.png" width="500" height="300">

* Data Preprocessing: Discard all markers that do not provide information, substitute all missing values with 3, and transpose the Allele matrix to capture the distribution within a Germline, not just the Marker distribution.
* Data Encoding and Compression: Encode the generated data and compress it for efficient storage and transmission.
* QR Code Generation: Generate a QR code from the two matrices.
* QR Combination: Merge the two QR codes into one.

