#### Overview

The Data Types file in the `imaged::SDK` namespace defines several structures and enums used for representing responses, model types, bounding boxes, and image segments. These types are crucial for managing and processing image-related data within the SDK.

### Public Structs and Enums

1. **Response**
   - **Description**: Represents a response with a score, error code, and message.
   - **Members**:
     - `double score`: The score of the response.
     - `int error`: The error code of the response.
     - `std::string message`: The message of the response.

2. **ResponseFeatures**
   - **Description**: Represents a response containing features with an error code, message, and score.
   - **Members**:
     - `int error`: The error code of the response.
     - `std::string message`: The message of the response.
     - `std::vector<float> features`: The features of the response.
     - `int size`: The size of the features vector.
     - `double score`: The score of the response.

3. **ModelType**
   - **Description**: Represents different types of models.
   - **Values**:
     - `upscale`
     - `colorizer`
     - `denoising`
     - `deblur`
     - `restore`
     - `interpolation`
     - `road`
     - `imageEmbedder`
     - `textEmbedder`
     - `yolov8`
     - `nsfw`
     - `rembg`

4. **BoundaryBox**
   - **Description**: Represents a bounding box with coordinates, score, label, and text description.
   - **Members**:
     - `float x1`: The x-coordinate of the top-left corner.
     - `float y1`: The y-coordinate of the top-left corner.
     - `float x2`: The x-coordinate of the bottom-right corner.
     - `float y2`: The y-coordinate of the bottom-right corner.
     - `float score`: The score of the bounding box.
     - `const char *text`: The text description of the bounding box.
     - `unsigned int label`: The label of the bounding box.
   - **Methods**:
     - `float width() const`: Returns the width of the bounding box.
     - `float height() const`: Returns the height of the bounding box.
     - `float area() const`: Returns the area of the bounding box.
     - `float aspectRatio() const`: Returns the aspect ratio of the bounding box.
     - `void scale(float scale)`: Scales the bounding box by a given factor.
     - `void translate(float dx, float dy)`: Translates the bounding box by the given offsets.
     - `bool isValid() const`: Checks if the bounding box is valid.

5. **Segment**
   - **Description**: Represents a segmented image with label descriptions.
   - **Members**:
     - `Image labelImage`: The label image.
     - `Image visualizationImage`: The visualization image.
     - `std::unordered_map<int, std::string> labelDescriptions`: Descriptions of the labels.

### Conclusion

The `datatype.hpp` file defines essential structures and enums for managing responses, model types, bounding boxes, and segmented images within the `imaged::SDK` namespace. These types provide a clean and simple interface for handling complex image processing tasks while keeping the internal dependencies, such as OpenCV, hidden from the public interface. This design ensures that the SDK remains easy to use and integrate with other projects.