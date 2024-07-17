#### Overview

The `AI` class in the `imaged::SDK` namespace provides a comprehensive interface for various AI-powered image processing tasks. It manages configuration options, model loading/unloading, and exposes methods for image upscaling, colorization, denoising, deblurring, restoration, interpolation, road analysis, NSFW detection, background removal, and feature extraction. This class ensures that the underlying models and configurations are managed seamlessly, providing a simple and powerful API for developers.

### Public Methods

#### Constructor and Destructor

1. **AI Constructor**
   - **Description**: Initializes a new instance of the `AI` class.
   - **Prototype**: `AI();`

2. **AI Destructor**
   - **Description**: Destroys the instance of the `AI` class and releases resources.
   - **Prototype**: `~AI();`

#### Configuration Management

3. **getOptions**
   - **Description**: Gets the configuration options for the AI.
   - **Prototype**: `ConfigurationOptions &getOptions();`
   - **Return Value**: Returns a reference to the `ConfigurationOptions` object.

#### Pointer Management

4. **Pointer**
   - **Description**: Converts a size_t pointer to an `AI` pointer.
   - **Prototype**: `static AI *Pointer(size_t pointer);`
   - **Parameters**:
     - `pointer`: The size_t pointer.
   - **Return Value**: Returns an `AI` pointer.

5. **getPointer**
   - **Description**: Gets the pointer to the current `AI` instance.
   - **Prototype**: `size_t getPointer();`
   - **Return Value**: Returns the pointer to the current `AI` instance as a size_t.

#### Version and Licensing

6. **getVersion**
   - **Description**: Gets the version of the SDK.
   - **Prototype**: `std::string getVersion();`
   - **Return Value**: Returns the version of the SDK as a string.

7. **isLicensed**
   - **Description**: Checks if the SDK is licensed.
   - **Prototype**: `bool isLicensed();`
   - **Return Value**: Returns `true` if the SDK is licensed, `false` otherwise.

8. **getExpirationDate**
   - **Description**: Gets the expiration date of the license.
   - **Prototype**: `int64_t getExpirationDate();`
   - **Return Value**: Returns the expiration date as an int64_t.

#### Model Management

9. **loadModel**
   - **Description**: Loads a model of the specified type.
   - **Prototype**: `bool loadModel(ModelType model);`
   - **Parameters**:
     - `model`: The type of the model to load.
   - **Return Value**: Returns `true` if the model was loaded successfully, `false` otherwise.

10. **unloadModel**
    - **Description**: Unloads a model of the specified type.
    - **Prototype**: `bool unloadModel(ModelType model);`
    - **Parameters**:
      - `model`: The type of the model to unload.
    - **Return Value**: Returns `true` if the model was unloaded successfully, `false` otherwise.

#### Image Processing Methods

11. **isNSFW**
    - **Description**: Detects if the image contains NSFW content.
    - **Prototype**: `Response isNSFW(imaged::SDK::Image &image);`
    - **Parameters**:
      - `image`: The image to analyze.
    - **Return Value**: Returns a `Response` object containing the result.

12. **removeBackground**
    - **Description**: Removes the background from the image.
    - **Prototype**: `Response removeBackground(imaged::SDK::Image &image);`
    - **Parameters**:
      - `image`: The image to process.
    - **Return Value**: Returns a `Response` object containing the result.

13. **upscale**
    - **Description**: Upscales the image by a specified scale factor.
    - **Prototype**: `Response upscale(SDK::Image &image, int scale = 4);`
    - **Parameters**:
      - `image`: The image to upscale.
      - `scale`: The scale factor for upscaling (default is 4).
    - **Return Value**: Returns a `Response` object containing the result.

14. **colorize**
    - **Description**: Colorizes a grayscale image.
    - **Prototype**: `Response colorize(imaged::SDK::Image &image);`
    - **Parameters**:
      - `image`: The grayscale image to colorize.
    - **Return Value**: Returns a `Response` object containing the result.

15. **denoising**
    - **Description**: Denoises the image.
    - **Prototype**: `Response denoising(imaged::SDK::Image &image);`
    - **Parameters**:
      - `image`: The image to denoise.
    - **Return Value**: Returns a `Response` object containing the result.

16. **deblur**
    - **Description**: Deblurs the image.
    - **Prototype**: `Response deblur(SDK::Image &image);`
    - **Parameters**:
      - `image`: The image to deblur.
    - **Return Value**: Returns a `Response` object containing the result.

17. **restore**
    - **Description**: Restores the image.
    - **Prototype**: `Response restore(SDK::Image &image);`
    - **Parameters**:
      - `image`: The image to restore.
    - **Return Value**: Returns a `Response` object containing the result.

