#### Overview

The `imaged::SDK` provides advanced tools for image processing, including the ability to upscale images using an image upscaling model. This guide explains how to configure, load, and use the image upscaling model within the SDK.

#### Configuration Options

The `ConfigurationOptions` class manages the settings required by the SDK, including the path to the image upscaling model. These settings can be loaded from JSON files and modified dynamically at runtime.

##### Setting Configuration Options

To use the image upscaling model, you need to specify the path to the model file in the configuration options. This can be done using the `set` method:

```cpp
imaged::SDK::AI ai;
auto &config = ai.getOptions();
config.loadOptions();

config.set("upscale.model", "../assets/unit_tests/models/RealESRGAN.onnx");
```

Here, `upscale.model` is the key representing the path to the image upscaling model file. Ensure that the path you provide points to the correct location of the model file on your system.

### Image Upscaling Model

The image upscaling model is used to increase the resolution of images. Follow these steps to configure, load, and use the image upscaling model.

##### Setting the Image Upscaling Model Path

```cpp
config.set("upscale.model", "../assets/unit_tests/models/RealESRGAN.onnx");
```

##### Loading the Image Upscaling Model

```cpp
ai.loadModel(imaged::SDK::ModelType::upscale);
```

##### Running Image Upscaling Inference

With the image upscaling model loaded, you can now run inference to upscale images. The `upscale` method is used for this purpose:

```cpp
imaged::SDK::Image input;
bool success = input.load("../assets/unit_tests/images/butterfly.png");
if (!success) {
    printf("failed to load ../assets/unit_tests/images/butterfly.png\n");
}

auto response = ai.upscale(input);
if (response.error) {
    printf("failed to upscale image %s\n", response.message.c_str());
} else {
    success = input.save("../assets/unit_tests/images/outputs/butterfly-upscaled.png");
    if (!success) {
        printf("failed to save upscaled image\n");
    }
}
```

In this example:
- An input image is loaded and passed to the `upscale` method.
- The method returns a `Response` object containing an error code and a message.
- If the image upscaling is successful, the upscaled image is saved to the specified path.

##### Unloading the Image Upscaling Model

```cpp
ai.unloadModel(imaged::SDK::ModelType::upscale);
```

### Example Usage

Here’s a complete example demonstrating the setup, loading, and inference process for the image upscaling model:

```cpp
int main(int argc, char **argv) {
    imaged::SDK::AI ai;
    auto &config = ai.getOptions();
    config.loadOptions();

    config.set("upscale.model", "../assets/unit_tests/models/RealESRGAN.onnx");

    ai.loadModel(imaged::SDK::ModelType::upscale);

    imaged::SDK::Image input;
    bool success = input.load("../assets/unit_tests/images/butterfly.png");
    if (!success) {
        printf("failed to load ../assets/unit_tests/images/butterfly.png\n");
    } else {
        auto response = ai.upscale(input);
        if (response.error) {
            printf("failed to upscale image %s\n", response.message.c_str());
        } else {
            success = input.save("../assets/unit_tests/images/outputs/butterfly-upscaled.png");
            if (!success) {
                printf("failed to save upscaled image\n");
            }
        }
    }

    ai.unloadModel(imaged::SDK::ModelType::upscale);

    return 0;
}
```

### Conclusion

The `imaged::SDK` provides comprehensive tools for upscaling images using the image upscaling model. By setting the appropriate configuration options, loading the model, and running inference, you can leverage these powerful features in your applications. This functionality is essential for applications that require high-quality image processing, such as photography apps, media production, and image editing tools.

### Conclusion
[Model at Google Drive](https://drive.google.com/file/d/19g0grMfWWh87yvASwAjH3jAMG5s054Xv/view?usp=sharing)