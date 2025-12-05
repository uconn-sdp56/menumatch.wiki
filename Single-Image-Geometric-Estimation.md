## Single Image Geometric Estimation

**Idea:** Since all the plates are the same size at any given UConn dining hall, the plate can be treated as a known geometric object to estimate relative portion sizes by sectioning off the food into categories and estimating portion sizing based on the basic top-down picture.

### Approach
1. **Plate as reference geometry**
   - Detect the plate and approximate it as an ellipse
   - Measure the plate size at any given UConn dining hall - this is the base diameter for future calculations
   - Use this to convert **pixel area to cm^2**

2. **Food segmentation**
   - Utilize a well-known segmentation model (SAM/Deeplab/U-Net)
   - Separate the plate of food from the background
   - Segment the plate into food regions using methods like blob masks

3. **Area-based portion estimation**
   - For each food region, compute its area in pixels and convert that to cm^2 using the known plate diameter
   - Compute the volume using area and typical food thickness

4. **Convert volume to grams to nutrition**
   - For each menu item, track the rough thickness and density priors
   - Use grams and the dining hall website data to calculate information like calories

### Pros:
- Relatively simple design that can build on existing basic technology (ie. plate detection and segmentation)
- Would keep the minimal user effort design for simplicity, since only a top-down image would be required
- Would work great for keeping the app backend as fast as possible, as geometry is a simple O(1) computation in most cases
- Would integrate cleanly with the existing CLIP and LLM pipeline

### Cons:
- Design does not truly capture depth (uses rough thickness and priors), which will always lead to inaccuracies
- Error can be huge for food that is piled on top of each other
- Small food layout changes in similar food plates could lead to extreme ranges of outputs