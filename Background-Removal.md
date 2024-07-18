#### Overview

The `imaged::SDK` provides advanced tools for image processing, including the ability to remove backgrounds from images using a background removal model. This guide explains how to configure, load, and use the background removal model within the SDK.

#### Configuration Options

The `ConfigurationOptions` class manages the settings required by the SDK, including the path to the background removal model. These settings can be loaded from JSON files and modified dynamically at runtime.

##### Setting Configuration Options

To use the background removal model, you need to specify the path to the model file in the configuration options. This can be done using the `set` method:

```cpp
imaged::SDK::AI ai;
auto &config = ai.getOptions();
config.loadOptions();

config.set("rembg.model", "../assets/unit_tests/models/u2net.onnx");
```

Here, `rembg.model` is the key representing the path to the background removal model file. Ensure that the path you provide points to the correct location of the model file on your system.

### Background Removal Model

The background removal model is used to extract and remove the background from images. Follow these steps to configure, load, and use the background removal model.

##### Setting the Background Removal Model Path

```cpp
config.set("rembg.model", "../assets/unit_tests/models/u2net.onnx");
```

##### Loading the Background Removal Model

```cpp
ai.loadModel(imaged::SDK::ModelType::rembg);
```

##### Running Background Removal Inference

With the background removal model loaded, you can now run inference to remove the background from images. The `removeBackground` method is used for this purpose:

```cpp
imaged::SDK::Image image;
bool success = image.load("../assets/unit_tests/images/car.jpg");
if (!success) {
    printf("failed to load ../assets/unit_tests/images/car.jpg\n");
}

auto response = ai.removeBackground(image);
if (response.error) {
    printf("failed to remove background %s\n", response.message.c_str());
} else {
    success = image.save("../assets/unit_tests/images/outputs/car.png"); // PNG format supports transparency
    if (!success) {
        printf("failed to save image with removed background\n");
    }
}
```

In this example:
- An image is loaded and passed to the `removeBackground` method.
- The method returns a `Response` object containing an error code and a message.
- If the background removal is successful, the image with the background removed is saved to the specified path in PNG format to support transparency.

##### Unloading the Background Removal Model

```cpp
ai.unloadModel(imaged::SDK::ModelType::rembg);
```

### Example Usage

Here’s a complete example demonstrating the setup, loading, and inference process for the background removal model:

```cpp
int main(int argc, char **argv) {
    imaged::SDK::AI ai;
    auto &config = ai.getOptions();
    config.loadOptions();

    config.set("rembg.model", "../assets/unit_tests/models/u2net.onnx");

    ai.loadModel(imaged::SDK::ModelType::rembg);

    imaged::SDK::Image image;
    bool success = image.load("../assets/unit_tests/images/car.jpg");
    if (!success) {
        printf("failed to load ../assets/unit_tests/images/car.jpg\n");
    } else {
        auto response = ai.removeBackground(image);
        if (response.error) {
            printf("failed to remove background %s\n", response.message.c_str());
        } else {
            success = image.save("../assets/unit_tests/images/outputs/car.png"); // PNG format supports transparency
            if (!success) {
                printf("failed to save image with removed background\n");
            }
        }
    }

    ai.unloadModel(imaged::SDK::ModelType::rembg);

    return 0;
}
```

### Conclusion

The `imaged::SDK` provides comprehensive tools for removing backgrounds from images using the background removal model. By setting the appropriate configuration options, loading the model, and running inference, you can leverage these powerful features in your applications. This functionality is essential for applications that require advanced image editing capabilities, such as e-commerce platforms, photography apps, and graphic design tools.

### Links
[Model at Google Drive](https://drive.google.com/file/d/1tjZEVUeaVI_2e6HDTjwOICrkxYVHgbxP/view?usp=sharing)