18. **interpolation**
    - **Description**: Interpolates between two images to create a smooth transition.
    - **Prototype**: `Response interpolation(SDK::Image &before, SDK::Image &after, SDK::Image &output);`
    - **Parameters**:
      - `before`: The first image.
      - `after`: The second image.
      - `output`: The resulting interpolated image.
    - **Return Value**: Returns a `Response` object containing the result.

19. **roadAnalyzer**
    - **Description**: Analyzes a road scene to detect cars, drive areas, and lane lines.
    - **Prototype**: `Response roadAnalyzer(SDK::Image &input, std::vector<SDK::BoundaryBox> &carBoxes, SDK::Segment &driveArea, SDK::Segment &laneLine);`
    - **Parameters**:
      - `input`: The input road scene image.
      - `carBoxes`: A vector to store detected car bounding boxes.
      - `driveArea`: A `Segment` object to store the drive area.
      - `laneLine`: A `Segment` object to store the lane lines.
    - **Return Value**: Returns a `Response` object containing the result.

#### Feature Extraction Methods

20. **imageFeatures**
    - **Description**: Extracts features from an image.
    - **Prototype**: `ResponseFeatures imageFeatures(imaged::SDK::Image &image);`
    - **Parameters**:
      - `image`: The image to extract features from.
    - **Return Value**: Returns a `ResponseFeatures` object containing the features.

21. **textFeatures**
    - **Description**: Extracts features from text.
    - **Prototype**: `ResponseFeatures textFeatures(const char *text);`
    - **Parameters**:
      - `text`: The text to extract features from.
    - **Return Value**: Returns a `ResponseFeatures` object containing the features.

#### Additional Methods

22. **yolov8**
    - **Description**: Detects objects in an image using the YOLOv8 model.
    - **Prototype**: `Response yolov8(imaged::SDK::Image &image);`
    - **Parameters**:
      - `image`: The image to process.
    - **Return Value**: Returns a `Response` object containing the result.

23. **similarity**
    - **Description**: Computes the similarity between two sets of features.
    - **Prototype**: `double similarity(ResponseFeatures v1, ResponseFeatures v2);`
    - **Parameters**:
      - `v1`: The first set of features.
      - `v2`: The second set of features.
    - **Return Value**: Returns a double representing the similarity score.

24. **softmax**
    - **Description**: Computes the softmax of a vector of values.
    - **Prototype**: `std::vector<float> softmax(const std::vector<float> &values);`
    - **Parameters**:
      - `values`: The vector of values to compute the softmax of.
    - **Return Value**: Returns a vector of floats representing the softmax probabilities.

### Example Usage

```cpp
#include "../src/include/sdk.hpp"
#include "../src/include/image.hpp"
#include <iostream>

int main() {
    imaged::SDK::AI ai;
    imaged::SDK::Image img;

    // Load an image from a file
    if (img.load("example.jpg")) {
        std::cout << "Image loaded successfully." << std::endl;
    } else {
        std::cout << "Failed to load image." << std::endl;
        return -1;
    }

    // Get the version of the SDK
    std::string version = ai.getVersion();
    std::cout << "SDK Version: " << version << std::endl;

    // Check if the

 SDK is licensed
    if (ai.isLicensed()) {
        std::cout << "SDK is licensed." << std::endl;
    } else {
        std::cout << "SDK is not licensed." << std::endl;
    }

    // Load a model
    if (ai.loadModel(imaged::SDK::upscale)) {
        std::cout << "Upscale model loaded successfully." << std::endl;
    } else {
        std::cout << "Failed to load upscale model." << std::endl;
    }

    // Perform image upscaling
    imaged::SDK::Response response = ai.upscale(img, 4);
    if (response.error == 0) {
        std::cout << "Image upscaling successful. Score: " << response.score << std::endl;
    } else {
        std::cout << "Image upscaling failed. Error: " << response.message << std::endl;
    }

    // Save the upscaled image
    if (img.save("example_upscaled.jpg")) {
        std::cout << "Upscaled image saved successfully." << std::endl;
    } else {
        std::cout << "Failed to save upscaled image." << std::endl;
    }

    // Unload the model
    if (ai.unloadModel(imaged::SDK::upscale)) {
        std::cout << "Upscale model unloaded successfully." << std::endl;
    } else {
        std::cout << "Failed to unload upscale model." << std::endl;
    }

    return 0;
}
```

### Conclusion

The `AI` class in the `imaged::SDK` namespace offers a robust and versatile interface for various AI-powered image processing tasks. It simplifies the management of configuration options and models while providing powerful methods for upscaling, colorization, denoising, deblurring, restoration, interpolation, road analysis, NSFW detection, background removal, and feature extraction. This class is designed to be easy to use and integrate, making it an essential tool for developers working with image processing and AI technologies.