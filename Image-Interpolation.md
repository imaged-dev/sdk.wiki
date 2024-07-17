#### Overview

The `imaged::SDK` provides powerful tools for image processing, including the ability to generate interpolated frames between two input images using an interpolation model. This guide explains how to configure, load, and use the interpolation model within the SDK.

#### Configuration Options

The `ConfigurationOptions` class manages the settings required by the SDK, including the path to the interpolation model. These settings can be loaded from JSON files and modified dynamically at runtime.

##### Setting Configuration Options

To use the interpolation model, you need to specify the path to the model file in the configuration options. This can be done using the `set` method:

```cpp
imaged::SDK::AI ai;
auto &config = ai.getOptions();
config.loadOptions();

config.set("interpolation.model", "../assets/unit_tests/models/RIFE_HDv3.onnx");
```

Here, `interpolation.model` is the key representing the path to the interpolation model file. Ensure that the path you provide points to the correct location of the model file on your system.

### Interpolation Model

The interpolation model is used to generate intermediate frames between two input images. Follow these steps to configure, load, and use the interpolation model.

##### Setting the Interpolation Model Path

```cpp
config.set("interpolation.model", "../assets/unit_tests/models/RIFE_HDv3.onnx");
```

##### Loading the Interpolation Model

```cpp
ai.loadModel(imaged::SDK::ModelType::interpolation);
```

##### Running Interpolation Inference

With the interpolation model loaded, you can now run inference to generate an interpolated frame between two input images. The `interpolation` method is used for this purpose:

```cpp
imaged::SDK::Image before, after, output;
bool success = before.load("../assets/unit_tests/images/000001.png");
if (!success) {
    printf("failed to load ../assets/unit_tests/images/000001.png\n");
}

success = after.load("../assets/unit_tests/images/000003.png");
if (!success) {
    printf("failed to load ../assets/unit_tests/images/000003.png\n");
}

auto response = ai.interpolation(before, after, output);
if (response.error) {
    printf("failed to interpolate images %s\n", response.message.c_str());
} else {
    success = output.save("../assets/unit_tests/images/outputs/000002.png");
    if (!success) {
        printf("failed to save interpolated image\n");
    }
}
```

In this example, two images are loaded and passed to the `interpolation` method. The method returns a `Response` object containing an error code and a message. If the interpolation is successful, the interpolated image is saved to the specified path.

##### Unloading the Interpolation Model

```cpp
ai.unloadModel(imaged::SDK::ModelType::interpolation);
```

### Example Usage

Here’s a complete example demonstrating the setup, loading, and inference process for the interpolation model:

```cpp
int main(int argc, char **argv) {
    imaged::SDK::AI ai;
    auto &config = ai.getOptions();
    config.loadOptions();

    config.set("interpolation.model", "../assets/unit_tests/models/RIFE_HDv3.onnx");

    ai.loadModel(imaged::SDK::ModelType::interpolation);

    imaged::SDK::Image before, after, output;
    bool success = before.load("../assets/unit_tests/images/000001.png");
    if (!success) {
        printf("failed to load ../assets/unit_tests/images/000001.png\n");
    } else {
        success = after.load("../assets/unit_tests/images/000003.png");
        if (!success) {
            printf("failed to load ../assets/unit_tests/images/000003.png\n");
        } else {
            auto response = ai.interpolation(before, after, output);
            if (response.error) {
                printf("failed to interpolate images %s\n", response.message.c_str());
            } else {
                success = output.save("../assets/unit_tests/images/outputs/000002.png");
                if (!success) {
                    printf("failed to save interpolated image\n");
                }
            }
        }
    }

    ai.unloadModel(imaged::SDK::ModelType::interpolation);

    return 0;
}
```

### Conclusion

The `imaged::SDK` provides comprehensive tools for generating interpolated frames between two input images using the interpolation model. By setting the appropriate configuration options, loading the model, and running inference, you can leverage these powerful features in your applications. Any files saved in the `outputs` directory during testing can be safely deleted to keep your workspace clean.

### Links
[Model at Google Drive](https://drive.google.com/file/d/1GdoFpMC12sBct5OcVyFRpxkBUJ5oB1Ht/view?usp=sharing)