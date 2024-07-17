#### Overview

The `imaged::SDK` provides tools for image restoration, including the ability to denoise images using a denoising model. This guide explains how to configure, load, and use the denoising model within the SDK, as well as how to set up and run unit tests to verify its functionality.

#### Configuration Options

The `ConfigurationOptions` class manages the settings required by the SDK, including the path to the denoising model. These settings can be loaded from JSON files and modified dynamically at runtime.

##### Setting Configuration Options

To use the denoising model, you need to specify the path to the model file in the configuration options. This can be done using the `set` method:

```cpp
imaged::SDK::AI ai;
auto &config = ai.getOptions();
config.loadOptions();

config.set("denoising.model", "../assets/unit_tests/models/noise2noise.onnx");
```

Here, `denoising.model` is the key representing the path to the denoising model file. Ensure that the path you provide points to the correct location of the model file on your system.

### Denoising Model

The denoising model is used to restore images by removing noise. Follow these steps to configure, load, and use the denoising model.

##### Setting the Denoising Model Path

```cpp
config.set("denoising.model", "../assets/unit_tests/models/noise2noise.onnx");
```

##### Loading the Denoising Model

```cpp
ai.loadModel(imaged::SDK::ModelType::denoising);
```

##### Running Denoising Inference

With the denoising model loaded, you can now run inference to restore noisy images. The `denoising` method is used for this purpose:

```cpp
imaged::SDK::Image image;
bool success = image.load("../assets/unit_tests/images/butterfly.png");
if (success) {
    auto response = ai.denoising(image);
    if (response.error) {
        printf("failed to denoise image %s\n", response.message.c_str());
    } else {
        image.save("../assets/unit_tests/images/outputs/butterfly.png");
    }
}
```

In this example, an image is loaded and passed to the `denoising` method. The method returns a `Response` object containing an error code and a message. If the denoising is successful, the restored image is saved to the specified path.

##### Unloading the Denoising Model

```cpp
ai.unloadModel(imaged::SDK::ModelType::denoising);
```

### Example Usage

Here’s a complete example demonstrating the setup, loading, and inference process for the denoising model:

```cpp
int main(int argc, char **argv) {
    imaged::SDK::AI ai;
    auto &config = ai.getOptions();
    config.loadOptions();

    config.set("denoising.model", "../assets/unit_tests/models/noise2noise.onnx");

    ai.loadModel(imaged::SDK::ModelType::denoising);

    imaged::SDK::Image image;
    bool success = image.load("../assets/unit_tests/images/butterfly.png");
    if (!success) {
        printf("failed to load ../assets/unit_tests/images/butterfly.png\n");
    } else {
        auto response = ai.denoising(image);
        if (response.error) {
            printf("failed to denoise image %s\n", response.message.c_str());
        } else {
            image.save("../assets/unit_tests/images/outputs/butterfly.png");
        }
    }

    ai.unloadModel(imaged::SDK::ModelType::denoising);

    return 0;
}
```

### Conclusion

The `imaged::SDK` provides comprehensive tools for restoring noisy images using the denoising model. By setting the appropriate configuration options, loading the model, and running inference, you can leverage these powerful features in your applications.

### Links
[Model at Google Drive](https://drive.google.com/file/d/1GZWLmJfkVjBYMH1WHDC7WS0ePfy_LMNq/view?usp=sharing)