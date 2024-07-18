#### Overview

The `imaged::SDK` provides advanced tools for image processing, including the ability to deblur images using an image deblurring model. This guide explains how to configure, load, and use the image deblurring model within the SDK.

#### Configuration Options

The `ConfigurationOptions` class manages the settings required by the SDK, including the path to the image deblurring model. These settings can be loaded from JSON files and modified dynamically at runtime.

##### Setting Configuration Options

To use the image deblurring model, you need to specify the path to the model file in the configuration options. This can be done using the `set` method:

```cpp
imaged::SDK::AI ai;
auto &config = ai.getOptions();
config.loadOptions();

config.set("deblur.model", "../assets/unit_tests/models/NAFNet-REDS-width64.onnx");
```

Here, `deblur.model` is the key representing the path to the image deblurring model file. Ensure that the path you provide points to the correct location of the model file on your system.

### Image Deblurring Model

The image deblurring model is used to remove blur from images. Follow these steps to configure, load, and use the image deblurring model.

##### Setting the Image Deblurring Model Path

```cpp
config.set("deblur.model", "../assets/unit_tests/models/NAFNet-REDS-width64.onnx");
```

##### Loading the Image Deblurring Model

```cpp
ai.loadModel(imaged::SDK::ModelType::deblur);
```

##### Running Image Deblurring Inference

With the image deblurring model loaded, you can now run inference to remove blur from images. The `deblur` method is used for this purpose:

```cpp
imaged::SDK::Image image;
bool success = image.load("../assets/unit_tests/images/blur.png");
if (!success) {
    printf("failed to load ../assets/unit_tests/images/blur.png\n");
}

auto response = ai.deblur(image);
if (response.error) {
    printf("failed to deblur image %s\n", response.message.c_str());
} else {
    success = image.save("../assets/unit_tests/images/outputs/blur_deblurred.png");
    if (!success) {
        printf("failed to save deblurred image\n");
    }
}
```

In this example:
- An image is loaded and passed to the `deblur` method.
- The method returns a `Response` object containing an error code and a message.
- If the image deblurring is successful, the deblurred image is saved to the specified path.

##### Unloading the Image Deblurring Model

```cpp
ai.unloadModel(imaged::SDK::ModelType::deblur);
```

### Example Usage

Here’s a complete example demonstrating the setup, loading, and inference process for the image deblurring model:

```cpp
int main(int argc, char **argv) {
    imaged::SDK::AI ai;
    auto &config = ai.getOptions();
    config.loadOptions();

    config.set("deblur.model", "../assets/unit_tests/models/NAFNet-REDS-width64.onnx");

    ai.loadModel(imaged::SDK::ModelType::deblur);

    imaged::SDK::Image image;
    bool success = image.load("../assets/unit_tests/images/blur.png");
    if (!success) {
        printf("failed to load ../assets/unit_tests/images/blur.png\n");
    } else {
        auto response = ai.deblur(image);
        if (response.error) {
            printf("failed to deblur image %s\n", response.message.c_str());
        } else {
            success = image.save("../assets/unit_tests/images/outputs/blur_deblurred.png");
            if (!success) {
                printf("failed to save deblurred image\n");
            }
        }
    }

    ai.unloadModel(imaged::SDK::ModelType::deblur);

    return 0;
}
```

### Conclusion

The `imaged::SDK` provides comprehensive tools for deblurring images using the image deblurring model. By setting the appropriate configuration options, loading the model, and running inference, you can leverage these powerful features in your applications. This functionality is essential for applications that require high-quality image processing, such as photography apps, surveillance systems, and image editing tools.

### Links
[Model at Google Drive](https://drive.google.com/file/d/1bMIGRZQrLAnr6qzSx8u9vgC22ioK1C-3/view?usp=sharing)