#### Overview

The `Image` class in the `imaged::SDK` namespace is designed for image manipulation and management. It provides functionalities for loading, saving, resizing, rotating, and manipulating image data. The class uses OpenCV internally for these operations but exposes a simple and clean interface to the users. Additionally, a static method `imageToMat` is provided to convert an `Image` object to an OpenCV `cv::Mat` object, facilitating further processing or display using OpenCV functionalities.

### Public Methods

#### Constructor and Destructor

1. **Image Constructor**
   - **Description**: Initializes a new instance of the `Image` class.
   - **Prototype**: `Image();`

2. **Image Destructor**
   - **Description**: Destroys the instance of the `Image` class and releases resources.
   - **Prototype**: `~Image();`

#### Image Manipulation

3. **destroy**
   - **Description**: Destroys the image data.
   - **Prototype**: `void destroy();`

4. **rotate**
   - **Description**: Rotates the image by a specified degree.
   - **Prototype**: `void rotate(int rotateDegree);`
   - **Parameters**:
     - `rotateDegree`: The degree by which the image should be rotated.

5. **resize**
   - **Description**: Resizes the image to the specified width and height.
   - **Prototype**: `void resize(unsigned int width, unsigned int height);`
   - **Parameters**:
     - `width`: The new width of the image.
     - `height`: The new height of the image.

#### Image Loading and Saving

6. **load**
   - **Description**: Loads an image from the specified file path.
   - **Prototype**: `bool load(const std::string &filepath);`
   - **Parameters**:
     - `filepath`: The path to the image file.
   - **Return Value**: Returns `true` if the image was loaded successfully, `false` otherwise.

7. **save**
   - **Description**: Saves the image to the specified file path.
   - **Prototype**: `bool save(const std::string &filepath);`
   - **Parameters**:
     - `filepath`: The path to save the image file.
   - **Return Value**: Returns `true` if the image was saved successfully, `false` otherwise.

#### Data Management

8. **setData**
   - **Description**: Sets the image data.
   - **Prototype**: `void setData(const unsigned char* newData, int width, int height, int channels);`
   - **Parameters**:
     - `newData`: A pointer to the new image data.
     - `width`: The width of the new image data.
     - `height`: The height of the new image data.
     - `channels`: The number of channels in the new image data.

9. **getData**
   - **Description**: Gets the image data.
   - **Prototype**: `std::vector<unsigned char> getData() const;`
   - **Return Value**: A vector containing the image data.

10. **getWidth**
    - **Description**: Gets the width of the image.
    - **Prototype**: `int getWidth() const;`
    - **Return Value**: The width of the image.

11. **getHeight**
    - **Description**: Gets the height of the image.
    - **Prototype**: `int getHeight() const;`
    - **Return Value**: The height of the image.

12. **getChannels**
    - **Description**: Gets the number of channels in the image.
    - **Prototype**: `int getChannels() const;`
    - **Return Value**: The number of channels in the image.

13. **isEmpty**
    - **Description**: Checks if the image is empty.
    - **Prototype**: `bool isEmpty() const;`
    - **Return Value**: Returns `true` if the image is empty, `false` otherwise.

### Usage Example

```cpp
#include "../src/include/image.hpp"
#include <iostream>

int main() {
    imaged::SDK::Image img;

    // Load an image from a file
    if (img.load("example.jpg")) {
        std::cout << "Image loaded successfully." << std::endl;
    } else {
        std::cout << "Failed to load image." << std::endl;
        return -1;
    }

    // Get and print image properties
    std::cout << "Width: " << img.getWidth() << std::endl;
    std::cout << "Height: " << img.getHeight() << std::endl;
    std::cout << "Channels: " << img.getChannels() << std::endl;

    // Rotate the image by 90 degrees
    img.rotate(90);
    std::cout << "Image rotated by 90 degrees." << std::endl;

    // Resize the image to 200x200
    img.resize(200, 200);
    std::cout << "Image resized to 200x200." << std::endl;

    // Save the image to a file
    if (img.save("example_modified.jpg")) {
        std::cout << "Image saved successfully." << std::endl;
    } else {
        std::cout << "Failed to save image." << std::endl;
    }

    return 0;
}
```

### Conclusion

The `Image` class in the `imaged::SDK` namespace provides a comprehensive interface for image manipulation and management. It supports essential operations such as loading, saving, resizing, and rotating images, all while abstracting away the complexity of OpenCV. The static `imageToMat` method bridges the gap between the `Image` class and OpenCV, enabling seamless integration with existing OpenCV functionalities for further image processing and display. This makes the `Image` class a powerful and flexible tool for image handling in your applications.