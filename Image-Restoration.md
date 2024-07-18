#### Overview

The `imaged::SDK` provides advanced tools for image processing, including the ability to restore noisy images using an image restoration model. This guide explains how to configure, load, and use the image restoration model within the SDK.

#### Configuration Options

The `ConfigurationOptions` class manages the settings required by the SDK, including the path to the image restoration model. These settings can be loaded from JSON files and modified dynamically at runtime.

##### Setting Configuration Options

To use the image restoration model, you need to specify the path to the model file in the configuration options. This can be done using the `set` method:

```cpp
imaged::SDK::AI ai;
auto &config = ai.getOptions();
config.loadOptions();

config.set("restore.model", "../assets/unit_tests/models/Baseline-SIDD-width64.onnx");
```

Here, `restore.model` is the key representing the path to the image restoration model file. Ensure that the path you provide points to the correct location of the model file on your system.

### Image Restoration Model

The image restoration model is used to restore noisy images to a clearer state. Follow these steps to configure, load, and use the image restoration model.

##### Setting the Image Restoration Model Path

```cpp
config.set("restore.model", "../assets/unit_tests/models/Baseline-SIDD-width64.onnx");
```

##### Loading the Image Restoration Model

```cpp
ai.loadModel(imaged::SDK::ModelType::restore);
```

##### Running Image Restoration Inference

With the image restoration model loaded, you can now run inference to restore noisy images. The `restore` method is used for this purpose:

```cpp
imaged::SDK::Image image;
bool success = image.load("../assets/unit_tests/images/noisy.png");
if (!success) {
    printf("failed to load ../assets/unit_tests/images/noisy.png\n");
}

auto response = ai.restore(image);
if (response.error) {
    printf("failed to restore image %s\n", response.message.c_str());
} else {
    success = image.save("../assets/unit_tests/images/outputs/noisy_restored.png");
    if (!success) {
        printf("failed to save restored image\n");
    }
}
```

In this example:
- An image is loaded and passed to the `restore` method.
- The method returns a `Response` object containing an error code and a message.
- If the image restoration is successful, the restored image is saved to the specified path.

##### Unloading the Image Restoration Model

```cpp
ai.unloadModel(imaged::SDK::ModelType::restore);
```

### Example Usage

Here’s a complete example demonstrating the setup, loading, and inference process for the image restoration model:

```cpp
int main(int argc, char **argv) {
    imaged::SDK::AI ai;
    auto &config = ai.getOptions();
    config.loadOptions();

    config.set("restore.model", "../assets/unit_tests/models/Baseline-SIDD-width64.onnx");

    ai.loadModel(imaged::SDK::ModelType::restore);

    imaged::SDK::Image image;
    bool success = image.load("../assets/unit_tests/images/noisy.png");
    if (!success) {
        printf("failed to load ../assets/unit_tests/images/noisy.png\n");
    } else {
        auto response = ai.restore(image);
        if (response.error) {
            printf("failed to restore image %s\n", response.message.c_str());
        } else {
            success = image.save("../assets/unit_tests/images/outputs/noisy_restored.png");
            if (!success) {
                printf("failed to save restored image\n");
            }
        }
    }

    ai.unloadModel(imaged::SDK::ModelType::restore);

    return 0;
}
```

### Conclusion

The `imaged::SDK` provides comprehensive tools for restoring noisy images using the image restoration model. By setting the appropriate configuration options, loading the model, and running inference, you can leverage these powerful features in your applications. This functionality is essential for applications that require high-quality image restoration, such as photography apps, surveillance systems, and image editing tools.

### Links
[Model at Google Drive](https://drive.google.com/file/d/1I4DwpmP4FaOU94leaPiFOaoUzjHLllj2/view?usp=sharing)
